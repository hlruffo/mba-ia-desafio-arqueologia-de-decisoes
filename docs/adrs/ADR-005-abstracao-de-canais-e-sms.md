# ADR-005: Interface de canal de lembrete com SMS

- **Status:** Accepted
- **Date:** 2020-03-10
- **Evidence:** commit `850b301`; `contexto/slack/arquitetura.md`

## Contexto

As clínicas relataram aumento de faltas e pediram SMS. O time considerou melhorar apenas o e-mail, mas a discussão registrou que os pacientes não o liam. Também havia expectativa de adicionar WhatsApp no futuro.

## Opções consideradas

- Permanecer apenas no e-mail e alterar horário ou texto.
- Adicionar SMS diretamente ao job.
- Criar uma interface `CanalLembrete`, mantendo e-mail e adicionando SMS como implementações.

A opção de canal direto no job foi evitada para deixar futuras implementações independentes do job.

## Decisão

Criar a interface `CanalLembrete`, com uma implementação de e-mail e outra de SMS via Twilio. A seleção inicial fica configurada no `.env`, com um canal para todos.

## Consequências

### Positivas

- O job não conhece o provedor específico.
- Novos canais podem ser adicionados como implementações.
- A escolha por provedor externo evita construir uma integração própria.

### Negativas

- Surge dependência operacional do Twilio.
- O custo por SMS e as credenciais passam a ser preocupações de produção.
- **Needs Input:** a fonte não define um mecanismo de seleção por clínica.

## Relações

- É emendada por [ADR-011](ADR-011-whatsapp-com-fallback-para-sms.md).

## Evidências

- `850b301` — interface de canais.
- `8aad430` — canal SMS.
- `contexto/slack/arquitetura.md` — demanda, alternativa e motivo da abstração.
