# ADR-002: Um schema PostgreSQL por clínica

- **Status:** Superseded
- **Date:** 2019-04-02
- **Evidence:** commit `7a4da6a`; `contexto/atas/2019-04-02-kickoff-tecnico.md`
- **Superseded by:** [ADR-010](ADR-010-schema-unico-com-tenant-id-e-escopo-global.md)

## Contexto

O Horalis armazenaria dados de saúde de várias clínicas. A orientação jurídica registrada na ata pedia isolamento forte para reduzir o impacto de uma consulta sem filtro.

## Opções consideradas

- Um schema `clinica_<slug>` por clínica, com tabelas iguais.
- Um banco compartilhado com coluna `clinica_id` filtrada nas consultas.

A ata registra que a segunda alternativa foi descartada porque um filtro esquecido poderia expor dados de outra clínica.

## Decisão

Isolar cada clínica em um schema PostgreSQL próprio. O middleware ajustaria o `search_path`, e migrations específicas seriam executadas em todos os schemas.

## Consequências

### Positivas

- Separação física dos dados dentro do banco.
- Uma consulta esquecida não enxerga automaticamente outra clínica.

### Negativas

- Migrations e criação de clínicas precisam percorrer todos os schemas.
- O tempo de deploy cresce com o número de clínicas.
- O modelo criou a janela de estado misto descrita no postmortem de 2022.

## Relações

- É supersedida por [ADR-010](ADR-010-schema-unico-com-tenant-id-e-escopo-global.md).

## Evidências

- `7a4da6a` — migrations tenant e `search_path`.
- `contexto/atas/2019-04-02-kickoff-tecnico.md` — motivação jurídica e alternativas.
- `docs/ARQUITETURA.md` — descrição do modelo original.
