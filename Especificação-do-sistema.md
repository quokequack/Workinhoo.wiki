# Especificação do Sistema (AV2)

Especificação do Workinhoo entregue na AV2 da disciplina **Análise e Projeto de Sistemas de Informação (APSI)**, do Bacharelado em Sistemas de Informação do IFAL, ministrada pelo professor Augusto Cesar Melo de Oliveira.

A especificação completa está versionada na pasta [`docs/`](https://github.com/quokequack/Workinhoo/tree/main/docs) do repositório e publicada no site oficial de documentação: [isaquebraga.github.io/docs-workinhoo](https://isaquebraga.github.io/docs-workinhoo/docs/especificacao-do-projeto). Esta página da wiki apresenta a entrega e aponta para cada artefato. A especificação foi revisada em 16/12/2026 para corresponder ao sistema integrado: os diagramas usam as classes atuais do processo de orçamento, e a situação dos requisitos foi conferida no código.

## Equipe da especificação

| Integrante | GitHub |
|---|---|
| Andrezza Abreu | [dzzabreu](https://github.com/dzzabreu) |
| Isaque de Souza Braga | [isaquebraga](https://github.com/isaquebraga) |
| Maria Luísa Alaquoke | [quokequack](https://github.com/quokequack) |
| Renilson José da Silva Santos | [renilsou](https://github.com/renilsou) |

## Itens da AV2

| Item | Exigência | Artefato |
|---|---|---|
| 1 | Pelo menos três casos de uso principais detalhados, um por integrante | [Detalhamento dos Casos de Uso](https://github.com/quokequack/Workinhoo/wiki/Detalhamento-dos-Casos-de-Uso): UC25, UC26, UC27 e UC29 |
| 2 | Diagrama de atividade de um processo importante do sistema | [Diagrama de Atividades](https://github.com/quokequack/Workinhoo/wiki/Diagrama-de-Atividades) do processo de contratação de serviço |
| 2 | Diagramas de classes VCP dos casos de uso principais | [Diagramas UML](https://github.com/quokequack/Workinhoo/wiki/Diagramas-UML#diagramas-de-classes-vcp) |
| 2 | Diagramas de interação (sequência e comunicação) | [Diagramas UML](https://github.com/quokequack/Workinhoo/wiki/Diagramas-UML#diagramas-de-sequência) |
| 3 | Diagrama de pacotes | [Arquitetura](https://github.com/quokequack/Workinhoo/wiki/Arquitetura#diagrama-de-pacotes) |
| 3 | Classes e interfaces | [Arquitetura](https://github.com/quokequack/Workinhoo/wiki/Arquitetura#classes-e-interfaces) |
| 3 | Padrão MVC e framework usado | [Arquitetura](https://github.com/quokequack/Workinhoo/wiki/Arquitetura#padrão-mvc-e-frameworks): Laravel 13 na API e Vue.js 3 no front-end |

O [Documento de requisitos](https://github.com/quokequack/Workinhoo/wiki/Documento-de-requisitos) é a base dos casos de uso e da modelagem: ele define os requisitos funcionais e não funcionais e as regras de negócio citadas nos casos de uso e nos diagramas.

## Como os artefatos se relacionam

```mermaid
flowchart LR
    REQ["Documento de requisitos<br/>RF, RNF e RN"] --> UC["Casos de uso<br/>UC25, UC26, UC27 e UC29"]
    REQ --> ATV["Diagrama de atividades<br/>contratação de serviço"]
    UC --> VCP["Diagramas VCP"]
    UC --> SEQ["Diagramas de sequência"]
    SEQ <-->|"equivalentes"| COM["Diagramas de comunicação"]
    VCP --> SEQ
    VCP --> ARQ["Arquitetura<br/>pacotes, classes e MVC"]
```

Os casos de uso detalham o processo de orçamento, que é o centro do diagrama de atividades. As VCPs identificam as classes que realizam cada caso de uso, e os diagramas de sequência e de comunicação mostram a colaboração entre essas classes. A arquitetura situa as mesmas classes nos pacotes do sistema e no padrão MVC do framework.

## Issues e artefatos de apoio

| Referência | Conteúdo |
|---|---|
| [Issue #76](https://github.com/quokequack/Workinhoo/issues/76) | Documento de requisitos |
| [Issue #77](https://github.com/quokequack/Workinhoo/issues/77) | Detalhamento dos casos de uso |
| [Issue #78](https://github.com/quokequack/Workinhoo/issues/78) | Diagrama de atividades |
| [Discussion #20](https://github.com/quokequack/Workinhoo/discussions/20) | Diagrama e catálogo de casos de uso |
| [Discussion #21](https://github.com/quokequack/Workinhoo/discussions/21) | User Stories e Jobs to be Done |

## Como manter a especificação

- A fonte oficial é a pasta `docs/` do repositório; o site de documentação e as páginas desta wiki são mantidos com o mesmo conteúdo.
- Os diagramas VCP, de sequência, de comunicação e de classes são escritos em [Mermaid](https://mermaid.js.org) dentro dos arquivos Markdown. Para editar com pré-visualização, use o [Mermaid Live Editor](https://mermaid.live) ou uma extensão de Mermaid no VS Code.
- O diagrama de atividades tem a fonte editável no arquivo `.drawio`, que abre no [diagrams.net](https://app.diagrams.net).
- Ao mudar o código do processo de orçamento, atualize os diagramas afetados e a [Situação do projeto](https://github.com/quokequack/Workinhoo/wiki/Situação-do-projeto).
- Mantenha o vocabulário da especificação: **Contratador** e **Prestador** são os perfis de usuário, e os identificadores RF, RNF, RP, RN e UC seguem o documento de requisitos.
