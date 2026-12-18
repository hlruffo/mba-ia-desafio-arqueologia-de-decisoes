# ADR-004: Fila Redis e worker dedicado para lembretes

- **Status:** Accepted
- **Date:** 2020-02-12
- **Evidence:** commit `e4cf1d5`; `contexto/slack/arquitetura.md`
- **Supersedes:** [ADR-003](ADR-003-lembretes-sincronos-no-cron.md)

## Contexto

Em fevereiro de 2020, o comando síncrono já levava 14 minutos enquanto o cron rodava a cada dez. Isso permitia execuções concorrentes e duplicação. O canal registrou que o SMTP da VPS também ficava lento.

## Opções consideradas

- Driver `database`, com polling e locks na tabela de jobs.
- SQS, que exigiria abrir uma conta AWS.
- Redis com worker separado.

Database foi rejeitado pelo peso no Postgres e pela dúvida sobre o schema da tabela; SQS foi rejeitado por não haver AWS naquele momento.

## Decisão

Usar Redis como backend de fila, um worker dedicado e o comando `lembretes:enfileirar`, com um job `EnviarLembreteAgendamento` na fila `notificacoes`. O agendamento também usa `withoutOverlapping`, e um lock por agendamento evita despacho duplicado.

## Consequências

### Positivas

- O comando passou a selecionar e despachar rapidamente.
- O worker separa a entrega do processo de seleção.
- Jobs podem ser reprocessados.

### Negativas

- Redis e worker passam a ser componentes operacionais obrigatórios.
- Falhas de entrega exigem política de retry e monitoramento.

## Relações

- Supersede [ADR-003](ADR-003-lembretes-sincronos-no-cron.md).
- Relaciona-se com [ADR-012](ADR-012-retry-dos-jobs-de-lembrete.md).
- Relaciona-se com [ADR-011](ADR-011-whatsapp-com-fallback-para-sms.md).

## Evidências

- `e4cf1d5` — Redis e worker no Compose.
- `2fb26b9` — job de envio.
- `contexto/slack/arquitetura.md` — incidente, alternativas e decisão.
