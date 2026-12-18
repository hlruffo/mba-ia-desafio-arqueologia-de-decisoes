# ADR-010: Schema único com tenant_id e escopo global

- **Status:** Accepted
- **Date:** 2022-05-20
- **Evidence:** commit `827b1b7`; `contexto/atas/2022-05-20-reuniao-tenancy.md`
- **Supersedes:** [ADR-002](ADR-002-schema-por-clinica.md)
- **Depends on:** [ADR-009](ADR-009-criptografia-de-cpf-e-notas-clinicas.md)

## Contexto

O modelo de schema por clínica levou 5h30 para migrar 380 schemas e deixou clínicas em estados diferentes durante o deploy. A previsão era ultrapassar 600 clínicas. A reunião avaliou alternativas para eliminar o crescimento linear e o estado misto.

## Opções consideradas

- Manter schemas e paralelizar migrations: reduziria o tempo, mas manteria o problema.
- Um banco por clínica: aumentaria a gestão de conexões e o trabalho de migration.
- Schema único com RLS: exigiria variável de sessão confiável em pool e conhecimento que o time não tinha.
- Schema único com `tenant_id`, trait `BelongsToTenant`, escopo global e middleware de contexto.

## Decisão

Unificar as tabelas da clínica no schema público, adicionar `tenant_id`, aplicar escopo global nos models e preencher o tenant no contexto da requisição e dos jobs. O middleware identifica o tenant do usuário ou token; migrations voltam a ser executadas uma vez.

A migração só deveria começar depois de [ADR-009](ADR-009-criptografia-de-cpf-e-notas-clinicas.md) estar em produção e os dados convertidos.

## Consequências

### Positivas

- Uma migration roda uma vez, independentemente do número de clínicas.
- O deploy deixa de percorrer schemas e reduz a janela de estado misto.
- A operação usa menos conexões e metadados.

### Negativas

- Um SQL cru, `DB::table` ou `withoutGlobalScopes` pode escapar do isolamento.
- A separação física deixa de ser uma proteção automática.
- Exige testes de isolamento entre clínicas e revisão dos escapes.

## Relações

- Supersede [ADR-002](ADR-002-schema-por-clinica.md).
- Depende de [ADR-009](ADR-009-criptografia-de-cpf-e-notas-clinicas.md).
- Relaciona-se com [ADR-006](ADR-006-api-rest-versionada-e-sanctum.md).

## Evidências

- `827b1b7` — remoção do modelo de schema por clínica.
- `396964c` — escopo global de tenant nos models.
- `08fab1a` — tabelas com `tenant_id` no schema público.
- `contexto/atas/2022-05-20-reuniao-tenancy.md` — opções, escolha e riscos.
- `docs/postmortems/2022-04-12-deploy-travado.md` — incidente que motivou a revisão.
