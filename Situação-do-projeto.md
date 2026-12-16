# Situação do projeto

Esta página resume o que está implementado no Workinhoo e o que ainda falta, conforme a conferência do código feita em 16/12/2026, depois da integração completa das telas à API (branch `main` da API e do front-end). A situação de cada requisito está no [Documento de requisitos](https://github.com/quokequack/Workinhoo/wiki/Documento-de-requisitos).

## Visão geral

| Situação | Requisitos funcionais |
|---|---|
| ✅ Implementado | 32 |
| 🟡 Parcial | 3 (RF15, RF17 e RF26) |
| ⏳ Planejado | 0 |

Das regras de negócio, as 21 (RN01 a RN21) estão implementadas. Dos requisitos não funcionais, 8 estão implementados, 2 estão parciais e 8 dependem de verificação (testes de desempenho, acessibilidade e usabilidade). O único requisito organizacional ainda planejado é o RP01: o front-end ainda não é um PWA instalável.

## Por área

| Área | Situação | O que existe hoje |
|---|---|---|
| Conta e acesso | ✅ Implementado | Cadastro em duas etapas, login por sessão (Laravel Sanctum), logout, recuperação de senha por código, confirmação de e-mail na tela de configurações e gerenciamento da conta (dados, foto, senha e exclusão). Um contratador pode passar a prestar serviços pelo botão "Tornar-se prestador". |
| Localização | ✅ Implementado | Cidades e bairros de Alagoas importados do IBGE, com centroides, listas encadeadas no cadastro e consulta de CEP pelo ViaCEP. |
| Perfil e portfólio | ✅ Implementado | Perfil público com dados da API (sobre, especialidades, área atendida, portfólio e avaliações), edição do perfil profissional, categorias por especialidade com preço próprio e preços de referência. Após o login, o prestador vai para a sua tela inicial, e não direto ao perfil (RF15 parcial). |
| Busca e descoberta | 🟡 Parcial | Busca por serviço, cidade e bairro, busca "perto de mim" pelo GPS, navegação por categorias, Top 10 e destaques. A API aceita CEP na busca, mas a tela de busca ainda não tem esse campo (RF17). |
| Orçamento e contratação | 🟡 Parcial | Solicitação com local, faixa de horário e até quatro fotos, resposta, aceite com criação do acordo em transação, recusa, cancelamento e acompanhamento por status, com e-mails em fila e notificações no sistema. O link do WhatsApp leva a descrição do serviço, mas ainda não o valor nem as condições do orçamento (RF26). |
| Finalização e recibo | ✅ Implementado | O prestador marca o serviço como finalizado, e o recibo é gerado automaticamente com as partes, o serviço, o valor e a data de conclusão. |
| Avaliações e notificações | ✅ Implementado | Avaliação mútua com nota, texto e etiquetas, nota média no perfil, lembretes para avaliar e central de notificações com marcação de leitura. |
| PWA | ⏳ Planejado | O front-end ainda não tem manifesto nem service worker. |

## Processo de orçamento (casos de uso principais)

| Caso de uso | API (`workinhoo-api`) | Telas (`workinhoo-front`) | Situação |
|---|---|---|---|
| UC25 | `POST /api/orcamentos/nova-solicitacao` (`IntegracaoOrcamentoController@criar`), com sessão obrigatória, verificação da especialidade (RN12) e anexos | `ModalSolicitarOrcamento`, no perfil do prestador | ✅ Implementado |
| UC26 | `POST /api/orcamentos/nova-resposta` (`responder`), autorizado pela `PrestadorOrcamentoPolicy` (RN13) | `SecaoSolicitacoesRecebidas`, `ModalResponderSolicitacao` e `SolicitacaoView` | ✅ Implementado |
| UC27 | `POST /api/orcamentos/aceitar/{id}` (`aceitar`), com o acordo criado na mesma transação, e `GET /api/orcamentos/redirect/{id}` (`whatsapp`) | Botão "Aceitar" da `SolicitacaoView`, com confirmação | ✅ Implementado (resumo do WhatsApp parcial) |
| UC29 | `PUT /api/orcamentos/recusar/{id}` (`recusar`), autorizado pela política (RN14 e RN15) | Botão "Recusar" da `SolicitacaoView`, com confirmação | ✅ Implementado |

Os diagramas VCP, de sequência e de comunicação desses casos de uso foram refeitos com essas classes na página [Diagramas UML](https://github.com/quokequack/Workinhoo/wiki/Diagramas-UML).

## Próximos passos

- Incluir o valor e as condições do orçamento na mensagem enviada ao WhatsApp (RF26).
- Adicionar o campo de CEP à tela de busca, já aceito pela API (RF17).
- Levar o prestador direto ao próprio perfil depois do login, ou ajustar o requisito à tela inicial atual (RF15).
- Remover da API a primeira versão do módulo de orçamento, que não tem mais rotas (`SolicitacaoOrcamentoController`, `OrcamentoService` e ações associadas).
- Transformar o front-end em PWA, com manifesto e service worker (RP01).
- Executar os testes de desempenho, acessibilidade e usabilidade previstos nos requisitos não funcionais.
