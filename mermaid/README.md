# mermaid

Plugin com uma skill de referência de sintaxe para **todos os diagramas Mermaid**,
com foco em fluxogramas de processos e swimlane. Fonte: documentação oficial do
Mermaid; itens marcados `[testado]` foram verificados com `mmdc` 11.16.0.

## Componentes

| Skill | Uso |
|---|---|
| `mermaid-fluxogramas-processos` | Criar, corrigir e validar diagramas Mermaid: flowchart, swimlane (`swimlane-beta`, v11.16+), sequence, class, state, ER, gantt, C4, mindmap, sankey, xychart, architecture, kanban e demais (31 tipos). Inclui convenções de notação para processos, armadilhas de parse, compatibilidade de versão, templates e checklist de validação/renderização. |

## Setup

Nenhuma configuração, credencial ou integração externa. Para validar/renderizar
diagramas localmente, a skill usa o `mmdc` (`@mermaid-js/mermaid-cli`), opcional.

## Uso

A skill é acionada automaticamente quando a conversa envolve criar, corrigir ou
validar um diagrama Mermaid ou um erro de parse.
