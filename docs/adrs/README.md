# Índice das decisões arquiteturais

Este diretório reconstrói decisões a partir de código, histórico Git e rastros exportados. A ordem é cronológica pela data da decisão; hashes e caminhos são evidências, não inferências.

## Linha do tempo

| ADR | Data | Status | Decisão |
|---|---|---|---|
| [001](ADR-001-monolito-laravel-com-blade.md) | 2019-04-02 | Accepted | Monólito Laravel com Blade |
| [002](ADR-002-schema-por-clinica.md) | 2019-04-02 | Superseded | Um schema PostgreSQL por clínica |
| [003](ADR-003-lembretes-sincronos-no-cron.md) | 2019-06-03 | Superseded | Lembretes síncronos no cron |
| [004](ADR-004-fila-redis-e-worker-dedicado.md) | 2020-02-12 | Accepted | Fila Redis e worker dedicado |
| [005](ADR-005-abstracao-de-canais-e-sms.md) | 2020-03-10 | Accepted | Interface de canal e SMS |
| [006](ADR-006-api-rest-versionada-e-sanctum.md) | 2021-02-17 | Accepted | API REST versionada e Sanctum |
| [007](ADR-007-migracao-para-aws.md) | 2021-06-07 | Accepted | Hospedagem de produção na AWS |
| [008](ADR-008-s3-para-anexos-e-redis-para-sessoes.md) | 2021-08-10 | Accepted | S3 para anexos e Redis para sessões |
| [009](ADR-009-criptografia-de-cpf-e-notas-clinicas.md) | 2022-05-03 | Accepted | Criptografia de CPF e notas clínicas |
| [010](ADR-010-schema-unico-com-tenant-id-e-escopo-global.md) | 2022-05-20 | Accepted | Schema único com `tenant_id` e escopo global |
| [011](ADR-011-whatsapp-com-fallback-para-sms.md) | 2023-09-12 | Accepted | WhatsApp principal com fallback SMS |


## Relações

```mermaid
graph LR
  A1[ADR-001 Monólito] -->|relates to| A6[ADR-006 API/Sanctum]
  A2[ADR-002 Schemas] -->|superseded by| A10[ADR-010 tenant_id]
  A3[ADR-003 Cron síncrono] -->|superseded by| A4[ADR-004 Redis/worker]

  A4 -->|relates to| A11[ADR-011 WhatsApp]
  A5[ADR-005 Canais/SMS] -->|amended by| A11
  A6 -->|relates to| A10
  A7[ADR-007 AWS] -->|relates to| A8[ADR-008 S3/Redis]
  A8 -->|relates to| A4
  A9[ADR-009 Criptografia] -->|depends on| A10
```

A direção representa a relação declarada nos metadados; os links bidirecionais de supersession/amendment aparecem nos dois documentos correspondentes.

## Candidatos avaliados que não pediam ADR

A regra dos 3 Es considera uma decisão matéria de ADR quando é **estrutural**, **evidente nas fontes** e **estável**. Os itens abaixo foram investigados e ficaram fora:

1. **Upgrade para Laravel 10/PHP 8.2** — `40d1dc9` e `contexto/slack/arquitetura.md` (2023-07-05). É manutenção de dependências com compatibilidade preservada, não uma decisão estrutural explicada como mudança de arquitetura.
2. **Troca de php-cs-fixer por Pint** — `d179407` e `contexto/slack/geral.md` (2023-01-10). É convenção de formatação e o motivo é operacional; não altera runtime, fronteiras ou dados.
3. **Experimento com Meilisearch/Scout** — `a08461f`, `0494bd3`, `8629f57` e os três reverts de `2023-06-06`. Foi explicitamente um teste de duas semanas, revertido por custo operacional e pequena diferença; não é uma decisão vigente e está documentado como experimento no histórico.
4. **Gzip no nginx** — `239b90b` e `docker/nginx/default.conf`. É otimização de transporte local da infraestrutura, sem decisão arquitetural estável registrada nas fontes.
5. **Postgres 16 no Compose** — `c83bd4a` e `docker-compose.yml`. É atualização de imagem compatível; não há decisão ou alternativa arquitetural registrada.
6. **Seed com datas relativas** — `d6c4aec` e os seeders. É uma correção de determinismo de desenvolvimento, não uma escolha estrutural do sistema.
7. **Ajuste de horário para São Paulo** — `9b91cf8`, `app/Http/Controllers/Api/V1/HorarioController.php` e `contexto/slack/geral.md`. É correção de bug de conversão de horário, não uma decisão arquitetural nova; a decisão relevante de domínio já está refletida no código atual.
8. **Retry, timeout e tentativas dos jobs de lembrete** — `83763e2`, `app/Jobs/EnviarLembreteAgendamento.php`, `config/queue.php` e `contexto/slack/arquitetura.md` (2024-03-12). É configuração operacional de execução e confiabilidade do worker, não uma decisão estrutural que cruze fronteiras arquiteturais; por isso não atende aos 3 Es como matéria de ADR. O detalhe permanece no código e no histórico, sem criar uma ADR artificial.

## Fontes e método

- `contexto/LEIA-ME.md` foi tratado como aviso de incompletude e não como evidência de motivo.
- Discussões e atas sustentam motivos e alternativas quando existem.
- Commits e código sustentam adoção, data e estado atual.
- Quando uma fonte não explica uma alternativa, motivo, retenção ou sunset, a ADR marca **Needs Input** em vez de completar a lacuna.
