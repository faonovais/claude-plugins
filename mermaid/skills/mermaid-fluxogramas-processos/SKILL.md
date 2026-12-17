---
name: "mermaid"
description: "Especialista na sintaxe de todos os diagramas Mermaid (flowchart, swimlane, sequence, class, state, ER, gantt, C4, mindmap, sankey, xychart, architecture, kanban e demais). Use ao criar, corrigir ou validar qualquer diagrama Mermaid ou erro de parse."
---

# Mermaid — sintaxe de todos os diagramas

Skill de sintaxe. Fonte: documentação oficial do Mermaid (mermaid.ai/open-source, barra lateral "Diagram Syntax": 31 tipos de diagrama mais a página de exemplos), lida a partir do texto-fonte da própria documentação. Itens marcados [testado] foram verificados com `mmdc` 11.16.0; blocos ```text não foram validados localmente (exigem versão mais nova ou plugin). Detalhe completo de flowchart e swimlane nas seções 3 a 9; os demais diagramas na seção 10.

## 1. Escolha do tipo de diagrama

| Necessidade | Keyword | Onde |
|---|---|---|
| Sequência e decisões de um processo | `flowchart` (ou `graph`) | 3 |
| Processo por responsável (raias) | `swimlane-beta` (v11.16+) | 3.9 |
| Mensagens no tempo entre participantes (API, integração) | `sequenceDiagram` | 10.1 |
| Modelo de classes / contratos de objetos | `classDiagram` | 10.2 |
| Ciclo de vida de uma entidade, máquina de estados | `stateDiagram-v2` | 10.3 |
| Modelo de dados (DER), dimensões e fatos | `erDiagram` | 10.4 |
| Experiência/satisfação por etapa e ator | `journey` | 10.5 |
| Cronograma, safra, implantação | `gantt` | 10.6 |
| Composição simples (2–5 partes) | `pie` | 10.7 |
| Priorização em matriz 2x2 | `quadrantChart` | 10.8 |
| Rastreabilidade de requisitos | `requirementDiagram` | 10.9 |
| Atores e casos de uso (v12) | `usecase-beta` | 10.10 |
| Branches e releases | `gitGraph` | 10.11 |
| Arquitetura C4 (contexto, container, componente) | `C4Context` e variantes | 10.12 |
| Brainstorm hierárquico | `mindmap` | 10.13 |
| Marcos por período | `timeline` | 10.14 |
| Sequência em estilo de código (plugin) | `zenuml` | 10.15 |
| Fluxo de quantidades entre etapas | `sankey` | 10.16 |
| Barras e linhas num eixo cartesiano | `xychart` / `xychart-beta` | 10.17 |
| Layout manual em grade (camadas, arquitetura simples) | `block` | 10.18 |
| Campos/bits de um registro ou protocolo | `packet` | 10.19 |
| Quadro de tarefas por coluna | `kanban` | 10.20 |
| Infraestrutura/nuvem com ícones | `architecture-beta` | 10.21 |
| Comparar poucas séries em várias dimensões | `radar-beta` | 10.22 |
| Modelagem de eventos (UI, comando, evento) | `eventmodeling` | 10.23 |
| Hierarquia com valores (orçamento, custo) | `treemap-beta` | 10.24 |
| Sobreposição de conjuntos | `venn-beta` | 10.25 |
| Causa raiz (espinha de peixe) | `ishikawa-beta` | 10.26 |
| Mapa de evolução de componentes (Wardley) | `wardley-beta` | 10.27 |
| Enquadramento de problemas por domínio | `cynefin-beta` | 10.28 |
| Árvore de pastas/arquivos | `treeView-beta` | 10.29 |

Critérios de escolha:

- Processo de negócio sem foco em dono: `flowchart`. Com 2+ responsáveis explícitos: `swimlane-beta`; se a versão do renderizador for incerta, `flowchart` com `subgraph` por responsável (funciona em qualquer versão).
- Dados: `erDiagram` para modelo lógico; `flowchart` com `[( )]` para fluxo Fonte → Stage → DW → DM; `architecture-beta` ou `C4Container` para infraestrutura.
- Evolução de uma entidade: `stateDiagram-v2`. Interação entre sistemas no tempo: `sequenceDiagram`. Causa raiz de problema de dados ou processo: `ishikawa-beta`.
- Números: `xychart` (tendência/comparação), `sankey` (fluxo), `treemap-beta` (composição hierárquica). Evitar `pie` quando houver mais de 5 partes ou comparação precisa.
- Tipos `-beta`, `usecase-beta`, `zenuml` e `C4*` são experimentais: sintaxe pode mudar e renderizadores de terceiros podem não suportar. Ver seção 6.

## 2. Fluxo de trabalho

1. Levantar do pedido: gatilho (início), resultado (fim), atores/sistemas, decisões com todas as saídas, exceções e retrabalhos, subprocessos. Se faltar informação que muda a topologia, declarar a hipótese adotada. Não inventar etapas.
2. Escolher tipo (seção 1) e, em flowchart/swimlane, a direção: `TD` para processos longos e estreitos, `LR` para poucos passos ou muitas raias. Para tipos da seção 10, seguir a sintaxe da respectiva subseção.
3. Escrever o código seguindo as convenções (seção 4) e a sintaxe (seção 3).
4. Validar (seção 8) antes de entregar. Corrigir até renderizar sem erro.
5. Entregar o código em bloco ```mermaid, e o SVG/PNG quando possível, mais 1–2 linhas com hipóteses e limitações.

## 3. Referência de sintaxe

### 3.1 Cabeçalho, front matter e direção

```mermaid
---
title: Título opcional
config:
  layout: dagre
  theme: default
  look: classic
---
flowchart TD
    A --> B
```

Direções: `TB`/`TD` (cima→baixo), `BT`, `LR`, `RL`. `flowchart` e `graph` são equivalentes. `;` ao fim da linha é opcional.

Config por diagrama vai no front matter (`config:`), sempre antes do keyword. Em v12 o padrão é `layout: elk`, `theme: redux-color`, `look: neo`; antes era `dagre`/`default`/`classic`. Para resultado idêntico entre versões, declare `layout`, `theme` e `look` explicitamente.

### 3.2 Nós

Formato `id[texto]`. O id é a referência; o texto é o que aparece. Se o nó for redefinido, vale o último texto.

| Sintaxe | Forma | Uso em processos |
|---|---|---|
| `id[Texto]` | Retângulo | Atividade/tarefa |
| `id(Texto)` | Cantos arredondados | Evento/passo |
| `id([Texto])` | Estádio | Início / Fim |
| `id[[Texto]]` | Sub-rotina | Subprocesso |
| `id[(Texto)]` | Cilindro | Banco de dados / ERP |
| `id((Texto))` | Círculo | Conector |
| `id(((Texto)))` | Círculo duplo | Fim explícito |
| `id{Texto}` | Losango | Decisão |
| `id{{Texto}}` | Hexágono | Preparação / condição |
| `id[/Texto/]` | Paralelogramo | Entrada/saída de dados |
| `id[\Texto\]` | Paralelogramo inv. | Entrada/saída de dados |
| `id[/Texto\]`, `id[\Texto/]` | Trapézio | Operação manual / prioridade |
| `id>Texto]` | Assimétrico | Sinal / mensagem |

Sintaxe expandida (v11.3+): `id@{ shape: <nome>, label: "Texto" }`. Formas úteis em processos:

| shape | Significado |
|---|---|
| `rect` / `proc` | Processo |
| `rounded` | Evento |
| `stadium` / `terminal` | Terminador |
| `subproc` / `fr-rect` | Subprocesso |
| `diamond` / `decision` | Decisão |
| `hex` / `prepare` | Preparação |
| `cyl` / `db` | Banco de dados |
| `datastore` | Repositório (DFD) |
| `lean-r` / `lean-l` | Entrada/saída |
| `manual-input` (`sl-rect`) | Entrada manual |
| `trap-t` / `manual` | Operação manual |
| `doc` / `docs` / `lin-doc` | Documento(s) |
| `procs` (`st-rect`) | Múltiplos processos |
| `delay` | Espera |
| `fork` / `join` | Divisão/junção paralela (barra) |
| `sm-circ` / `start` | Início (círculo pequeno) |
| `fr-circ` / `stop` | Fim (círculo emoldurado) |
| `dbl-circ` | Fim (círculo duplo) |
| `f-circ` / `junction` | Junção |
| `cross-circ` / `summary` | Soma/resumo |
| `tag-rect`, `tag-doc` | Processo/documento etiquetado |
| `comment` / `brace-l`, `brace-r`, `braces` | Anotação com chaves |
| `text` | Texto solto |
| `loop-limit` (`notch-pent`) | Limite de laço |
| `event`, `card`, `bolt`, `flag`, `hourglass`, `cloud`, `person`, `bucket`, `folder`, `console`, `browser`, `odd`, `tri`, `flip-tri`, `win-pane`, `bow-rect`, `div-rect`, `lin-rect`, `lin-cyl`, `h-cyl`, `curv-trap`, `trap-b` | Demais formas do catálogo |

```mermaid
flowchart LR
    a@{ shape: sm-circ, label: "Início" } --> b@{ shape: manual-input, label: "Digitar pedido" }
    b --> c@{ shape: doc, label: "Pedido impresso" }
    c --> d@{ shape: delay, label: "Aguardar aprovação" }
    d --> e@{ shape: fr-circ, label: "Fim" }
```

Ícones e imagens (`id@{ icon: "fa:user", form: "square", label: "...", pos: "t", h: 60 }` e `id@{ img: "url", label: "...", w: 60, h: 60, constraint: "on" }`) exigem pacote de ícones registrado ou URL acessível. Evite em entregas que serão renderizadas por CLI.

### 3.3 Texto dos nós e escapes

- Entre aspas duplas qualquer texto: `A["Emitir NF-e (modelo 55)"]`. Regra prática: **sempre usar aspas** em rótulos com parênteses, colchetes, chaves, `/`, `\`, `|`, `#`, `;` ou pontuação.
- Sem aspas, parênteses no rótulo quebram o parse: `A[Emitir NF (55)]` falha [testado].
- Acentos e `%` funcionam sem aspas [testado]. Unicode e emoji: use aspas.
- Quebra de linha: `<br/>` dentro de aspas. Em strings markdown (`"` + crase + `"`), use quebra de linha real e `**negrito**`/`*itálico*`; exigem `htmlLabels: false` no config.
- Entidades: `#quot;`, `#9829;` (decimal) ou nome HTML. Para `#` literal, use `#35;`.
- Comentário: linha própria iniciada por `%%`.

### 3.4 Arestas

| Sintaxe | Resultado |
|---|---|
| `A --> B` | Seta |
| `A --- B` | Linha sem seta |
| `A -->\|Sim\| B` ou `A -- Sim --> B` | Seta com rótulo |
| `A -.-> B`, `A -. texto .-> B` | Pontilhada (fluxo opcional / assíncrono) |
| `A ==> B`, `A == texto ==> B` | Grossa (caminho principal) |
| `A ~~~ B` | Invisível (só posiciona) |
| `A --o B`, `A --x B` | Terminação círculo / cruz |
| `A <--> B`, `A o--o B`, `A x--x B` | Bidirecional |

Comprimento mínimo (mais ranks): acrescente caracteres. `-->` (1), `--->` (2), `---->` (3); grossa `==>`/`===>`; pontilhada `-.->`/`-..->`. Com rótulo central, os extras vão à direita: `B -- Não ----> E`.

Encadeamento: `A --> B --> C`. Múltiplos: `A & B --> C & D` (equivale a 4 arestas). Use com moderação.

Rótulo de aresta com caracteres especiais exige aspas: `A -->|"Valor (R$)"| B`. Sem aspas falha [testado].

ID de aresta (v11.10+) e animação: `A e1@--> B`, depois `e1@{ animate: true }`, `e1@{ animation: fast }` (ou `slow`), `e1@{ curve: linear }`.

### 3.5 Subgraphs (grupos, raias em flowchart, áreas)

```mermaid
flowchart LR
    subgraph fin [Financeiro]
        direction TB
        f1[Conferir] --> f2[Liberar pagamento]
    end
    subgraph ops [Operações]
        o1[Receber mercadoria]
    end
    o1 --> fin
    fin --> fim([Fim])
```

- `subgraph id [Título]`; encerra com `end`. Aninhamento permitido.
- Arestas podem apontar para o subgraph inteiro (`o1 --> fin`).
- `direction` interno é ignorado se qualquer nó do subgraph tiver aresta para fora; o subgraph herda a direção do pai.
- Subgraph recolhível (v11.17+): `id@{ view: collapsed }` — não disponível em versões anteriores.

### 3.6 Estilo

```mermaid
flowchart LR
    A[Início]:::ok --> B{Decisão}:::dec
    B --> C[Fim]
    classDef ok fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20,stroke-width:2px
    classDef dec fill:#fff8e1,stroke:#f9a825,color:#4e342e
    class C ok
    style B stroke-dasharray: 5 5
    linkStyle 0 stroke:#d32f2f,stroke-width:3px
    linkStyle default stroke:#555
```

- `classDef nome prop:valor,prop:valor;` (várias classes: `classDef a,b ...`). Aplicar: `class n1,n2 nome` ou `n1:::nome`.
- A classe `default` vale para todos os nós sem classe.
- `style id prop:valor` para nó isolado. Preferir `classDef` (reuso e consistência).
- `linkStyle <índice|índices separados por vírgula|default> ...`; o índice é a ordem de definição da aresta (começa em 0).
- CSS externo é sobrescrito pelo Mermaid; usar sempre `classDef`.
- Curvas: `config: flowchart: curve: stepBefore|linear|basis|cardinal|natural|monotoneX|...`. Ângulos retos (`step`, `stepBefore`, `stepAfter`) ficam mais limpos em processos.
- Ícones Font Awesome em rótulo: `"fa:fa-user Aprovador"` (exige registro do pacote ou CSS).
- Temas: `default`, `neutral` (P&B/impressão), `dark`, `forest`, `base` (único customizável via `themeVariables`, só aceita cores hex), `redux`, `redux-color`, `redux-dark`, `neo`, `neo-dark`.

```mermaid
---
config:
  theme: base
  themeVariables:
    primaryColor: "#e3f2fd"
    primaryBorderColor: "#1565c0"
    primaryTextColor: "#0d47a1"
    lineColor: "#455a64"
---
flowchart LR
    A[Etapa 1] --> B[Etapa 2]
```

### 3.7 Interação

`click id href "https://url" "tooltip" _blank` ou `click id call fn() "tooltip"`. Só funciona com `securityLevel: 'loose'`; em `strict` (padrão em muitos ambientes) é desativado. Não depender disso em entregas estáticas.

### 3.8 Acessibilidade

```mermaid
flowchart TD
    accTitle: Aprovação de despesa
    accDescr: Solicitação é analisada pelo gestor e aprovada ou devolvida.
    A[Solicitar] --> B{Aprovar?}
    B -->|Sim| C[Pagar]
    B -->|Não| A
```

`accTitle:` (uma linha) e `accDescr:` (uma linha) ou `accDescr { ... }` (várias linhas, sem dois-pontos). Incluir em diagramas destinados a documentação oficial.

### 3.9 Swimlane (`swimlane-beta`, v11.16+, sintaxe em evolução)

Aviso: tipo beta. Cada `subgraph` de nível superior vira uma raia. Nós e arestas usam a sintaxe de flowchart. Direção padrão `TB`.

```mermaid
swimlane-beta LR
    accTitle: Atendimento com escalonamento
    accDescr: Cliente abre chamado, suporte triagem e engenharia corrige quando necessário.

    subgraph cli [Cliente]
        abre([Abrir chamado])
        recebe([Receber retorno])
    end
    subgraph sup [Suporte]
        tria{Resolve no suporte?}
        resp[Responder]
    end
    subgraph eng [Engenharia]
        corrige[Corrigir]
    end

    abre --> tria
    tria -->|Sim| resp --> recebe
    tria -->|Não| corrige --> resp
    classDef alerta fill:#fff2cc,stroke:#d6a500,color:#111
    class corrige alerta
```

Boas práticas oficiais: cada raia = um tipo de responsabilidade; rotular setas que cruzam raias (é onde muda o dono); decisão fica na raia de quem decide; ids estáveis (`subgraph id [Rótulo]`); dividir processos grandes em vários diagramas. Subgraphs aninhados dentro de raias não são o uso documentado: evitar.

## 4. Convenções de notação para processos

- Um único nó de início (`([Início])`) e pelo menos um de fim (`([Fim])`). Cada ramo termina em um fim ou volta a um passo anterior (retrabalho explícito).
- Atividade = verbo no infinitivo + objeto ("Emitir pedido de compra"). Decisão = pergunta com `?` e todas as saídas rotuladas (`Sim`/`Não` ou a condição). Nunca deixar saída de losango sem rótulo.
- Losango com no mínimo 2 saídas. Sem nó órfão e sem aresta duplicada.
- Subprocesso detalhado em outro diagrama: `[[...]]`. Sistema/ERP/banco: `[(...)]`. Documento: `shape: doc`. Paralelismo: `fork`/`join`.
- Caminho feliz (principal) à frente; exceções e retrabalho para a lateral, via `-.->` ou `linkStyle`.
- Ids curtos, ASCII, minúsculos, significativos (`val`, `apr`), sem espaços, sem acentos e fora da lista de reservadas. Rótulos em português com acentos.
- Limite prático: cerca de 15–20 nós por diagrama. Acima disso, dividir por subprocesso (`[[...]]`) ou por fase.
- Cores só com significado (início/fim, decisão, sistema, exceção) via `classDef` no fim do arquivo. Evitar mais de 4–5 classes. Garantir contraste de texto; para impressão, `theme: neutral`.
- Comentários `%%` para seccionar o código em blocos (nós, fluxo, estilos).

Paleta padrão de `classDef` (copiar quando o usuário não definir outra):

```text
classDef inicioFim fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
classDef decisao   fill:#fff8e1,stroke:#f9a825,color:#4e342e
classDef sistema   fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
classDef excecao   fill:#ffebee,stroke:#c62828,color:#b71c1c
```

## 5. Armadilhas de sintaxe (causas comuns de erro de parse)

| Problema | Exemplo que falha | Correção |
|---|---|---|
| Palavra reservada como id: `class`, `end`, `style`, `click`, `subgraph`, `direction`, `classDef`, `linkStyle`, `default` | `class{Dentro do padrão?}` falha [testado]; `A --> end` falha [testado]; `style[Passo]` falha [testado] | Usar ids como `cls`, `fim`, `estilo`. Evitar também `default` |
| `end` minúsculo como texto/id | `A --> end` | `End`, `END` ou aspas no rótulo (`A["end"]`) |
| Aresta começando por `o` ou `x` | `A---oB` vira aresta com círculo | Espaço ou maiúscula: `A --- oB`, `A---OB` |
| Parênteses/colchetes/chaves em rótulo sem aspas | `A[NF (55)]` falha [testado] | `A["NF (55)"]` |
| Parênteses em rótulo de aresta sem aspas | `A -->\|Valor (R$)\| B` falha [testado] | `A -->\|"Valor (R$)"\| B` |
| `#` em rótulo | Interpretado como entidade | `#35;` ou aspas |
| Id numérico puro | Funciona, mas confunde | Prefixar (`n1`, `p2`) |
| `<br>` fora de aspas | Quebra de parse | `"linha1<br/>linha2"` |
| Subgraph sem `end` | Parse error | Todo `subgraph` fecha com `end` |
| `direction` dentro de subgraph com ligação externa | Ignorado | Remover ou reestruturar |
| Rótulo com `"` interno | Quebra aspas | `#quot;` |
| Comentário na mesma linha do código | Não suportado | `%%` em linha própria |
| Vírgulas em `stroke-dasharray` dentro de `classDef` | Delimitador | Escapar `\,` ou usar `style` com espaços (`5 5`) |
| Cor por nome em `themeVariables` | Ignorada | Hex `#rrggbb` |
| `swimlane-beta` em renderizador antigo (<11.16) | Diagrama desconhecido | Cair para `flowchart` com `subgraph` |
| Acento em rótulo de `sankey` | `Armazém` gera Parse error em 11.16 [testado] | Usar ASCII ou validar na versão-alvo |
| Categoria de `xychart` com `/` ou símbolo sem aspas | `x-axis [21/22]` falha [testado] | `x-axis ["21/22"]` |
| `id` com hífen em `requirementDiagram` | `id: RF-01` falha [testado] | `id: "RF-01"` ou `RF_01` |
| Tipo novo em renderizador antigo (`usecase-beta`, `wardley-beta`, `eventmodeling`...) | `UnknownDiagramError` | Conferir a versão na seção 6 e atualizar o `mmdc` |
| Indentação inconsistente em `mindmap`, `ishikawa-beta`, `treemap-beta`, `treeView-beta`, `kanban` | Hierarquia errada | Espaços, um nível fixo (2 ou 4), sem tabs misturados |

## 6. Compatibilidade de versão

- `@{ shape: ... }`: v11.3+. ID de aresta com curve: v11.10+. `swimlane-beta`: v11.16+. `view: collapsed`: v11.17+. v12: ELK/neo/redux-color por padrão.
- GitHub, GitLab, Notion e Obsidian embutem versões próprias, frequentemente atrás da última. Se o destino for um deles, preferir sintaxe clássica (`[]`, `()`, `{}`, `[[ ]]`, `[( )]`) e evitar `@{}` e swimlane.
- Em v12, `flowchart-elk` não é mais necessário; `layout: elk` já é o padrão.

Versões mínimas e nomes de keyword por tipo (segundo a documentação; `-beta` e variantes testados em `mmdc` 11.16):

| Tipo | Versão / observação |
|---|---|
| `sequenceDiagram` | `create`/`destroy` v10.3+; setas bidirecionais v11+; `autonumber <início> <inc>` v11.15+; tipos de participante `@{ "type": ... }` em versões recentes |
| `classDiagram` | rótulo de namespace e aninhamento v11.15+ |
| `erDiagram` | tipo opcional `string?` v11.16+; `subgraph` v11.17+ |
| `gantt` | `tickInterval` em ms/s v10.3+; `until` v10.9+; `weekend` v11+ |
| `pie` | `donutHole`, `legendPosition`, `highlightSlice` v11.16+ |
| `sankey` | v10.3+; `sankey` e `sankey-beta` aceitos em 11.16; opções `labelStyle`, `nodeWidth`, `nodePadding`, `nodeColors` v11.15+ |
| `xychart` | `xychart` e `xychart-beta` aceitos em 11.16; `showDataLabel` v11.14+; rótulo por ponto v11.16+ |
| `block` | `block` e `block-beta` aceitos em 11.16 |
| `packet` | v11+; contagem `+N` v11.7+ |
| `architecture-beta` | v11.1+; `align` v11.16+; `randomize` v11.14+ |
| `radar-beta` | v11.6+ |
| `ishikawa-beta`, `venn-beta` | v11.12.3+ |
| `wardley-beta`, `treeView-beta` | v11.14+ |
| `eventmodeling` | v11.15+ |
| `cynefin-beta` | v11.16+ |
| `swimlane-beta` | v11.16+ |
| `usecase-beta` | v12; **falha em `mmdc` 11.16** [testado] |
| `timeline` | direção `TD` v11.14+ |
| `mindmap` | embutido desde 9.4 |
| `zenuml` | plugin externo `mermaid-zenuml`; não renderiza sem registro |
| `C4*` | experimental |

Regras gerais válidas para todos os tipos: front matter `---` com `title:` e `config:` antes do keyword; comentário `%%` em linha própria; `accTitle:` e `accDescr:` em qualquer tipo; temas e `look` (`classic`, `neo`, `handDrawn`) valem para a maioria, com exceções documentadas (Wardley e Cynefin não suportam `handDrawn`).

## 7. Templates

Fluxograma com decisão, retrabalho, subprocesso e sistema:

```mermaid
---
title: Aprovação de pedido de compra
config:
  layout: dagre
---
flowchart TD
    %% nós
    ini([Início])
    sol[Registrar solicitação de compra]
    val{Dados completos?}
    ajus[Solicitar ajustes ao requisitante]
    cot[[Cotação com fornecedores]]
    apr{Valor acima da alçada?}
    dir[Aprovação da diretoria]
    ger[Aprovação do gerente]
    ped[Emitir pedido de compra]
    erp[(ERP - Pedidos)]
    fim([Fim])

    %% fluxo
    ini --> sol --> val
    val -->|Não| ajus --> sol
    val -->|Sim| cot --> apr
    apr -->|Sim| dir --> ped
    apr -->|Não| ger --> ped
    ped --> erp --> fim

    %% estilos
    classDef inicioFim fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
    classDef decisao fill:#fff8e1,stroke:#f9a825,color:#4e342e
    classDef sistema fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
    class ini,fim inicioFim
    class val,apr decisao
    class erp sistema
```

Paralelismo (fork/join):

```mermaid
flowchart LR
    a([Início]) --> f1@{ shape: fork, label: "Fork" }
    f1 --> b[Validar crédito]
    f1 --> c[Reservar estoque]
    b --> j1@{ shape: fork, label: "Join" }
    c --> j1
    j1 --> d[Faturar] --> e@{ shape: dbl-circ, label: "Fim" }
```

Raias com decisão e rejeição:

```mermaid
swimlane-beta LR
    subgraph portaria [Portaria]
        chega([Caminhão chega])
        pesa1[Pesagem de entrada]
    end
    subgraph lab [Laboratório]
        amostra[Coletar amostra]
        cls{Dentro do padrão?}
    end
    subgraph armazem [Armazém]
        desc[Descarregar]
        pesa2[Pesagem de saída]
        rej([Carga rejeitada])
        fim([Entrada concluída])
    end
    chega --> pesa1 --> amostra --> cls
    cls -->|Sim| desc --> pesa2 --> fim
    cls -->|Não| rej
```

## 8. Validação e renderização (obrigatório antes de entregar)

Ordem de preferência:

1. Ferramenta MCP `validate_and_render_mermaid_diagram` (Mermaid Chart), se disponível na sessão.
2. CLI local:

```text
mmdc -p puppeteer.json -i diagrama.mmd -o diagrama.svg
mmdc -p puppeteer.json -i diagrama.mmd -o diagrama.png -s 2 -b white
```

   Em ambiente sem sandbox, `puppeteer.json` deve conter `{"args":["--no-sandbox","--disable-setuid-sandbox"]}` e, se o Chromium não for encontrado, `"executablePath"` apontando para o binário instalado. Instalação: `npm i -g @mermaid-js/mermaid-cli`. Anotar a versão do `mmdc --version`: ela define o que o validador aceita (ex.: swimlane exige 11.16+).
3. Sem nenhuma das duas: revisar manualmente pela tabela de armadilhas (seção 5) e avisar que o diagrama não foi renderizado.

Em erro `Parse error on line N`, olhar a linha N e a anterior: a causa quase sempre é id reservado, parêntese sem aspas ou `end`/`subgraph` desbalanceado. Depois de renderizar PNG, abrir a imagem e conferir: rótulos cortados, setas cruzadas em excesso, saída de decisão sem rótulo.

HTML autônomo, quando solicitado:

```text
<pre class="mermaid">…código…</pre>
<script type="module">
  import mermaid from 'https://cdn.jsdelivr.net/npm/mermaid@12/dist/mermaid.esm.min.mjs';
  mermaid.initialize({ startOnLoad: true });
</script>
```

Segurança: ao renderizar texto de terceiros, manter `securityLevel: 'strict'` (padrão) ou `sandbox`; `loose` só para conteúdo confiável.

## 9. Checklist final

- [ ] Renderizou sem erro na versão-alvo.
- [ ] Início e fim presentes; nenhum nó órfão; todo ramo termina.
- [ ] Toda saída de decisão rotulada; rótulos especiais entre aspas.
- [ ] Nenhum id reservado; ids consistentes entre definição e uso.
- [ ] Raias refletem responsáveis reais; handoffs rotulados (swimlane).
- [ ] `classDef` mínimos e com significado; legível em P&B.
- [ ] Hipóteses assumidas informadas ao usuário.

## 10. Demais diagramas: referência por tipo

Cada subseção traz keyword, sintaxe essencial, armadilhas e um exemplo. Exemplos em ```mermaid foram renderizados com `mmdc` 11.16 [testado]; blocos ```text não.

### 10.1 Sequence — `sequenceDiagram`

Uso: mensagens no tempo entre participantes (integração, API, atendimento).

- Participantes: `participant A`, `actor A`, alias `participant A as Texto longo`. Ordem = ordem da primeira aparição. Tipos (versões recentes): `participant A@{ "type": "boundary" }` com `boundary`, `control`, `entity`, `database`, `collections`, `queue`; alias inline `@{ "type": "database", "alias": "Banco" }` (o `as` externo prevalece).
- Criar/destruir (v10.3+): `create participant C`, `create actor D as Donald`, `destroy C` antes da mensagem correspondente.
- Setas: `->` `-->` (linha sem ponta, sólida/pontilhada); `->>` `-->>` (ponta); `<<->>` `<<-->>` (bidirecional, v11+); `-x` `--x` (cruz); `-)` `--)` (assíncrona). Meias-setas (v11.12.3+) e conexões centrais `A->>()B` (v11.12.3+) existem; evitar fora de necessidade.
- Ativação: `A->>+B: msg` e `B-->>-A: resp` (empilháveis), ou `activate A` / `deactivate A`.
- Notas: `Note right of A: txt`, `Note left of A: txt`, `Note over A,B: txt`.
- Blocos (todos fecham com `end`): `loop texto`, `alt texto` / `else texto`, `opt texto`, `par texto` / `and texto`, `critical texto` / `option texto`, `break texto`, `rect rgb(191, 223, 255)` (destaque de fundo, aninhável).
- Agrupar participantes: `box Aqua Nome` ... `end` (cor antes da descrição; `rgb()`, `rgba()`, `hsl()`, `transparent`; hex `#` NÃO suportado).
- `autonumber` (v11.15+: `autonumber <início> <incremento>`); menus: `link A: Rótulo @ https://url`.
- Escapes: `#59;` para `;` literal; `#9829;`. Comentário `%%` em linha própria. Quebra de linha na mensagem: `<br/>`.
- Armadilha: `end` minúsculo em texto quebra; use `(end)`, `[end]` ou aspas.

```mermaid
sequenceDiagram
    autonumber
    participant U as Usuário
    participant API@{ "type": "boundary", "alias": "API Gateway" }
    participant DB@{ "type": "database", "alias": "Banco" }
    U->>+API: Solicitar relatório
    API->>+DB: Consultar dados
    DB-->>-API: Resultado
    alt Dados encontrados
        API-->>U: 200 + relatório
    else Sem dados
        API-->>U: 204
    end
    Note over U,API: Timeout de 30 s
    API-)U: Notificação assíncrona
    deactivate API
```

### 10.2 Classe — `classDiagram`

Uso: modelo de classes/entidades de domínio, contratos de objetos.

- Classe: `class A`, rótulo `class A["Rótulo livre"]`, nome com espaço entre crases `` class `Nome X` ``. Genéricos `List~int~` (sem vírgula dentro do genérico; o tipo genérico não faz parte do nome da classe).
- Membros: `A : +String nome`, `A : +metodo(arg) Tipo`, ou em bloco `class A { +String nome  +metodo() }`. Visibilidade `+` `-` `#` `~`; método abstrato `*` e estático `$` no fim.
- Anotações: `<<interface>>`, `<<abstract>>`, `<<service>>`, `<<enumeration>>` (em linha própria ou dentro do bloco).
- Relações: `<|--` herança; `*--` composição; `o--` agregação; `-->` associação; `--` link; `..>` dependência; `..|>` realização; `..` link tracejado. Rótulo: `A --> B : texto`. Cardinalidade entre aspas: `Cliente "1" --> "*" Pedido : faz`.
- `namespace Nome { class X }` (rótulo `namespace Id["Rótulo"]` v11.15+; aninhamento v11.15+; `hierarchicalNamespaces: false` no config para compactar).
- `direction TB|BT|LR|RL`; notas: `note "txt"` e `note for A "txt"`.
- Estilo: `style A fill:#f9f,stroke:#333`; `classDef nome fill:#f96`; `class A nome`; `A:::nome` (não combinar o atalho `:::` com relação na mesma linha).
- Interação: `click A href "url" "tooltip"` / `click A call fn()` (só com `securityLevel: loose`). Config: `config: class: hideEmptyMembersBox: true`.

```mermaid
classDiagram
    direction LR
    class Pedido {
        +int numero
        +Date emissao
        +totalizar() Decimal
    }
    class Cliente {
        +String nome
    }
    class Status {
        <<enumeration>>
        ABERTO
        FATURADO
    }
    Cliente "1" --> "*" Pedido : faz
    Pedido --> Status
    note for Pedido "Totaliza itens e impostos"
```

### 10.3 Estados — `stateDiagram-v2`

Uso: ciclo de vida de uma entidade (pedido, contrato, safra) e máquinas de estado.

- `stateDiagram-v2` (preferir) ou `stateDiagram`. Estado: `id`, `state "Descrição longa" as s2`, `s2 : Descrição`.
- Transição `s1 --> s2` ou `s1 --> s2: Evento`. Início/fim: `[*]`.
- Composto: `state Nome { [*] --> a  a --> [*] }`, aninhável; não há transição entre estados internos de compostos diferentes.
- `state if_state <<choice>>`, `state f <<fork>>`, `state j <<join>>`. Concorrência com `--` dentro do composto.
- Notas: `note right of S : txt` ou bloco `note left of S ... end note`.
- `direction LR|TB|BT|RL` (também dentro de composto). Comentário `%%`.
- Estilo: `classDef nome fill:#f00,color:white`; `class S1, S2 nome`; `S1:::nome`. Limitações: classDef não aplica a `[*]` nem a/ dentro de estados compostos.
- Armadilha: nome com espaço exige declarar o id antes (`id: descrição`) e referenciar o id.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Rascunho
    Rascunho --> Aprovacao: Enviar
    state decisao <<choice>>
    Aprovacao --> decisao
    decisao --> Aprovado: valor <= alçada
    decisao --> Diretoria: valor > alçada
    Diretoria --> Aprovado
    Aprovado --> [*]
    note right of Diretoria : Alçada acima de R$ 50 mil
    classDef final fill:#e8f5e9,stroke:#2e7d32
    class Aprovado final
```

### 10.4 Entidade-relacionamento — `erDiagram`

Uso: modelo lógico de dados, DER, relacionamentos de tabelas.

- Relação: `ENTIDADE1 <esq><linha><dir> ENTIDADE2 : rótulo`. Marcadores esquerda/direita: `|o` / `o|` zero ou um; `||` / `||` exatamente um; `}o` / `o{` zero ou mais; `}|` / `|{` um ou mais. Linha `--` identificante (sólida), `..` não identificante (tracejada).
- Aliases textuais: `CAR 1 to zero or more NAMED-DRIVER : allows`, `many(0) optionally to 0+`, `only one`.
- Nomes com espaço entre aspas: `"Customer Domain"`. Rótulo de relação com espaço entre aspas.
- Atributos: `ENTIDADE { tipo nome PK, FK, UK "comentário" }`; tipo pode ter `[]` e `(99)`; tipo opcional `string?` (v11.16+). Chaves: `PK`, `FK`, `UK` (combináveis: `PK, FK`).
- Alias de entidade: `p[Pessoa] { ... }`; `a["Conta do cliente"]`.
- `direction TB|BT|LR|RL`; subgraph (v11.17+): `subgraph titulo ... end`.
- Estilo: `style id fill:#f9f`; `classDef`; `class`; `ENTIDADE:::classe`; `classDef default ...`.
- Config: `layout: dagre` (ELK é o padrão na v12). Comentários não podem conter aspas duplas; sem markdown/Unicode em definição de chaves.
- Para DW: relações `||--o{` de dimensão para fato; `PK`/`FK` documentam a granularidade.

```mermaid
erDiagram
    DIM_SAFRA ||--o{ FATO_COLHEITA : "ocorre em"
    DIM_TALHAO ||--o{ FATO_COLHEITA : "colhido em"
    DIM_SAFRA {
        int sk_safra PK
        string cd_safra UK
        string ds_cultura
    }
    DIM_TALHAO {
        int sk_talhao PK
        string nm_talhao
        float area_ha
    }
    FATO_COLHEITA {
        int sk_safra FK
        int sk_talhao FK
        float qt_sacas "Sacas de 60 kg"
    }
```

### 10.5 Jornada do usuário — `journey`

Uso: etapas e satisfação (1 a 5) por ator.

- `journey`, `title Texto`, `section Nome`, tarefa `Nome da tarefa: <pontuação 1..5>: Ator1, Ator2`.

```mermaid
journey
    title Atendimento de chamado
    section Abertura
      Abrir chamado: 3: Cliente
      Triar: 4: Suporte
    section Resolução
      Corrigir: 2: Engenharia, Suporte
      Confirmar solução: 5: Cliente
```

### 10.6 Gantt — `gantt`

Uso: cronograma de projeto, safra, implantação.

- Cabeçalho: `title`, `dateFormat YYYY-MM-DD` (tokens `YYYY MM DD HH mm ss X x`), `axisFormat %d/%m` (tokens d3: `%d %m %Y %b %H:%M`), `tickInterval 1week` (`millisecond|second|minute|hour|day|week|month`), `weekday monday`, `excludes weekends` (ou datas, ou nome do dia; **não** `weekdays`), `weekend friday` (v11+), `todayMarker off` ou `todayMarker stroke-width:5px,stroke:#0f0`, `displayMode: compact` (front matter).
- `section Nome`; tarefa: `Título : [tags,] [id,] [início,] fim|duração`. Tags: `done`, `active`, `crit`, `milestone`, `vert` (marcador vertical, sem linha própria). Início pode ser data ou `after id1 id2`; fim pode ser data, duração (`5d`, `24h`, `1w`, `2m`; unidades `ms s m h d w M y`) ou `until id` (v10.9+).
- Sem início: começa quando a tarefa anterior termina. Duração inválida vira 0 silenciosamente.
- Interação `click id href "url"` / `click id call fn()` só com `loose`. Comentário `%%` em linha própria.
- Armadilha: `dateFormat X` + `axisFormat %s` transforma o Gantt em gráfico de barras.

```mermaid
gantt
    title Implantação do ERP
    dateFormat YYYY-MM-DD
    axisFormat %d/%m
    excludes weekends
    section Levantamento
    Mapear processos      :done,   lev, 2026-03-02, 10d
    Validar escopo        :active, val, after lev, 5d
    section Construção
    Parametrizar módulos  :crit, par, after val, 15d
    Migrar dados          :mig, after val, 12d
    Go-live               :milestone, gl, after par, 0d
```

### 10.7 Pizza — `pie`

Uso: composição simples (poucas fatias). Para análise, prefira barras; pizza só com 2–5 categorias.

- `pie [showData]`, `title Texto` (pode vir na mesma linha: `pie title Texto`), fatias `"Rótulo" : valor`. Valores devem ser positivos e maiores que zero (negativo gera erro).
- Config (front matter, v11.16+): `config: pie: textPosition: 0.5` (0 centro a 1 borda; padrão 0.75), `donutHole: 0.4` (0 a 0.9), `legendPosition: top|bottom|left|right|center`, `highlightSlice: Rótulo`.

```mermaid
---
config:
  pie:
    donutHole: 0.4
---
pie showData
    title Área por cultura (ha)
    "Soja" : 5200
    "Milho" : 2100
    "Algodão" : 1400
```

### 10.8 Quadrante — `quadrantChart`

Uso: priorização em matriz 2x2 (esforço x impacto, urgência x importância).

- `title`, `x-axis Esquerda --> Direita`, `y-axis Baixo --> Cima` (só o primeiro texto também vale), `quadrant-1` (superior direito), `quadrant-2` (superior esquerdo), `quadrant-3` (inferior esquerdo), `quadrant-4` (inferior direito).
- Pontos: `Nome: [x, y]` com x e y entre 0 e 1. Estilo direto: `Nome: [0.3, 0.6] radius: 12, color: #ff3300, stroke-color: #10f0f0, stroke-width: 5px`; classe: `Nome:::classe: [x, y]` com `classDef classe color: #109060, radius: 10`. Precedência: estilo direto, classe, tema.
- Config: `config: quadrantChart: chartWidth: 500, chartHeight: 500`, `xAxisPosition`, `yAxisPosition`; tema: `quadrant1Fill`, `quadrant1TextFill`, `quadrantPointFill` etc.

```mermaid
quadrantChart
    title Priorização de melhorias
    x-axis Baixo esforço --> Alto esforço
    y-axis Baixo impacto --> Alto impacto
    quadrant-1 Planejar
    quadrant-2 Fazer já
    quadrant-3 Descartar
    quadrant-4 Avaliar
    Padronizar cadastro: [0.25, 0.85]
    Integrar ERP e BI: [0.7, 0.8]
    Trocar fonte do relatório: [0.15, 0.2]
```

### 10.9 Requisitos — `requirementDiagram`

Uso: rastreabilidade de requisitos (SysML): requisito, elemento que o atende, verificação.

- Requisito: `<tipo> nome { id: ... text: ... risk: <risco> verifymethod: <método> }`. Tipos: `requirement`, `functionalRequirement`, `interfaceRequirement`, `performanceRequirement`, `physicalRequirement`, `designConstraint`. Risco: `Low`, `Medium`, `High`. Método: `Analysis`, `Inspection`, `Test`, `Demonstration`.
- Elemento: `element nome { type: texto  docref: referência }`.
- Relação: `origem - <tipo> -> destino` ou `destino <- <tipo> - origem`. Tipos: `contains`, `copies`, `derives`, `satisfies`, `verifies`, `refines`, `traces`.
- `id:` com hífen exige aspas (`id: "RF-01"`; `id: RF-01` falha [testado]); `1.1` e `RF_01` funcionam.
- `direction LR`; estilo: `style nome fill:#ffa,stroke:#000`, `classDef`, `class a,b classe`, `nome:::classe`. Texto com markdown entre aspas.

```mermaid
requirementDiagram
    direction LR
    functionalRequirement rf1 {
        id: "RF-01"
        text: O sistema deve gerar o pedido de compra aprovado
        risk: medium
        verifymethod: test
    }
    element erp {
        type: sistema
        docref: erp/pedidos
    }
    erp - satisfies -> rf1
```

### 10.10 Casos de uso — `usecase-beta`

Aviso: beta, v12+. Não renderiza com `mmdc` 11.16 (`UnknownDiagramError`) [testado]; exemplo abaixo não foi validado localmente.

- Ator: `actor Nome`, `actor Id("Rótulo")`; variantes `@{ type: hollow }`, `@{ icon: "fa:user" }`, `@{ business: true }`; estereótipo `<<Employee>>`.
- Caso de uso: `Id("Rótulo")` ou `Id[Rótulo]` ou `"Texto solto"`.
- Fronteira: `systemBoundary Nome` (ou `systemBoundary id["Rótulo"]@{ type: package }`) ... `end`.
- Relações: `A --> B` associação; `A -- texto --> B`; `A ..> : include B`; `A ..> : extend B`; `A --|> B` generalização; `o--`, `--o`, `--x`; id de aresta `e1@-->` com `e1@{ animation: fast }`.
- `json Nome@{ ... }` (tabela JSON), `note for Id "texto"`, `direction LR`, `classDef`/`class`/`style`/`:::`, `accTitle`/`accDescr`. Comentário `%%`. Config: `config: usecase: nodeSpacing, rankSpacing, colorScheme`.

```text
usecase-beta
direction LR
actor Cliente
actor Suporte
systemBoundary Loja
  Navegar("Navegar no catálogo")
  Comprar("Finalizar compra")
end
Cliente --> Navegar
Cliente --> Comprar
Suporte --> Comprar
Comprar ..> : include Navegar
```

### 10.11 Git — `gitGraph`

Uso: estratégia de branches/releases.

- Início: `gitGraph` (opcional `gitGraph LR:` padrão, `TB:` v10.3+, `BT:` v11+).
- Comandos: `commit` (opções `id: "x"`, `tag: "v1.0"`, `type: NORMAL|REVERSE|HIGHLIGHT`), `branch nome` (opção `order: n`), `checkout nome` (ou `switch nome`), `merge nome` (opções `id:`, `tag:`, `type:`), `cherry-pick id:"X"` (merge commit exige `parent:"Y"`). Branch padrão `main`.
- Config (front matter): `gitGraph: showBranches, showCommitLabel, mainBranchName, mainBranchOrder, parallelCommits (v10.8+), rotateCommitLabel`.

```mermaid
gitGraph
    commit id: "init"
    branch develop
    checkout develop
    commit id: "feat A"
    commit id: "feat B"
    checkout main
    merge develop id: "release" tag: "v1.0.0"
    branch hotfix
    commit id: "fix" type: HIGHLIGHT
    checkout main
    merge hotfix
```

### 10.12 C4 — `C4Context`, `C4Container`, `C4Component`, `C4Dynamic`, `C4Deployment`

Aviso: experimental. Layout fixo, sem controle fino; rótulos longos podem sobrepor. Ajustar com `UpdateRelStyle(... $offsetX, $offsetY)` e `UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="1")`.

- Pessoas/sistemas (alias, rótulo, descrição opcional): `Person`, `Person_Ext`, `System`, `SystemDb`, `SystemQueue`, `System_Ext`, `SystemDb_Ext`, `SystemQueue_Ext`.
- Containers (`alias, rótulo, tecnologia, descrição`): `Container`, `ContainerDb`, `ContainerQueue` e variantes `_Ext`. Componentes: `Component`, `ComponentDb`, `ComponentQueue` e `_Ext`.
- Fronteiras (com `{ ... }`): `Boundary(alias, rótulo, tipo)`, `Enterprise_Boundary`, `System_Boundary`, `Container_Boundary`. Deployment: `Deployment_Node(alias, rótulo, tipo, descrição)`, `Node`, `Node_L`, `Node_R`.
- Relações: `Rel(de, para, rótulo, tecnologia)`, `BiRel`, `Rel_U`, `Rel_D`, `Rel_L`, `Rel_R`, `Rel_Back`, `RelIndex` (em C4Dynamic a ordem das `Rel` define a sequência).
- Estilo: `UpdateElementStyle(alias, $bgColor="grey", $fontColor="red", $borderColor="red")`, `UpdateRelStyle(de, para, $textColor, $lineColor, $offsetX, $offsetY)`.
- Não suportados: `AddElementTag`, `AddRelTag`, sprites, tags, legendas. Quebra de linha no texto: `<br/>`. `config: c4: wrap: false`.

```mermaid
C4Context
    title Contexto - Plataforma de dados
    Person(analista, "Analista", "Consome relatórios")
    System(bi, "Power BI", "Modelo semântico e relatórios")
    SystemDb(dw, "Data Warehouse", "PostgreSQL")
    System_Ext(erp, "ERP Agrimanager", "Sistema transacional")
    Rel(analista, bi, "Usa")
    Rel(bi, dw, "Lê", "SQL")
    Rel(erp, dw, "Carga ETL", "Diária")
```

### 10.13 Mapa mental — `mindmap`

Aviso: experimental (sintaxe estável, exceto ícones). Hierarquia por **indentação**.

- Primeiro nó é a raiz; filhos são mais indentados. Indentação ambígua é resolvida pelo ancestral mais próximo. Use espaços consistentes (sem tabs misturados).
- Formas: `id[quadrado]`, `id(arredondado)`, `id((círculo))`, `id))bang((`, `id)nuvem(`, `id{{hexágono}}`; sem delimitador = forma padrão.
- Ícone na linha seguinte ao nó: `::icon(fa fa-book)` (exige a fonte de ícones na página).
- Classe: `:::urgent large` na linha seguinte ao nó (CSS da página).
- Texto markdown: aspas duplas + crase + texto com `**negrito**` e quebra de linha real + crase + aspas duplas.
- Layout padrão `cose-bilkent` (mindmap não usa ELK por padrão).

```mermaid
mindmap
  root((Projeto ERP))
    Escopo
      Compras
      Estoque
      Financeiro
    Riscos
      Dados cadastrais ruins
      Internet instável
    Entregas
      Parametrização
      Treinamento
```

### 10.14 Linha do tempo — `timeline`

- `timeline` (v11.14+: `timeline TD` ou `LR`, padrão `LR`), `title Texto`, `section Nome` (agrupa períodos e define a cor), evento: `período : evento` e vários eventos por período: `2004 : Facebook : Google` ou linha seguinte iniciando com `:`.
- Quebra de linha: `<br>`. Sem `section`, cada período recebe uma cor.
- Config: `timeline: disableMulticolor: true`; tema: `cScale0..cScale11` e `cScaleLabel0..cScaleLabel11` (hex).

```mermaid
timeline
    title Implantação por fase
    section 2026 S1
        Mar : Levantamento : Diagnóstico
        Mai : Parametrização
    section 2026 S2
        Ago : Migração de dados
        Out : Go-live : Suporte assistido
```

### 10.15 ZenUML — `zenuml`

Aviso: diagrama **externo** e experimental; exige registrar o plugin (`mermaid-zenuml` + `mermaid.registerExternalDiagrams([zenuml])`). Não renderiza com `mmdc` puro, GitHub ou renderizadores sem o plugin. Para sequência geral, prefira `sequenceDiagram`.

- Anotadores: `@Actor Alice`, `@Database Bob`; mensagem `A->B: texto`; síncrona `A.metodo(args) { B.aninhada() }`; resposta `a = A.metodo()` ou `return x`; `if(cond) { } else { }`, `try { } catch { } finally { }`; comentário `//`.

```text
zenuml
    title Pedido
    @Actor Cliente
    @Database ERP
    Cliente->ERP.criarPedido(itens) {
      if(estoque) {
        return pedido
      } else {
        return erro
      }
    }
```

### 10.16 Sankey — `sankey`

Uso: fluxo de quantidades entre etapas (balanço de massa, custo por centro, fluxo de grãos). Experimental (v10.3+). Sintaxe é CSV.

- Corpo: linhas `origem,destino,valor`. Linhas em branco permitidas; comentário `%%`. Campo com vírgula entre aspas duplas: `"Aquecimento, casas"`; aspas internas duplicadas `""`.
- Sem cabeçalho de CSV. Valores numéricos positivos.
- Config (front matter `config: sankey:`): `showValues` (true/false), `linkColor` (`source`, `target`, `gradient` ou hex), `nodeAlignment` (`justify`, `center`, `left`, `right`), `width`, `height`; v11.15+: `labelStyle: legacy|outlined`, `nodeWidth`, `nodePadding`, `nodeColors` (mapa nó→cor).
- Armadilha: `sankey` e `sankey-beta` funcionam em 11.16 [testado]. **Caracteres acentuados em rótulos falharam no parser (Parse error), mesmo entre aspas** [testado em 11.16]: usar ASCII (`Armazem proprio`) ou validar na versão-alvo.

```mermaid
---
config:
  sankey:
    showValues: true
    linkColor: gradient
---
sankey
Colheita,Armazem proprio,7000
Colheita,Armazem terceiro,3000
Armazem proprio,Venda spot,4000
Armazem proprio,Contrato futuro,3000
Armazem terceiro,Venda spot,3000
```

### 10.17 Gráfico XY — `xychart`

Uso: barras e linhas combinadas num eixo cartesiano. `xychart` e `xychart-beta` funcionam em 11.16 [testado]; versões mais antigas só aceitam `-beta`.

- `title "Texto"` (aspas se houver espaço); categorias com `/`, espaço ou símbolo exigem aspas (`[21/22]` sem aspas falha [testado]); `x-axis [jan, feb, "mar 2"]` (categorias) ou `x-axis "Título" 0 --> 100` (numérico); `y-axis "Título" min --> max`; eixos opcionais (faixa automática).
- Séries: `bar [..]`, `line [..]` (várias permitidas). Rótulo de série/legenda: `line "avg" [..]`. Rótulo por ponto em linha (v11.16+): `line [540 "PaLM", 65, 34 "Llama"]` (só em `line`).
- Orientação: `xychart horizontal` (palavra-chave após `xychart`; aceito em 11.16 [testado]).
- Config: `config: xyChart: width, height, showDataLabel (v11.14+), showDataLabelOutsideBar, chartOrientation, showTitle, showLegend`; tema: `themeVariables: xyChart: plotColorPalette: "#000000, #0000FF"`, `titleColor`, `backgroundColor`.

```mermaid
xychart-beta
    title "Produtividade por safra"
    x-axis ["21/22", "22/23", "23/24", "24/25"]
    y-axis "sc/ha" 40 --> 80
    bar [58, 62, 65, 61]
    line [58, 62, 65, 61]
```

### 10.18 Blocos — `block`

Uso: layout manual em grade (arquitetura, esquema de camadas). Posicionamento é **manual**; o motor não otimiza.

- `block` (versões antigas: `block-beta`; ambos funcionam em 11.16 [testado]). `columns N` define a grade; blocos vão preenchendo as linhas. Largura: `b:2` ocupa 2 colunas. `space` ou `space:3` cria vazios.
- Composto: `block:grupo:2` ... `end` com `columns` próprio.
- Formas como no flowchart, **com aspas no texto**: `id["txt"]`, `id("txt")`, `id(["txt"])`, `id[["txt"]]`, `id[("txt")]`, `id(("txt"))`, `id{"txt"}`, `id{{"txt"}}`, `id>"txt"]`, `id[/"txt"/]`.
- Setas em bloco: `seta<["rótulo"]>(right|left|up|down|x|y|x, down)`.
- Ligações: `A --> B`, `A -- "texto" --> B` (precisa de `space` entre eles para não ficarem colados).
- Estilo: `style id fill:#969,stroke:#333` (dois-pontos obrigatório), `classDef`, `class A,B nome`.

```mermaid
block
  columns 3
  Origem["ERP"] seta1<[" "]>(right) Stage[("Stage")]
  space:2 seta2<[" "]>(down)
  Modelo["Modelo semântico"] seta3<[" "]>(left) DW[("DW")]
  classDef fonte fill:#e3f2fd,stroke:#1565c0
  class Origem fonte
```

### 10.19 Pacote — `packet`

Uso: layout de bits/campos (protocolos, registros de arquivo posicional, layouts de integração).

- `packet` (v11+; versões antigas `packet-beta`), `title Texto` (ou front matter). Campo: `início-fim: "Descrição"` ou bit único `início: "Descrição"`. Por contagem (v11.7+): `+8: "Descrição"` (começa onde o anterior terminou; pode misturar com faixas).
- Comentário `%%` ao fim da linha é aceito. Temas por variável podem não funcionar (bug citado na doc).

```mermaid
packet
title Registro posicional de nota
+8: "Tipo"
+16: "Série"
+32: "Número"
56-63: "Situação"
64: "Flag cancelada"
```

### 10.20 Kanban — `kanban`

- `kanban`; coluna: `idColuna[Título da coluna]`; tarefa (indentada sob a coluna): `idTarefa[Descrição]`. Metadados: `idTarefa[Texto]@{ ticket: MC-2037, assigned: 'knsv', priority: 'High' }`. `priority`: `'Very High'`, `'High'`, `'Low'`, `'Very Low'`.
- Config: `config: kanban: ticketBaseUrl: 'https://projeto.atlassian.net/browse/#TICKET#'`.
- Ids repetidos entre tarefas sobrescrevem; use ids únicos.

```mermaid
kanban
  todo[A fazer]
    t1[Mapear processo de compras]@{ assigned: 'fabio', priority: 'High' }
  doing[Em andamento]
    t2[Modelar DW]@{ ticket: DW-12 }
  done[Concluído]
    t3[Levantar fontes]
```

### 10.21 Arquitetura — `architecture-beta`

Uso: infraestrutura/nuvem (serviços, grupos e conexões por lado). Versão v11.1+; `align` v11.16+.

- Grupo: `group id(icone)[Título]` (aninhar com `in outroGrupo`). Serviço: `service id(icone)[Título] in grupo`. Junção: `junction id`. Declarar antes de referenciar.
- Ícones embutidos: `cloud`, `database`, `disk`, `internet`, `server`; Iconify com pacote registrado: `logos:aws-s3`.
- Aresta: `a:R -- L:b` (lado `T|B|L|R` do serviço); seta `a:R --> L:b`, `<-->`; sair/entrar em grupo: `a{group}:R -- L:b{group}`. Grupos não podem ser usados direto em arestas.
- Alinhamento (v11.16+): `align row s1 s2 s3`, `align column a b` (a ordem declarada não pode contradizer o sentido das arestas, senão falha).
- Config: `randomize` (v11.14+), `nodeSeparation`, `idealEdgeLengthMultiplier`, `edgeElasticity`, `numIter`, `seed` (v11.15+). Layout fcose: o resultado pode variar entre execuções; fixar `seed`.

```mermaid
architecture-beta
    group nuvem(cloud)[Ambiente cliente]
    service erp(server)[ERP] in nuvem
    service dw(database)[Data Warehouse] in nuvem
    service bi(internet)[Power BI]
    erp:R --> L:dw
    dw:R --> L:bi
```

### 10.22 Radar — `radar-beta`

Uso: comparar poucas séries em várias dimensões (v11.6+).

- `radar-beta`, `title Texto`, eixos `axis id["Rótulo"], id2["Rótulo 2"]` (várias por linha), séries `curve id["Rótulo"]{v1, v2, ...}` (valores na ordem dos eixos) ou `{eixo1: v, eixo2: v}`.
- Opções: `showLegend true|false`, `max N`, `min N` (padrão 0), `graticule circle|polygon`, `ticks N` (padrão 5).
- Config: `radar: width, height, axisScaleFactor, curveTension`; tema: `cScale0..`, `radar: curveOpacity`.

```mermaid
radar-beta
  title Maturidade de dados
  axis g["Governança"], q["Qualidade"], i["Integração"]
  axis m["Modelagem"], s["Segurança"]
  curve atual["Atual"]{2, 3, 2, 4, 3}
  curve meta["Meta"]{4, 4, 4, 5, 4}
  max 5
  graticule polygon
```

### 10.23 Event Modeling — `eventmodeling`

Aviso: v11.15+. Linha do tempo de UI, comandos, eventos e read models.

- Frame de tempo: `tf <nº> <tipo> <Nome>` (ou `timeframe`). Frame de reinício: `rf` / `resetframe`. Tipos: `ui`, `pcr`/`processor`, `cmd`/`command`, `rmo`/`readmodel`, `evt`/`event`. Nome com namespace `Ns.Nome` cria raias por (namespace, tipo).
- Dados: inline `{ campo: tipo }` na mesma linha, ou bloco `data Nome { ... }` referenciado por `[[Nome]]`.
- Relações são inferidas pela ordem; `rf` quebra a inferência; `->>` liga um a vários: `tf 01 rmo CartUI ->> 02 ->> 03`.

```mermaid
eventmodeling

tf 01 ui TelaPedido
tf 02 cmd CriarPedido { cliente: string }
tf 03 evt PedidoCriado { numero: int }
tf 04 rmo PedidosAbertos
```

### 10.24 Treemap — `treemap-beta`

Aviso: sintaxe pode evoluir. Hierarquia com valores (orçamento, custo por centro, área por talhão).

- `treemap-beta`. Seção: nome entre aspas em linha própria. Folha: `"Nome": valor`. Aninhamento por indentação. Estilo: `"Nome":::classe` e `classDef classe fill:#f96,stroke:#333;`.
- Config: `config: treemap: valueFormat: '$0,0'` (formatos d3, ex.: `'$.1%'`, `','`), `diagramPadding`, `padding`, `showValues`, `nodeWidth`, `nodeHeight`, `labelFontSize`.

```mermaid
treemap-beta
"Custo agrícola"
    "Insumos"
        "Sementes": 400
        "Defensivos": 650
    "Operações"
        "Combustível": 300
        "Mão de obra": 250
```

### 10.25 Venn — `venn-beta`

Aviso: beta (v11.12.3+).

- `venn-beta`, `title "Texto"`, conjunto `set A["Rótulo"]`, interseção `union A,B["Rótulo"]` (aceita 3 ou mais conjuntos; os `set` devem ser declarados antes da `union`). Tamanho: `set A:20`, `union A,B:3`.
- Texto interno: `text A1["React"]` indentado sob o `set`/`union` mais recente.
- Estilo: `style A fill:#ff6b6b`, `style A,B color:#333` (`fill`, `color`, `stroke`, `stroke-width`, `fill-opacity`).

```mermaid
venn-beta
  title "Estratégia"
  set Desejavel["Desejável"]
  set Viavel["Viável"]
  set Factivel["Factível"]
  union Desejavel,Viavel,Factivel["Inovação"]
```

### 10.26 Ishikawa (espinha de peixe) — `ishikawa-beta`

Aviso: beta (v11.12.3+). Análise de causa raiz (útil para qualidade de dados e processos).

- `ishikawa-beta`; primeira linha = efeito (cabeça do peixe); linhas indentadas um nível = categorias de causa; níveis mais fundos = causas e subcausas. A indentação define a hierarquia (manter consistente). Sem opções de config documentadas.

```mermaid
ishikawa-beta
    Relatório com valor divergente
    Dados
        Cadastro duplicado
        Unidade de medida inconsistente
    Processo
        Lançamento manual
        Sem conciliação
    Sistema
        Regra de negócio no dashboard
        ETL sem validação
```

### 10.27 Wardley — `wardley-beta`

Aviso: beta (v11.14+). Coordenadas `[visibilidade, evolução]` (0.0 a 1.0; visibilidade é o eixo Y). Ordem inversa do (x, y) usual; tendências usam (x, y).

- `wardley-beta`, `title`, `size [1100, 600]`, `anchor Nome [vis, evo]`, `component Nome [vis, evo]` (opções `label [dx, dy]`; decoradores `(build)`, `(buy)`, `(outsource)`, `(market)`, `(inertia)`). Nomes com espaço ou que não começam com letra: entre aspas.
- Ligações: `A -> B`, `A --> B`, `A -> B; rótulo`, `A -.-> B`, `A +> B` (fluxo), `A +< B`, `A +<> B`, `A +'texto'> B`. Evolução: `evolve Nome 0.8`. Tendência: `Componente -.- (x, y)`. Pipeline: `pipeline Pai { component "Nome" [evo] }`.
- Estágios: `evolution Genesis@0.25 -> Custom@0.5 -> Product@0.75 -> Commodity@1.0` (rótulo duplo `Genesis / Concept`). Notas: `note "texto" [vis, evo]` (texto entre aspas). Anotações: `annotations [x, y]`, `annotation 1,[x, y] "texto"`. Forças: `accelerator "Nome" [vis, evo]`, `deaccelerator`.
- Limitação: `look: handDrawn` não é suportado.

```mermaid
wardley-beta
title Cadeia de valor do relatório
anchor Gestor [0.95, 0.65]
component Relatório [0.80, 0.60]
component Modelo semântico [0.60, 0.50]
component Data Warehouse [0.40, 0.45]
component Servidor [0.15, 0.85]
Gestor -> Relatório
Relatório -> Modelo semântico
Modelo semântico -> Data Warehouse
Data Warehouse -> Servidor
evolve Data Warehouse 0.7
```

### 10.28 Cynefin — `cynefin-beta`

Aviso: beta (v11.16+). Enquadramento de problemas por domínio.

- `cynefin-beta`, `title` opcional. Domínios (palavras fixas): `clear`, `complicated`, `complex`, `chaotic`, `confusion`. Itens como rótulos entre aspas, indentados sob o domínio. Transições no topo: `complex --> complicated : "Padrão identificado"`; autoloop é ignorado. `confusion` mostra no máximo 3 itens (resto vira `+N more`). `accTitle`/`accDescr` suportados.
- Config: `cynefin: width, height, padding, showDomainDescriptions, boundaryAmplitude (0 = retas), seed`; tema: `themeVariables: cynefin: complexBg, boundaryColor, arrowColor, domainFontSize`. `handDrawn` não suportado.

```mermaid
cynefin-beta
    title Classificação de demandas
    clear
        "Reset de senha"
    complicated
        "Integração ERP x BI"
    complex
        "Adoção de IA no processo"
    chaotic
        "Queda do servidor de banco"
    complex --> complicated : "Padrão identificado"
```

### 10.29 Árvore de arquivos — `treeView-beta`

Aviso: beta (v11.14+).

- Estrutura por indentação (espaços; tabs são expandidos). Rótulo terminado em `/` é diretório (negrito); demais são arquivos. Nomes com espaço entre aspas. Também aceita árvore copiada com caracteres `├── └── │`.
- Anotações por linha: `:::classe` (destaque), `## descrição`, `icon(pacote:nome)` (pacote precisa estar registrado; `icon(none)` oculta). Comentário `%%`.
- Config: `treeView: rowIndent, paddingX, paddingY, lineThickness, showIcons, defaultIconPack, filenameIcons, extensionIcons`; tema: `themeVariables: treeView: labelFontSize, labelColor, lineColor, highlightBg`.

```mermaid
treeView-beta
    dw/
        stage/
            stg_pedidos.sql ## carga bruta
        dim/
            dim_cliente.sql
        fato/
            fato_vendas.sql :::highlight
    README.md
```

### 10.30 Outros exemplos (`examples`)

A página reúne exemplos de pizza, sequência (loops, alt/opt, mensagem para si mesmo, par com ativações), flowchart grande com `subgraph` e `classDef`, e gitGraph. Nenhuma sintaxe adicional além das seções acima. Detalhe útil do flowchart de exemplo: `<br/>` e `<br>` quebram linha em rótulos de nó e de aresta, e caracteres não latinos (cirílico, árabe) funcionam em rótulos.