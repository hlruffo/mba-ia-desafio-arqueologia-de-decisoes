# ADR-001: Monólito Laravel com Blade

- **Status:** Accepted
- **Date:** 2019-04-02
- **Evidence:** commit `c5c258b`; `contexto/atas/2019-04-02-kickoff-tecnico.md`

## Contexto

O MVP precisava atender três clínicas em três meses, com uma equipe pequena que já dominava PHP e Laravel. As telas previstas eram formulários e listagens, sem necessidade de uma interface altamente dinâmica.

## Opções consideradas

- Monólito PHP/Laravel com telas Blade renderizadas no servidor.
- Back-end Node com uma SPA React.

A ata registra que a segunda opção foi descartada pela curva de aprendizado e pelo custo de manter dois projetos dentro do prazo.

## Decisão

Construir o Horalis como um monólito Laravel, com as telas renderizadas em Blade e sem front-end separado.

## Consequências

### Positivas

- Entrega rápida com as competências existentes.
- Um único projeto para operar no MVP.
- Fluxo simples para formulários e listagens.

### Negativas

- A camada web e as regras permanecem no mesmo monólito.
- A escolha não atende diretamente a um aplicativo mobile; a ata tratava o app como fora do MVP.
- **Needs Input:** não há registro sobre critérios futuros para abandonar Blade.

## Relações

- Relaciona-se com [ADR-006](ADR-006-api-rest-versionada-e-sanctum.md).

## Evidências

- `c5c258b` — criação do projeto Laravel 5.8.
- `contexto/atas/2019-04-02-kickoff-tecnico.md` — decisão, alternativas e motivos.
