# Situação do projeto

Esta página resume o que já está implementado no Workinhoo e o que ainda está planejado, conforme a conferência do código feita na elaboração da especificação (branch `main` da API e PRs abertos do front-end, em 13/12/2026). A situação de cada requisito está no [Documento de requisitos](https://github.com/quokequack/Workinhoo/wiki/Documento-de-requisitos).

## Visão geral

| Situação | Requisitos funcionais |
|---|---|
| ✅ Implementado | 9 |
| 🟡 Parcial | 13 |
| ⏳ Planejado | 10 |

## Por área

| Área | Situação | O que existe hoje |
|---|---|---|
| Conta e acesso | ✅ Implementado | Cadastro em duas etapas, login por sessão (Laravel Sanctum), logout e recuperação de senha por código. A confirmação de e-mail existe na API, mas ainda não está integrada ao front-end. |
| Localização | ✅ Implementado | Cidades e bairros de Alagoas importados do IBGE, com centroides, e listas encadeadas no cadastro. |
| Perfil e portfólio | 🟡 Parcial | A API do portfólio está pronta, com autenticação e política de acesso; o perfil público e a aba de portfólio ainda usam dados fictícios. Edição do perfil, categorias por especialidade e preços de referência estão planejados. |
| Busca e descoberta | ⏳ Planejado | O catálogo de especialidades existe na API; a busca por região, a busca "perto de mim" e o Top 10 ainda não têm endpoint. |
| Orçamento e contratação | 🟡 Parcial | A API registra solicitações, respostas, aceite (com criação do acordo em transação) e recusa, e envia os e-mails em fila. As telas ainda estão sendo integradas à API. |
| Finalização e recibo | 🟡 Parcial | As tabelas `acordos` (campo `finalizado`) e `recibos` existem, ainda sem rotas. |
| Avaliações | ⏳ Planejado | As telas de avaliação existem no front-end, ainda sem suporte na API. |
| PWA | ⏳ Planejado | O front-end ainda não tem manifesto nem service worker. |

## Processo de orçamento (casos de uso principais)

| Caso de uso | API (`workinhoo-api`) | Telas (`workinhoo-front`) | Pendências em relação ao caso de uso |
|---|---|---|---|
| UC25 | `POST /api/orcamentos/nova-solicitacao` implementada | `ModalSolicitarOrcamento` pronto, mas ainda sem chamada à API ([#65](https://github.com/quokequack/Workinhoo/issues/65)) | O solicitante está fixo no `SolicitacaoOrcamentoDTO` e a rota não exige sessão; a API ainda não recebe o local, a faixa de horário e as fotos informados na tela; a tela trata a descrição como opcional, mas a API a exige; a verificação da especialidade do prestador (RN12) não é feita |
| UC26 | `POST /api/orcamentos/nova-resposta` implementada | `SecaoSolicitacoesRecebidas` e `ModalResponderSolicitacao` no PR [#10](https://github.com/quokequack/workinhoo-front/pull/10), ainda sem chamada à API ([#64](https://github.com/quokequack/Workinhoo/issues/64) e [#67](https://github.com/quokequack/Workinhoo/issues/67)) | Não há rota para listar as solicitações recebidas; a RN13 não é verificada |
| UC27 | `POST /api/orcamentos/aceitar/{idSolicitacao}` e `GET /api/orcamentos/redirect/{idSolicitacao}` implementadas | Tela de detalhes da solicitação planejada ([#71](https://github.com/quokequack/Workinhoo/issues/71)) | A RN14 e a RN15 não são verificadas; a mensagem enviada ao WhatsApp é apenas uma saudação, sem o resumo do orçamento |
| UC29 | `PUT /api/orcamentos/recusar/{idSolicitacao}` implementada | Tela de detalhes da solicitação planejada ([#71](https://github.com/quokequack/Workinhoo/issues/71)) | A RN14 e a RN15 não são verificadas |

## Próximos passos

- Integrar as telas de orçamento à API e exigir sessão nas rotas de orçamento, com o solicitante vindo do usuário autenticado.
- Verificar as regras de negócio de autorização dos orçamentos (RN12 a RN16).
- Enviar ao WhatsApp o resumo do orçamento aceito, e não apenas uma saudação.
- Implementar a busca por região e a busca "perto de mim", seguindo o [Modelo de localização](https://github.com/quokequack/Workinhoo/wiki/Modelo-de-localização).
- Criar as rotas de finalização do serviço, de geração do recibo e de avaliações.
- Transformar o front-end em PWA, com manifesto e service worker.
