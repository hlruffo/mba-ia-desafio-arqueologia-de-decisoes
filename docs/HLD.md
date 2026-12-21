# HLD — Horalis no HEAD

**Data da leitura:** 2026-12-18  
**Escopo:** retrato do código e da infraestrutura no `HEAD` da branch base. Este documento não propõe mudança.

## Objetivo técnico

O Horalis permite que equipes de clínicas gerenciem profissionais, serviços, pacientes, disponibilidade, bloqueios e agendamentos. O painel de recepção é renderizado pelo servidor; o aplicativo do paciente consome uma API REST versionada. O sistema envia lembretes assíncronos e mantém isolamento lógico por `tenant_id`.

A escolha original do monólito é registrada em [ADR-001](adrs/ADR-001-monolito-laravel-com-blade.md). A API no mesmo monólito e sua compatibilidade são descritas em [ADR-006](adrs/ADR-006-api-rest-versionada-e-sanctum.md).

## Arquitetura geral

```text
Navegador da recepção ──HTTP/HTML──> nginx ──FastCGI──> app Laravel
Aplicativo do paciente ──HTTPS/JSON──> nginx ─────────> app Laravel
                                                            │
                                      ┌─────────────────────┼─────────────────────┐
                                      │                     │                     │
                                  PostgreSQL             Redis               S3/objeto
                                      │                     │                     │
                                Sentry/logs       worker + scheduler       anexos privados
```

O Compose local representa os containers `nginx`, `app`, `worker`, `scheduler`, `postgres`, `redis` e `s3`. O S3 local é `adobe/s3mock`; produção usa o serviço de objetos descrito pelas variáveis AWS. A topologia de produção em AWS é registrada em [ADR-007](adrs/ADR-007-migracao-para-aws.md), e a externalização de anexos e sessões em [ADR-008](adrs/ADR-008-s3-para-anexos-e-redis-para-sessoes.md).

## Componentes

### Nginx

`docker/nginx/default.conf` serve os assets públicos e encaminha PHP para o container `app`. Expõe a porta 8080 no desenvolvimento.

### Aplicação Laravel

O monólito PHP 8.2/Laravel 10 contém:

- controllers e views do painel em `app/Http/Controllers/` e `resources/views/`;
- controllers REST em `app/Http/Controllers/Api/V1/`;
- models Eloquent em `app/Models/`;
- serviço de disponibilidade em `app/Agenda/Disponibilidade.php`;
- tenancy em `app/Tenancy/`, `app/Http/Middleware/IdentificarTenant.php` e `app/Models/*`;
- anexos em `app/Anexos/`;
- canais de lembrete em `app/Lembretes/`;
- eventos/listeners para status e lista de espera.

### PostgreSQL

O banco contém tabelas comuns e de clínica no mesmo schema atual. As tabelas de clínica carregam `tenant_id`; os models usam `BelongsToTenant` e `TenantScope`. O modelo atual é consequência de [ADR-010](adrs/ADR-010-schema-unico-com-tenant-id-e-escopo-global.md), que substituiu [ADR-002](adrs/ADR-002-schema-por-clinica.md).

### Redis

Redis fornece fila e sessões. A fila `notificacoes` é consumida pelo worker, e o driver de sessão está configurado como `redis`. A decisão operacional da fila está em [ADR-004](adrs/ADR-004-fila-redis-e-worker-dedicado.md).

### Worker e scheduler

O `worker` executa `php artisan queue:work redis --queue=notificacoes,default --tries=3 --timeout=60`. O `scheduler` executa `php artisan schedule:work`; `app/Console/Kernel.php` agenda `lembretes:enfileirar` a cada dez minutos com `withoutOverlapping`.

O job `app/Jobs/EnviarLembreteAgendamento.php` valida se o agendamento ainda está ativo e sem lembrete, envia pelo `CanalLembrete` e só então grava `lembrete_enviado_em`. Timeout, tentativas e backoff estão em `app/Jobs/EnviarLembreteAgendamento.php` e `config/queue.php`; são configuração operacional, não uma ADR arquitetural.

### Canais externos

`FabricaDeCanais` cria uma cadeia `CanalComFallback` com WhatsApp e SMS. WhatsApp usa a Cloud API quando o paciente tem aceite; SMS é fallback. O driver `log` é usado localmente. A evolução dos canais está em [ADR-005](adrs/ADR-005-abstracao-de-canais-e-sms.md) e [ADR-011](adrs/ADR-011-whatsapp-com-fallback-para-sms.md).

## Fluxo de requisição

### Painel

1. O navegador acessa `/login` e cria sessão Laravel.
2. O middleware `auth` autentica a equipe.
3. O middleware `tenant` resolve `Tenant` a partir de `User::tenant_id` e coloca o tenant no `TenantContext`.
4. Controllers consultam models com o escopo global de tenant.
5. Views Blade renderizam agenda, pacientes, profissionais, anexos e lista de espera.

### API do paciente

1. O paciente envia credenciais para `POST /api/v1/auth/token`.
2. `AuthController` identifica clínica e emite token Sanctum.
3. O middleware `auth:sanctum` autentica o token.
4. O middleware `tenant` usa o usuário autenticado para definir o contexto.
5. Endpoints de horários e agendamentos consultam o tenant e retornam JSON por `AgendamentoResource`.

Rotas atuais: `routes/api.php` e `routes/web.php`.

### Lembrete

1. O scheduler chama `lembretes:enfileirar`.
2. O comando seleciona agendamentos ativos nas próximas 24 horas e despacha `EnviarLembreteAgendamento` na fila `notificacoes`.
3. O worker resolve o canal configurado.
4. WhatsApp tenta primeiro quando há consentimento; falha ou ausência de consentimento cai para SMS.
5. O job grava o timestamp somente após envio bem-sucedido.

## Modelo de dados

- `tenants`: clínicas e dados de configuração/horário.
- `users`: equipe associada ao tenant.
- `pacientes`: pacientes, com `cpf` criptografado, `cpf_hash`, `notas_clinicas` criptografadas e `tenant_id`.
- `profissionais`: profissionais por tenant.
- `servicos`: duração e configuração do serviço.
- `disponibilidades`: faixas semanais do profissional.
- `bloqueios`: bloqueios de profissional ou clínica.
- `agendamentos`: paciente, profissional, serviço, início, fim, status e lembrete enviado.
- `anexos`: metadados e caminho de objetos associados a agendamento.
- `lista_espera`: pacientes aguardando vaga.
- `personal_access_tokens`: tokens Sanctum.
- `jobs`/`failed_jobs`: fila e falhas de processamento.

As migrations estão em `database/migrations/`; a migração de schema por clínica para `tenant_id` é sustentada por [ADR-010](adrs/ADR-010-schema-unico-com-tenant-id-e-escopo-global.md). A proteção dos campos sensíveis segue [ADR-009](adrs/ADR-009-criptografia-de-cpf-e-notas-clinicas.md).

## Interfaces públicas

### Painel web

- `GET/POST /login`, `POST /logout`.
- Agenda: `GET /agenda`, `GET/POST /agendamentos`, `PATCH /agendamentos/{id}/status`.
- Anexos: `POST /agendamentos/{id}/anexos`, `GET /anexos/{id}`.
- Pacientes: `GET /pacientes`, `GET /pacientes/busca`, `GET /pacientes/{id}`, `POST /pacientes`.
- Profissionais: `GET /profissionais`.
- Lista de espera: `GET /lista-espera`.

### API REST v1

- `POST /api/v1/auth/token`.
- `GET /api/v1/horarios`.
- `GET/POST /api/v1/agendamentos`.
- `DELETE /api/v1/agendamentos/{id}`.

As rotas protegidas exigem Sanctum e o contexto do tenant. O contrato versionado foi escolhido em [ADR-006](adrs/ADR-006-api-rest-versionada-e-sanctum.md).

## Escalabilidade

A aplicação já roda em duas instâncias atrás de balanceador, porque sessões e anexos foram retirados do disco local ([ADR-008](adrs/ADR-008-s3-para-anexos-e-redis-para-sessoes.md)). O worker pode escalar horizontalmente, limitado pela capacidade do Redis, do banco e dos provedores de mensagens. O scheduler deve continuar com uma única execução efetiva graças ao `withoutOverlapping`.

O schema único remove o custo de migrations por clínica, mas cada consulta deve respeitar o escopo global. O crescimento de pacientes e agendamentos pressiona índices e consultas da agenda; **Needs Input:** não há metas quantitativas de latência ou volume no material fornecido.

## Segurança

- Autenticação de equipe por sessão Laravel.
- API de paciente por token Sanctum revogável.
- Tenant resolvido pelo usuário/token, não por filtro fornecido livremente na consulta.
- Escopo global nos models e preenchimento automático de `tenant_id`.
- CPF e notas clínicas criptografados pela aplicação; CPF pesquisável por HMAC-SHA256.
- Anexos em bucket privado, acessados por URL temporária.
- Segredos e chaves ficam em `.env`; o arquivo versionado apenas documenta nomes.

O risco residual é o uso explícito de `DB::table`, SQL cru ou `withoutGlobalScopes`, que deve ser revisado e coberto por testes de isolamento.

## Observabilidade e operação

- Sentry recebe exceções e agrupa erros.
- Logs Laravel registram eventos de status, lembretes e falhas de fallback.
- A fila mantém `failed_jobs` e permite `queue:retry`.
- Health check é exposto por `/health` e usado pelo container `app`.
- O entrypoint aguarda Postgres, executa migrations e cria o marcador `/tmp/horalis-pronto`.

O postmortem de 2022 mostrou que o Sentry detectou rapidamente o estado misto e que o Redis permitiu reprocessar jobs, mas também revelou que o deploy precisava de janela, métricas por schema e coordenação do worker.

## Riscos atuais

1. **Escopo escapável:** consultas sem o global scope podem cruzar tenants; mitigação documentada em [ADR-010](adrs/ADR-010-schema-unico-com-tenant-id-e-escopo-global.md).
2. **Entrega externa ambígua:** um provedor pode aceitar a mensagem antes de responder timeout; retries podem causar duplicidade sem idempotência do provedor. A política operacional atual limita tentativas e usa backoff, mas não prova deduplicação externa.
3. **Dependência de Redis:** fila e sessões compartilham componente; indisponibilidade afeta processamento e logins.
4. **Dependência de AWS/S3:** credenciais, bucket e endpoint precisam permanecer coerentes entre instâncias.
5. **Dados criptografados:** perda da chave impede leitura; rotação e recuperação não estão descritas nas fontes (**Needs Input**).
6. **Contrato v1:** o app mobile mantém `/api/v1`; não há política documentada de sunset (**Needs Input**).
