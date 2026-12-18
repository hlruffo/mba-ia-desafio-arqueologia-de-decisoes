# ADR-006: API REST versionada na URL com Sanctum

- **Status:** Accepted
- **Date:** 2021-02-17
- **Evidence:** commit `e75f608`; `contexto/slack/arquitetura.md`

## Contexto

O aplicativo do paciente deixou de ser apenas um próximo passo e precisava consumir uma API enquanto o painel permanecia Blade. O app não poderia exigir atualização simultânea de todos os usuários.

## Opções consideradas

- A API mantém a versão na URL api/v1.
- Versão em header.
- JWT com tymon/jwt-auth.
- Sanctum, com token opaco persistido e revogável.

A versão em header foi considerada menos visível no log e no roteamento. JWT foi rejeitado por exigir blacklist ou refresh para revogação; Sanctum era oficial do Laravel e permitia apagar o token.

## Decisão

Manter o app e a API no mesmo monólito, expor REST em api/v1 e usar Laravel Sanctum com um token por dispositivo.

## Consequências

### Positivas

- Contrato explícito e coexistência futura de versões.
- Revogação simples de tokens persistidos.
- Não cria um segundo back-end para o app.

### Negativas

- A API depende do ciclo de vida do monólito.
- O middleware precisa identificar o tenant antes de resolver os dados do paciente.
- **Needs Input:** a fonte não registra política de sunset da v1.

## Relações

- Relaciona-se com [ADR-001](ADR-001-monolito-laravel-com-blade.md).
- Relaciona-se com [ADR-010](ADR-010-schema-unico-com-tenant-id-e-escopo-global.md).

## Evidências

- `e75f608` — login de paciente por token.
- `4381c6b` — instalação do Sanctum.
- `contexto/slack/arquitetura.md` — versão, autenticação e ordem de identificação do tenant.
