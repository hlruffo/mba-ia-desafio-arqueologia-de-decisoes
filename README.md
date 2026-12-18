# Arqueologia de decisões da Horalis

Esta entrega reconstrói decisões arquiteturais da Horalis entre 2019 e 2025 a partir do código no `HEAD`, do histórico Git e dos rastros exportados em `contexto/`. O enunciado original está no repositório base: <https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes>.

## Como conduzi a investigação

1. Clonei o repositório completo, sem `--depth`, e preservei o histórico original.
2. Li `contexto/LEIA-ME.md` antes de tratar atas, e-mails e Slack como evidência; a própria nota alerta que o material é incompleto e pode conter memória imprecisa.
3. Inventariei o código atual, o Compose, as rotas, os models, o tenancy, a fila, os canais e a configuração no `HEAD`.
4. Percorri o histórico em ordem cronológica e confrontei cada mudança estrutural com os rastros. Commits provam adoção e data; rastros sustentam motivos e alternativas quando existem.
5. Separei decisões de arquitetura de correções, upgrades, experimentos revertidos e convenções de estilo pela regra dos 3 Es: estrutural, evidente e estável.
6. Escrevi as ADRs, depois o índice e as relações, então o HLD do estado atual e os C4. Por fim revisei todos os hashes e caminhos citados.

Nenhuma alteração foi feita em código, configuração, testes ou rastros. O diff da entrega fica restrito a `README.md`, `docs/adrs/`, `docs/HLD.md` e `docs/c4/`.

## Ferramentas de IA e seus papéis

- **GPT-5.6 Luna / Hermes:** condução da investigação, decomposição do problema, comparação entre evidências, redação e revisão dos documentos.
- **Codex CLI:** leitura assistida do inventário e revisão de consistência de referências; não recebeu autorização para editar código, fazer commit ou publicar.
- **PlantUML em container Docker:** validação mecânica dos três diagramas C4 com o mesmo modo `-checkonly` esperado pelo avaliador.

A IA foi usada como auxiliar de busca, organização e redação. Nenhum motivo foi aceito apenas por parecer plausível: cada afirmação histórica foi conferida contra um commit, um caminho do repositório ou um rastro datado.

## Prompts usados ou adaptados

### Prompt de reconstrução com evidência

```text
Leia o histórico completo e as fontes de contexto desta aplicação. Liste apenas decisões arquiteturais que tenham evidência. Para cada item, separe: decisão, data, commit que implementa, arquivo atual ou histórico, motivo explicitamente registrado, alternativas explicitamente registradas e lacunas. Não inferir motivos; escreva Needs Input quando a fonte não responder. Também marque decisões revertidas, bugs e upgrades que não devem virar ADR.
```

### Prompt de revisão do estado atual

```text
Compare o HLD proposto com o HEAD real. Remova qualquer componente que só exista em commits revertidos ou na arquitetura de 2019. Confira rotas, Compose, queue, session, filesystem, middleware de tenant, models, jobs e canais. Para cada escolha atual, linke uma ADR vigente; para cada risco sem evidência, marque Needs Input em vez de inventar uma mitigação.
```

### Prompt de validação dos diagramas

```text
Revise os C4 C1, C2 e C3 como uma representação do sistema atual. O C2 deve conter todos os containers presentes no docker-compose.yml e informar tecnologia/protocolo nas relações. O C3 deve mostrar somente componentes existentes da aplicação Laravel. Não inclua schema por clínica, Mailhog, Meilisearch ou qualquer componente removido.
```

## Erros da IA encontrados e corrigidos

1. **Meilisearch foi inicialmente sugerido como componente atual.** A evidência que denunciou o erro foi o conjunto `a9de541`, `307e564` e `c99efbb`, três reverts de 2023-06-06, seguido da mensagem em `contexto/slack/geral.md` dizendo que o container foi desligado. A correção foi retirar Meilisearch do HLD e dos C4 e registrar o experimento como candidato que não pedia ADR.
2. **O primeiro retrato tratou schema por clínica como arquitetura vigente.** A contradição apareceu em `contexto/atas/2022-05-20-reuniao-tenancy.md` e nos commits `396964c`, `08fab1a` e `827b1b7`, que migraram para `tenant_id` e removeram o modelo de schemas. A correção foi marcar ADR-002 como `Superseded`, criar ADR-010 e descrever apenas o escopo global no HLD/C4.
3. **Uma versão inicial do desenho deixou o scheduler fora do runtime atual.** A conferência de `docker-compose.yml`, `app/Console/Kernel.php` e `eff7ee9` mostrou que scheduler e worker são containers distintos. O C2 foi corrigido para incluir `scheduler`, Redis, worker e suas relações, sem confundir o scheduler com o cron de 2019.
4. **O motivo econômico da unificação foi aceito por uma leitura superficial.** `contexto/slack/geral.md` atribui a unificação à economia de RDS, mas a ata de 2022 e a fala de Rafael registram que economia não foi o motivo da escolha: o motivo foi eliminar migrations por schema e estado misto. A ADR-010 adota a ata e registra a divergência no contexto, sem transformar a economia em justificativa principal.

## Navegação da entrega

1. Comece por [`docs/adrs/README.md`](docs/adrs/README.md): linha do tempo, relações Mermaid e candidatos descartados.
2. Leia as ADRs `ADR-001` a `ADR-012` diretamente em [`docs/adrs/`](docs/adrs/). Cada uma tem status, data, contexto, opções, decisão, consequências, relações e evidências.
3. Leia [`docs/HLD.md`](docs/HLD.md) para o retrato técnico do `HEAD`, com links para as ADRs vigentes.
4. Abra os diagramas [`docs/c4/horalis-c1.puml`](docs/c4/horalis-c1.puml), [`docs/c4/horalis-c2.puml`](docs/c4/horalis-c2.puml) e [`docs/c4/horalis-c3.puml`](docs/c4/horalis-c3.puml).

## Validações realizadas

- Os três diagramas foram validados com `plantuml/plantuml` em Docker usando `-checkonly`; o comando terminou com código 0.
- `git diff --check` passa.
- Os 12 arquivos ADR estão diretamente em `docs/adrs/`, numerados sem buracos e em ordem cronológica.
- Cada ADR cita hashes e caminhos existentes; os hashes são verificáveis no histórico original preservado pela `main`.
- O último commit original (`683762ff17c93179b597bb06c703a80d82d82d06`) permanece ancestral da branch de entrega.
