# ADR-011: WhatsApp como canal principal com fallback para SMS

- **Status:** Accepted
- **Date:** 2023-09-12
- **Evidence:** commit `16d93d2`; `contexto/slack/geral.md`
- **Amends:** [ADR-005](ADR-005-abstracao-de-canais-e-sms.md)

## Contexto

O piloto registrou redução de faltas de 18% para 11% com WhatsApp. SMS funcionava, mas era mais caro e menos lido. O canal já possuía a abstração criada em 2020.

## Opções consideradas

- Permanecer somente no SMS.
- Usar WhatsApp direto pela Cloud API da Meta.
- Usar um BSP intermediário.

O BSP foi rejeitado pelo custo adicional por mensagem e por introduzir outro intermediário com dados de pacientes. A Cloud API foi considerada simples: template aprovado e uma chamada HTTP por lembrete.

## Decisão

Adicionar WhatsApp como canal primário na cadeia `CanalLembrete`, somente para pacientes com `aceita_whatsapp`; em caso de ausência de aceite ou falha, usar SMS como fallback.

## Consequências

### Positivas

- Menor taxa de faltas no piloto.
- Reaproveita o job e a interface de canais existentes.
- Não envia WhatsApp sem consentimento.

### Negativas

- Acrescenta dependência da Meta, templates aprovados e credenciais.
- A cadeia pode gerar custo e comportamento diferente entre canais.
- O app só receberia o campo de aceite em uma versão posterior.

## Relações

- Emenda [ADR-005](ADR-005-abstracao-de-canais-e-sms.md).
- Relaciona-se com [ADR-004](ADR-004-fila-redis-e-worker-dedicado.md).

## Evidências

- `16d93d2` — WhatsApp principal com fallback.
- `174d1ba` — implementação do canal Cloud API.
- `contexto/slack/geral.md` — piloto, consentimento, alternativas e métricas.
