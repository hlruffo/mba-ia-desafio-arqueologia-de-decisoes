# ADR-003: Envio síncrono de lembretes pelo cron

- **Status:** Superseded
- **Date:** 2019-06-03
- **Evidence:** commit `2187466`; `contexto/slack/arquitetura.md`
- **Superseded by:** [ADR-004](ADR-004-fila-redis-e-worker-dedicado.md)

## Contexto

No MVP, havia três clínicas e o lembrete precisava sair por e-mail. O histórico registra que o comando consultava os atendimentos das próximas 24 horas e enviava diretamente pelo SMTP.

## Opções consideradas

- Comando síncrono chamado pelo cron.
- **Needs Input:** não foram registradas outras opções na fonte de 2019.

## Decisão

Executar `lembretes:enviar` de forma síncrona, agendado pelo cron a cada dez minutos.

## Consequências

### Positivas

- Pouca infraestrutura adicional para o MVP.
- Fluxo fácil de observar e implementar.

### Negativas

- A execução passou a durar mais que o intervalo do cron quando o número de clínicas cresceu.
- Execuções sobrepostas enviaram o mesmo lembrete mais de uma vez.

## Relações

- É supersedida por [ADR-004](ADR-004-fila-redis-e-worker-dedicado.md).

## Evidências

- `2187466` — primeiro comando de lembrete.
- `contexto/slack/arquitetura.md` — em 2020 registra o envio síncrono, a sobreposição e a decisão de migrar para fila.
- `docs/ARQUITETURA.md` — cron e SMTP no desenho de 2019.
