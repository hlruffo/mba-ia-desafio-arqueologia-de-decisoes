# ADR-007: Hospedagem de produção na AWS

- **Status:** Accepted
- **Date:** 2021-06-07
- **Evidence:** commit `d93c79b`; `contexto/slack/arquitetura.md`

## Contexto

O histórico registra que a migração da VPS para AWS havia terminado no início de junho de 2021, com RDS, ElastiCache, aplicação e worker em execução. O código posterior confirma componentes separados de aplicação, worker e scheduler.

## Opções consideradas

- Permanecer na VPS.
- Migrar os componentes para serviços gerenciados e instâncias na AWS.
- **Needs Input:** não foi preservada uma comparação formal de provedores ou custos.

## Decisão

Operar produção na AWS, usando RDS para PostgreSQL, ElastiCache para Redis e instâncias da aplicação e do worker atrás de balanceamento.

## Consequências

### Positivas

- Banco e Redis deixam de depender da única VPS.
- A aplicação pode ter mais de uma instância.
- A fila e as sessões usam infraestrutura gerenciada.

### Negativas

- A operação passa a depender de serviços AWS e de configuração de rede/credenciais.
- Custos e disponibilidade ficam vinculados ao provedor.

## Evidências

- `d93c79b` — scheduler em contêiner próprio, parte da topologia de produção posterior.
- `contexto/slack/arquitetura.md` — registro de 2021-06-07 sobre a migração concluída.
- `docker-compose.yml` — composição local dos componentes equivalentes.
