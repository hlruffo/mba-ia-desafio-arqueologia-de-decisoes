# ADR-008: S3 para anexos e Redis para sessões

- **Status:** Accepted
- **Date:** 2021-08-10
- **Evidence:** commit `72295a3`; `contexto/slack/arquitetura.md`

## Contexto

Depois de colocar uma segunda instância atrás do balanceador, uploads locais falharam quando o download caiu em outra instância e sessões em arquivo causaram logout. O estado dependente do disco local não era compatível com múltiplas instâncias.

## Opções consideradas

- Continuar com disco local e uma única instância.
- Mover anexos para S3 e sessões para Redis, já disponível no ElastiCache.

A primeira alternativa foi interrompida pelo incidente; a conversa registra a decisão de externalizar ambos.

## Decisão

Armazenar anexos no S3, com URLs temporárias e bucket privado, e usar Redis como driver de sessão. Em desenvolvimento, o Compose usa o S3Mock.

## Consequências

### Positivas

- As instâncias compartilham anexos e sessões.
- Downloads não tornam o arquivo público: usam URL pré-assinada.
- O bucket pode ter bloqueio público e criptografia.

### Negativas

- A aplicação depende de S3/Redis e de configuração de endpoints.
- Migração dos cerca de 41 mil arquivos exigiu comando e conferência.
- **Needs Input:** a fonte não informa a política de retenção dos objetos.

## Relações

- Relaciona-se com [ADR-007](ADR-007-migracao-para-aws.md).
- Relaciona-se com [ADR-004](ADR-004-fila-redis-e-worker-dedicado.md).

## Evidências

- `72295a3` — disco S3 e serviço local no Compose.
- `4e96d46` — sessões em Redis.
- `contexto/slack/arquitetura.md` — falha de estado local, decisão e migração.
