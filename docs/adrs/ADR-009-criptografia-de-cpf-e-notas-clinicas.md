# ADR-009: Criptografia de CPF e notas clínicas com hash de busca

- **Status:** Accepted
- **Date:** 2022-05-03
- **Evidence:** commit `1be1d22`; `contexto/emails/2022-05-03-dpo-criptografia.md`

## Contexto

A possível unificação dos dados reduziria a separação física que antes protegia as clínicas. A DPO distinguiu criptografia de disco de proteção contra leitura por aplicação ou consulta incorreta e recomendou proteção em nível de campo.

## Opções consideradas

- Confiar somente na criptografia de disco do banco gerenciado.
- Criptografar `cpf` e `notas_clinicas` na aplicação e guardar um HMAC do CPF para busca.
- **Needs Input:** a fonte não registra uma alternativa de provedor ou algoritmo diferente.

## Decisão

Usar o cast `encrypted` do Laravel para CPF e notas clínicas e manter `cpf_hash`, calculado por HMAC-SHA256 com chave separada, para buscas por CPF. A conversão dos dados existentes deve ocorrer antes da unificação.

## Consequências

### Positivas

- O conteúdo em repouso na tabela não fica legível diretamente.
- A busca por CPF continua possível sem armazenar o CPF em claro para comparação.
- A condição de segurança precede a mudança de tenancy.

### Negativas

- A aplicação passa a depender de chaves corretas e protegidas.
- Rotinas de migração e seed precisam converter dados legados.
- HMAC permite verificar igualdade, não recuperar o CPF.

## Relações

- Relaciona-se com [ADR-010](ADR-010-schema-unico-com-tenant-id-e-escopo-global.md); a ADR-010 depende desta decisão.

## Evidências

- `1be1d22` — criptografia de CPF e notas clínicas.
- `98ff77d` — busca por `cpf_hash`.
- `contexto/emails/2022-05-03-dpo-criptografia.md` — orientação, motivo e condição para unificar.
