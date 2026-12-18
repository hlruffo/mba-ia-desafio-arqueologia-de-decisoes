# ADR-012: Retry coordenado para jobs de lembrete

- **Status:** Accepted
- **Date:** 2024-03-12
- **Evidence:** commit `83763e2`; `contexto/slack/arquitetura.md`

## Contexto

O Twilio apresentou timeouts. O job tinha timeout de 120 segundos e cinco tentativas, enquanto o worker tinha timeout de 60 segundos; o worker matava o job antes e ele retornava à fila, embora o SMS às vezes já tivesse sido enviado.

## Opções consideradas

- Manter os tempos existentes.
- Ajustar timeout do job, número de tentativas, backoff, timeout do worker e `retry_after` de forma coordenada.
- **Needs Input:** a fonte não registra uma alternativa de fila diferente.

## Decisão

Configurar o job com timeout de 30 segundos, três tentativas e backoff de 30, 120 e 300 segundos; configurar o worker com três tentativas e timeout de 60 segundos; manter `retry_after` do Redis acima do timeout do worker, em 90 segundos.

## Consequências

### Positivas

- O worker não mata o job antes do timeout declarado pelo job.
- O backoff reduz pressão sobre o provedor instável.
- O comportamento ficou explícito na configuração versionada.

### Negativas

- A entrega ainda pode ser ambígua em provedores que aplicam o envio antes do timeout.
- Três tentativas podem atrasar lembretes e exigem observabilidade.
- **Needs Input:** não há registro de uma chave idempotente do provedor.

## Relações

- Relaciona-se com [ADR-004](ADR-004-fila-redis-e-worker-dedicado.md).

## Evidências

- `83763e2` — ajuste de timeout, tentativas e backoff.
- `app/Jobs/EnviarLembreteAgendamento.php` — timeout 30, três tentativas e backoff.
- `config/queue.php` — `retry_after` de 90 segundos.
- `contexto/slack/arquitetura.md` — incidente, diagnóstico e parâmetros escolhidos.
