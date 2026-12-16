# Diagramas UML

Esta página reúne os diagramas UML da especificação do Workinhoo, entregue na AV2 da disciplina Análise e Projeto de Sistemas de Informação (APSI). Os diagramas modelam o processo de orçamento, que concentra os casos de uso principais do sistema: UC25 (Solicitar orçamento), UC26 (Responder orçamento), UC27 (Aceitar orçamento) e UC29 (Recusar orçamento), detalhados na pasta de [casos de uso](https://github.com/quokequack/Workinhoo/wiki/Detalhamento-dos-Casos-de-Uso).

| Diagrama | Categoria UML | O que representa |
|---|---|---|
| [Diagrama de atividades](https://github.com/quokequack/Workinhoo/wiki/Diagrama-de-Atividades) | Comportamental | O processo de contratação de serviço, da busca do prestador à avaliação mútua |
| [Diagramas de classes VCP](#diagramas-de-classes-vcp) | Estrutural | As classes de fronteira, de controle e de entidade que participam de cada caso de uso principal |
| [Diagramas de sequência](#diagramas-de-sequência) | Interação | A troca de mensagens entre os objetos de cada caso de uso, ordenada no tempo |
| [Diagramas de comunicação](#diagramas-de-comunicação) | Interação | As mesmas trocas de mensagens, organizadas pelos vínculos entre os objetos |

Os diagramas VCP, de sequência e de comunicação compõem a realização dos casos de uso principais: a VCP mostra quais classes participam de cada caso de uso, e os diagramas de interação mostram como os objetos dessas classes colaboram para executar o fluxo descrito. Os diagramas de sequência e de comunicação de um mesmo caso de uso são equivalentes, pois apresentam as mesmas mensagens sob duas perspectivas (BEZERRA, 2015).

## Como os diagramas foram construídos

Cada realização partiu da descrição do caso de uso (fluxo principal, fluxos alternativos, fluxos de exceção e regras de negócio) e foi conferida com o código da API (`workinhoo-api`) e do front-end (`workinhoo-front`), na branch `main` de 16/12/2026. Assim, os nomes de classes e operações correspondem aos do código.

Os diagramas VCP, de sequência e de comunicação foram escritos em Mermaid, linguagem textual que o GitHub e o site de documentação convertem em imagem. Com isso, a fonte dos diagramas fica versionada junto com o restante da documentação e pode ser revisada em pull requests. O diagrama de atividades foi produzido como imagem (SVG, PNG e arquivo editável do diagrams.net), pois exige partições (raias), que o Mermaid não oferece.

## Categorias de classes (BCE)

As classes participantes foram categorizadas segundo o modelo fronteira, controle e entidade (BCE, do inglês *boundary*, *control* e *entity*), adotado por Bezerra (2015) na modelagem de classes de análise e apresentado em aula (OLIVEIRA, 2026).

| Estereótipo | Categoria | Responsabilidade | Exemplos no Workinhoo |
|---|---|---|---|
| «boundary» | Fronteira | Comunicar o sistema com os atores: telas usadas pelas pessoas e interfaces com sistemas externos | `ModalSolicitarOrcamento` e `SolicitacaoView` (telas do Contratador), `NovaSolicitacaoOrcamentoMailable` (e-mail enviado pelo serviço de e-mail) |
| «control» | Controle | Coordenar a realização de um caso de uso: receber as requisições, validar os dados, aplicar as regras e acionar as entidades | `IntegracaoOrcamentoController`, `PrestadorOrcamentoPolicy`, `SolicitacaoObserver`, `NotificacoesService` |
| «entity» | Entidade | Manter as informações persistentes do domínio | `PrestadorOrcamento`, `Acordo`, `Notificacao`, `Usuario`, `Prestador` |

As interações respeitam as regras de comunicação entre essas categorias:

1. atores se comunicam apenas com objetos de fronteira;
2. objetos de fronteira se comunicam apenas com atores e com controladores;
3. objetos de entidade recebem mensagens apenas de controladores;
4. controladores se comunicam com fronteiras, com entidades e com outros controladores, mas não com atores.

A única exceção aparente é o evento de modelo do Eloquent: quando uma entidade `PrestadorOrcamento` é criada ou alterada, o framework aciona o observador `SolicitacaoObserver`. Nos diagramas, essa mensagem sai da entidade, mas é o framework que a dispara, e o observador é uma classe de controle.

### Correspondência com o código

No Workinhoo, um único controlador HTTP, `IntegracaoOrcamentoController`, recebe todas as requisições do processo de orçamento (rotas de `/api/orcamentos`). Ele valida a entrada com `$request->validate`, verifica a autorização na `PrestadorOrcamentoPolicy` por meio do `Gate` do Laravel e grava as entidades dentro de transações, com bloqueio da linha da solicitação. O envio de e-mails fica nos ouvintes de eventos (`Listeners`), e as notificações exibidas no sistema são criadas pelo `NotificacoesService`, acionado pelos observadores do Eloquent (`SolicitacaoObserver`, `AcordoObserver` e `AvaliacaoObserver`). Todas essas classes foram categorizadas como «control».

As telas do front-end (componentes Vue) e as mensagens de e-mail (`Mailables`) são as fronteiras com os atores, e os modelos Eloquent são as entidades. As classes de apoio que não pertencem a nenhuma das três categorias, como os eventos (`NovaSolicitacaoOrcamentoEvent` e `RespostaSolicitacaoOrcamentoEvent`) e o recurso de resposta `SolicitacaoCompletaResource`, aparecem como argumentos ou retornos das mensagens, e não como classes participantes.

A primeira versão do módulo, formada pelo `SolicitacaoOrcamentoController`, pelo `OrcamentoService` e pelas ações `CriaSolicitacao`, `RespondeSolicitacao`, `AceitaOrcamento`, `RecusaOrcamento` e `CriaAcordo`, continua no código, mas não está associada a nenhuma rota. Por isso, essas classes não aparecem nos diagramas.

## Convenções de notação

| Elemento | Convenção adotada |
|---|---|
| Objetos | Representados como instâncias anônimas, no formato `:Classe` |
| Mensagem síncrona | Seta contínua com ponta cheia; o emissor aguarda o término da operação |
| Mensagem assíncrona | Seta contínua com ponta aberta; usada para as saídas exibidas ao ator e para o envio de e-mails pela fila |
| Retorno | Seta tracejada; informa o valor devolvido ou a resposta HTTP |
| Nome das mensagens | Entre objetos do sistema, é o nome da operação no código. Entre ator e fronteira, descreve a ação na tela, como `informarDados` e `enviar` |
| Fragmentos combinados | `alt` para alternativas com condição de guarda, `break` para a desistência do ator (fluxo alternativo), `opt` para trechos opcionais e `critical` para a transação do banco de dados |
| Uso de interação (`ref`) | Nota que atravessa as linhas de vida com a palavra `ref`, usada para trechos detalhados em outra interação |

## Situação da implementação

A tabela resume o que existe no código para cada caso de uso principal (branch `main` da API e do front-end, conferidas em 16/12/2026).

| Caso de uso | API (`workinhoo-api`) | Telas (`workinhoo-front`) | Situação |
|---|---|---|---|
| UC25 | `POST /api/orcamentos/nova-solicitacao` (`IntegracaoOrcamentoController@criar`), com verificação da RN12 e da RN21 | `ModalSolicitarOrcamento`, aberto no perfil do Prestador (`PrestadorView`) | Implementado |
| UC26 | `GET /api/orcamentos?papel=prestador` e `POST /api/orcamentos/nova-resposta` (`@responder`), com verificação da RN05 e da RN13 | `SecaoSolicitacoesRecebidas` e `ModalResponderSolicitacao`, também disponível na `SolicitacaoView` | Implementado |
| UC27 | `POST /api/orcamentos/aceitar/{idSolicitacao}` e `GET /api/orcamentos/redirect/{idSolicitacao}`, com verificação da RN14, RN15 e RN19 | `SolicitacaoView` (aceite com confirmação e botão do WhatsApp) | Implementado. A mensagem enviada ao WhatsApp traz a descrição do serviço, mas não o valor do orçamento (RF26) |
| UC29 | `PUT /api/orcamentos/recusar/{idSolicitacao}`, com verificação da RN14 e da RN15 | `SolicitacaoView` (recusa com confirmação) | Implementado |

Além dos quatro casos de uso principais, o processo de orçamento conta com o cancelamento da solicitação pelo Contratador (`PUT /api/orcamentos/cancelar/{id}`), a finalização do serviço pelo Prestador (`POST /api/orcamentos/finalizar/{id}`), que gera o recibo, e a avaliação mútua (`POST /api/avaliacoes`).

---

## Diagramas de Classes VCP

A Visão de Classes Participantes (VCP) de um caso de uso é o diagrama de classes que reúne as classes de fronteira, de controle e de entidade envolvidas na realização desse caso de uso, com as associações que permitem a troca de mensagens entre os seus objetos (BEZERRA, 2015). Esta página apresenta a VCP dos quatro casos de uso principais do Workinhoo.

As operações exibidas são as que aparecem nos [diagramas de sequência](#diagramas-de-sequência) e nos [diagramas de comunicação](#diagramas-de-comunicação), com os nomes usados no código. As associações entre entidades trazem a multiplicidade definida pelas chaves estrangeiras do banco de dados. As categorias BCE e as regras de comunicação entre elas estão descritas na seção [Categorias de classes (BCE)](#categorias-de-classes-bce).

Nos quatro casos de uso, as requisições chegam ao mesmo controlador, `IntegracaoOrcamentoController`, que valida os dados, consulta a política de acesso `PrestadorOrcamentoPolicy` e grava as entidades. As notificações exibidas no sistema são criadas pelo `SolicitacaoObserver`, que o Eloquent aciona sempre que uma solicitação é criada ou alterada, por meio do `NotificacoesService`.

### VCP da UC25: Solicitar orçamento

O Contratador preenche a solicitação no `ModalSolicitarOrcamento`, aberto a partir do perfil do Prestador. O controlador valida a requisição, confere se a especialidade é oferecida pelo Prestador (RN12) e se ele pode ser contratado (RN21), registra a solicitação e dispara o evento de nova solicitação. O evento é tratado pelo `NovaSolicitacaoOrcamentoListener`, que coloca na fila o e-mail destinado ao Prestador, e o observador da solicitação cria a notificação no sistema.

```mermaid
classDiagram
    direction TB
    class ModalSolicitarOrcamento {
        <<boundary>>
        especialidadeSelecionada: string
        servicoSelecionado: string
        bairroSelecionado: string
        descricao: string
        horarios: string[]
        arquivos: File[]
        +enviar() void
    }
    class IntegracaoOrcamentoController {
        <<control>>
        +criar(request) SolicitacaoCompletaResource
    }
    class NovaSolicitacaoOrcamentoListener {
        <<control>>
        +handle(evento) void
    }
    class SolicitacaoObserver {
        <<control>>
        +created(solicitacao) void
    }
    class NotificacoesService {
        <<control>>
        +novaSolicitacao(solicitacao) void
    }
    class NovaSolicitacaoOrcamentoMailable {
        <<boundary>>
        +email: string
        +nome: string
        +envelope() Envelope
        +content() Content
    }
    class PrestadorOrcamento {
        <<entity>>
        descricao: string
        servico: string
        cidade: string
        bairro: string
        horarios: array
        anexos: array
        valor: decimal
        aceito: bool
    }
    class Prestador {
        <<entity>>
        descricao: string
        atende_cidade_toda: bool
        +especialidades() Especialidade[]
    }
    class Usuario {
        <<entity>>
        nome: string
        email: string
        contato: string
        excluido_em: datetime
    }
    class Especialidade {
        <<entity>>
        nome: string
    }
    class Notificacao {
        <<entity>>
        tipo: string
        titulo: string
        texto: string
        lida_em: datetime
    }
    ModalSolicitarOrcamento -- IntegracaoOrcamentoController
    IntegracaoOrcamentoController -- Prestador
    IntegracaoOrcamentoController -- PrestadorOrcamento
    IntegracaoOrcamentoController -- NovaSolicitacaoOrcamentoListener
    NovaSolicitacaoOrcamentoListener -- NovaSolicitacaoOrcamentoMailable
    PrestadorOrcamento -- SolicitacaoObserver
    SolicitacaoObserver -- NotificacoesService
    NotificacoesService -- Notificacao
    PrestadorOrcamento "*" -- "1" Usuario : solicitante
    PrestadorOrcamento "*" -- "1" Prestador : destinatário
    PrestadorOrcamento "*" -- "1" Especialidade : serviço
    Prestador "0..1" -- "1" Usuario : perfil de
    Prestador "*" -- "*" Especialidade : oferece
    Notificacao "*" -- "1" Usuario : destinatário
    Notificacao "*" -- "0..1" PrestadorOrcamento : referente a
```

Leitura do diagrama:

- a solicitação (`PrestadorOrcamento`) pertence a um único solicitante (`Usuario`), é destinada a um único `Prestador` e se refere a uma única `Especialidade`, que o prestador deve oferecer (RN12);
- o controlador consulta o `Prestador` para conferir as especialidades oferecidas e se a conta do seu usuário não foi excluída;
- a associação entre `PrestadorOrcamento` e `SolicitacaoObserver` representa o evento de modelo do Eloquent: ao gravar a solicitação, o framework aciona o observador, que pede ao `NotificacoesService` a criação da `Notificacao` para o Prestador;
- `NovaSolicitacaoOrcamentoMailable` é uma fronteira porque representa a comunicação com um ator externo, o serviço de e-mail.

### VCP da UC26: Responder orçamento

O Prestador encontra a solicitação na seção de solicitações recebidas da sua tela inicial (`SecaoSolicitacoesRecebidas`) ou na tela de detalhes da solicitação, e informa o valor e as observações no `ModalResponderSolicitacao`. O controlador valida a resposta (RN05), confere na política de acesso se quem responde é o Prestador destinatário (RN13) e se a solicitação ainda está aberta, e grava o valor. O e-mail para o Contratador é montado em `RespostaSolicitacaoOrcamentoMailable`.

```mermaid
classDiagram
    direction TB
    class SecaoSolicitacoesRecebidas {
        <<boundary>>
        solicitacoes: Solicitacao[]
        +abrirResposta(solicitacao) void
    }
    class ModalResponderSolicitacao {
        <<boundary>>
        valor: number
        observacoes: string
        +enviar() void
    }
    class IntegracaoOrcamentoController {
        <<control>>
        +index(request) SolicitacaoCompletaResource[]
        +responder(request) SolicitacaoCompletaResource
        -alterar(id, acao) PrestadorOrcamento
        -exigeAberta(solicitacao) void
    }
    class PrestadorOrcamentoPolicy {
        <<control>>
        +responder(usuario, solicitacao) bool
    }
    class RespostaSolicitacaoOrcamentoListener {
        <<control>>
        +handle(evento) void
    }
    class SolicitacaoObserver {
        <<control>>
        +updated(solicitacao) void
    }
    class NotificacoesService {
        <<control>>
        +solicitacaoAlterada(solicitacao) void
    }
    class RespostaSolicitacaoOrcamentoMailable {
        <<boundary>>
        +email: string
        +nome: string
        +prestador: string
        +envelope() Envelope
        +content() Content
    }
    class PrestadorOrcamento {
        <<entity>>
        descricao: string
        valor: decimal
        observacao_prestador: string
        respondido_em: datetime
        aceito: bool
        cancelado_em: datetime
        +solicitante() Usuario
        +usuarioPrestador() Usuario
    }
    class Usuario {
        <<entity>>
        nome: string
        email: string
    }
    class Prestador {
        <<entity>>
        descricao: string
    }
    class Notificacao {
        <<entity>>
        tipo: string
        titulo: string
        texto: string
    }
    SecaoSolicitacoesRecebidas -- IntegracaoOrcamentoController
    SecaoSolicitacoesRecebidas -- ModalResponderSolicitacao
    ModalResponderSolicitacao -- IntegracaoOrcamentoController
    IntegracaoOrcamentoController -- PrestadorOrcamentoPolicy
    IntegracaoOrcamentoController -- PrestadorOrcamento
    IntegracaoOrcamentoController -- RespostaSolicitacaoOrcamentoListener
    RespostaSolicitacaoOrcamentoListener -- RespostaSolicitacaoOrcamentoMailable
    PrestadorOrcamentoPolicy -- PrestadorOrcamento
    PrestadorOrcamento -- SolicitacaoObserver
    SolicitacaoObserver -- NotificacoesService
    NotificacoesService -- Notificacao
    PrestadorOrcamento "*" -- "1" Usuario : solicitante
    PrestadorOrcamento "*" -- "1" Prestador : destinatário
    Prestador "0..1" -- "1" Usuario : perfil de
    Notificacao "*" -- "1" Usuario : destinatário
```

Leitura do diagrama:

- a lista de solicitações recebidas vem da operação `index`, chamada com o filtro `papel=prestador`, e o modal de resposta é aberto a partir dela; o mesmo modal também é usado na tela de detalhes da solicitação;
- a `PrestadorOrcamentoPolicy` decide, pela operação `responder`, se o usuário autenticado é o Prestador destinatário (RN13); o controlador a aciona por meio do `Gate` do Laravel;
- as operações privadas `alterar` e `exigeAberta` executam a gravação em transação, com bloqueio da linha, e recusam solicitações canceladas ou já decididas.

### VCP da UC27: Aceitar orçamento

O Contratador aceita o orçamento na tela de detalhes da solicitação (`SolicitacaoView`), depois de confirmar a ação. O controlador confere na política de acesso se quem decide é o Contratador que fez a solicitação (RN14) e se o orçamento foi respondido e ainda não tem decisão (RN15). Na mesma transação, marca o orçamento como aceito e cria o acordo (RN06 e RN16). Com o contato liberado (RN19), o Contratador pode abrir a conversa com o Prestador no WhatsApp, o que corresponde à UC28, incluída por este caso de uso.

```mermaid
classDiagram
    direction TB
    class SolicitacaoView {
        <<boundary>>
        solicitacao: Solicitacao
        acaoPendente: Acao
        +carregar() void
        +executar() void
        +abrirWhatsapp() void
    }
    class IntegracaoOrcamentoController {
        <<control>>
        +show(solicitacao) SolicitacaoCompletaResource
        +aceitar(idSolicitacao) SolicitacaoCompletaResource
        +whatsapp(request, idSolicitacao) JsonResponse
        -alterar(id, acao) PrestadorOrcamento
        -exigeAberta(solicitacao) void
    }
    class PrestadorOrcamentoPolicy {
        <<control>>
        +decidir(usuario, solicitacao) bool
        +view(usuario, solicitacao) bool
    }
    class SolicitacaoObserver {
        <<control>>
        +updated(solicitacao) void
    }
    class NotificacoesService {
        <<control>>
        +solicitacaoAlterada(solicitacao) void
    }
    class PrestadorOrcamento {
        <<entity>>
        descricao: string
        valor: decimal
        observacao_prestador: string
        aceito: bool
        decidido_em: datetime
        cancelado_em: datetime
        +acordo() Acordo
        +usuarioPrestador() Usuario
    }
    class Acordo {
        <<entity>>
        finalizado: bool
        +orcamento() PrestadorOrcamento
    }
    class Usuario {
        <<entity>>
        nome: string
        contato: string
    }
    class Prestador {
        <<entity>>
        descricao: string
    }
    class Notificacao {
        <<entity>>
        tipo: string
        titulo: string
        texto: string
    }
    SolicitacaoView -- IntegracaoOrcamentoController
    IntegracaoOrcamentoController -- PrestadorOrcamentoPolicy
    IntegracaoOrcamentoController -- PrestadorOrcamento
    IntegracaoOrcamentoController -- Acordo
    PrestadorOrcamentoPolicy -- PrestadorOrcamento
    PrestadorOrcamento -- SolicitacaoObserver
    SolicitacaoObserver -- NotificacoesService
    NotificacoesService -- Notificacao
    PrestadorOrcamento "1" -- "0..1" Acordo : origina
    PrestadorOrcamento "*" -- "1" Usuario : solicitante
    PrestadorOrcamento "*" -- "1" Prestador : destinatário
    Prestador "0..1" -- "1" Usuario : perfil de
    Notificacao "*" -- "1" Usuario : destinatário
```

Leitura do diagrama:

- cada orçamento aceito origina no máximo um `Acordo`, criado como não finalizado (RN16); o controlador usa `firstOrCreate`, de modo que um segundo aceite não cria outro acordo;
- a operação `whatsapp` só devolve o endereço da conversa depois do aceite (RN19); o número vem do campo `contato` do `Usuario` vinculado ao `Prestador`, convertido para o formato internacional com o código 55;
- a operação `view` da política de acesso permite consultar a solicitação apenas às duas partes envolvidas.

### VCP da UC29: Recusar orçamento

A recusa usa a mesma tela de detalhes da solicitação e o mesmo caminho do aceite até a política de acesso. O controlador apenas registra a decisão no orçamento, sem criar acordo (RN17). Por isso, a entidade `Acordo` não participa deste caso de uso.

```mermaid
classDiagram
    direction TB
    class SolicitacaoView {
        <<boundary>>
        solicitacao: Solicitacao
        acaoPendente: Acao
        +carregar() void
        +executar() void
    }
    class IntegracaoOrcamentoController {
        <<control>>
        +show(solicitacao) SolicitacaoCompletaResource
        +recusar(idSolicitacao) SolicitacaoCompletaResource
        -alterar(id, acao) PrestadorOrcamento
        -exigeAberta(solicitacao) void
    }
    class PrestadorOrcamentoPolicy {
        <<control>>
        +decidir(usuario, solicitacao) bool
        +view(usuario, solicitacao) bool
    }
    class SolicitacaoObserver {
        <<control>>
        +updated(solicitacao) void
    }
    class NotificacoesService {
        <<control>>
        +solicitacaoAlterada(solicitacao) void
    }
    class PrestadorOrcamento {
        <<entity>>
        descricao: string
        valor: decimal
        observacao_prestador: string
        aceito: bool
        decidido_em: datetime
    }
    class Usuario {
        <<entity>>
        nome: string
    }
    class Prestador {
        <<entity>>
        descricao: string
    }
    class Notificacao {
        <<entity>>
        tipo: string
        titulo: string
        texto: string
    }
    SolicitacaoView -- IntegracaoOrcamentoController
    IntegracaoOrcamentoController -- PrestadorOrcamentoPolicy
    IntegracaoOrcamentoController -- PrestadorOrcamento
    PrestadorOrcamentoPolicy -- PrestadorOrcamento
    PrestadorOrcamento -- SolicitacaoObserver
    SolicitacaoObserver -- NotificacoesService
    NotificacoesService -- Notificacao
    PrestadorOrcamento "*" -- "1" Usuario : solicitante
    PrestadorOrcamento "*" -- "1" Prestador : destinatário
    Notificacao "*" -- "1" Usuario : destinatário
```

### Observações sobre o código

- O código centraliza as requisições do processo de orçamento em um único controlador, `IntegracaoOrcamentoController`. Por esse motivo, a mesma classe aparece nas quatro VCPs, cada uma exibindo apenas as operações usadas no caso de uso correspondente.
- A validação da entrada é feita no próprio controlador, com `$request->validate`, e não em classes `FormRequest`. As regras de autorização ficam na `PrestadorOrcamentoPolicy`, e as regras que dependem do estado da solicitação (RN15 e solicitação ainda aberta) ficam na operação privada `exigeAberta`.
- No front-end, as telas chamam a API por meio das funções de `services/solicitacoes.ts` (`solicitarOrcamento`, `responderSolicitacao`, `aceitarOrcamento`, `recusarOrcamento` e `obterLinkWhatsapp`). Como essas funções apenas repassam os dados, elas não aparecem como classes participantes.
- A API ainda mantém o `SolicitacaoOrcamentoController`, o `OrcamentoService` e as ações `CriaSolicitacao`, `RespondeSolicitacao`, `AceitaOrcamento`, `RecusaOrcamento` e `CriaAcordo`, da primeira versão do módulo. Essas classes não estão associadas a nenhuma rota e, por isso, não participam dos casos de uso.

---

## Diagramas de Sequência

O diagrama de sequência mostra a troca de mensagens entre os objetos que realizam um caso de uso, na ordem em que ocorrem: o tempo corre de cima para baixo, e cada objeto tem a sua linha de vida (BEZERRA, 2015). Os diagramas desta página realizam o fluxo principal, os fluxos alternativos e os fluxos de exceção dos casos de uso principais do Workinhoo, com as classes apresentadas nas [VCPs](#diagramas-de-classes-vcp).

Convenções adotadas (detalhadas na seção [Convenções de notação](#convenções-de-notação)):

- as barras de ativação indicam o período em que cada objeto executa uma operação;
- o fragmento `break` representa a desistência do ator (fluxo alternativo): quando a condição é verdadeira, o restante da interação não é executado;
- o fragmento `alt` separa o fluxo principal do fluxo de exceção, com as condições de guarda entre colchetes;
- o fragmento `critical` representa a transação do banco de dados (`DB::transaction`), na qual a solicitação é lida com bloqueio de linha (`lockForUpdate`);
- as notas com a palavra `ref` indicam trechos detalhados em outra interação, e as notas com rotas informam a requisição HTTP correspondente à mensagem;
- a mensagem assíncrona da entidade `PrestadorOrcamento` para o `SolicitacaoObserver` representa o evento de modelo do Eloquent, disparado pelo framework quando a solicitação é criada ou alterada;
- os e-mails são enviados de forma assíncrona: o ouvinte coloca a mensagem na fila, e o worker da fila faz o envio depois que a resposta HTTP já foi devolvida.

### Sequência da UC25: Solicitar orçamento

A interação começa quando o Contratador abre o formulário de solicitação no perfil do Prestador. Ao confirmar o envio, a tela chama a operação `criar` do controlador, que valida os dados, localiza o Prestador e confere se ele oferece a especialidade escolhida (RN12), se a sua conta está ativa e se não é o próprio Contratador (RN21). Com tudo válido, a solicitação é gravada; o observador cria a notificação para o Prestador, e o evento de nova solicitação leva o ouvinte a colocar o e-mail na fila.

```mermaid
sequenceDiagram
    actor C as Contratador
    participant UI as «boundary»<br/>:ModalSolicitarOrcamento
    participant CTRL as «control»<br/>:IntegracaoOrcamentoController
    participant PRE as «entity»<br/>:Prestador
    participant ORC as «entity»<br/>:PrestadorOrcamento
    participant OBS as «control»<br/>:SolicitacaoObserver
    participant NS as «control»<br/>:NotificacoesService
    participant NOT as «entity»<br/>:Notificacao
    participant LIS as «control»<br/>:NovaSolicitacaoOrcamentoListener
    participant MAIL as «boundary»<br/>:NovaSolicitacaoOrcamentoMailable
    actor EM as Serviço de e-mail

    C->>+UI: solicitarOrcamento(prestador)
    UI-)C: exibirFormulario(especialidades, bairros, horarios)
    C->>UI: informarDados(especialidade, servico, bairro, descricao, horarios, anexos)
    break Contratador desiste antes de confirmar
        C->>UI: fechar()
    end
    C->>UI: enviar()
    UI->>+CTRL: criar(prestador_id, especialidade, servico, cidade, bairro, descricao, horarios, anexos)
    Note over UI,CTRL: POST /api/orcamentos/nova-solicitacao
    CTRL->>CTRL: validate(regras)
    CTRL->>PRE: findOrFail(prestador_id)
    PRE-->>CTRL: prestador
    CTRL->>PRE: especialidades()
    PRE-->>CTRL: especialidade
    alt dados válidos, especialidade oferecida (RN12) e prestador disponível (RN21)
        critical transação DB::transaction
            CTRL->>ORC: «create» create(dados)
            ORC-)OBS: created(solicitacao)
            OBS->>+NS: novaSolicitacao(solicitacao)
            NS->>NOT: «create» create(usuario_id, "nova-solicitacao", titulo, texto)
            deactivate NS
        end
        CTRL->>+LIS: handle(evento)
        LIS->>MAIL: «create» (email, nome)
        LIS->>MAIL: queue()
        deactivate LIS
        CTRL-->>UI: 200 SolicitacaoCompletaResource
        UI-)C: exibirConfirmacao()
        MAIL-)EM: send()
        Note over MAIL,EM: envio feito depois pelo worker da fila
    else dados inválidos, especialidade não oferecida ou prestador indisponível
        CTRL-->>UI: 422 mensagens de validação
        UI-)C: indicarCorrecoes(erros)
    end
    deactivate CTRL
    deactivate UI
```

### Sequência da UC26: Responder orçamento

O Prestador vê as solicitações recebidas na sua tela inicial, carregadas pela operação `index` com o filtro `papel=prestador`, e abre o modal de resposta. Ao enviar, o controlador valida o valor (RN05) e, dentro da transação, confere na política de acesso se o usuário é o Prestador destinatário (RN13) e se a solicitação ainda está aberta. A resposta é gravada, o observador notifica o Contratador no sistema e o ouvinte coloca o e-mail de resposta na fila.

```mermaid
sequenceDiagram
    actor P as Prestador
    participant SEC as «boundary»<br/>:SecaoSolicitacoesRecebidas
    participant MOD as «boundary»<br/>:ModalResponderSolicitacao
    participant CTRL as «control»<br/>:IntegracaoOrcamentoController
    participant POL as «control»<br/>:PrestadorOrcamentoPolicy
    participant ORC as «entity»<br/>:PrestadorOrcamento
    participant OBS as «control»<br/>:SolicitacaoObserver
    participant NS as «control»<br/>:NotificacoesService
    participant LIS as «control»<br/>:RespostaSolicitacaoOrcamentoListener
    participant MAIL as «boundary»<br/>:RespostaSolicitacaoOrcamentoMailable
    actor EM as Serviço de e-mail

    P->>+SEC: acessarSolicitacoesRecebidas()
    SEC->>CTRL: index(papel = prestador)
    Note over SEC,CTRL: GET /api/orcamentos?papel=prestador
    CTRL->>ORC: query()->whereHas(prestador)->get()
    ORC-->>CTRL: solicitacoes
    CTRL-->>SEC: 200 lista de solicitações
    SEC-)P: exibirSolicitacoes(solicitacoes)
    P->>SEC: abrirResposta(solicitacao)
    SEC->>+MOD: abrir(solicitacao)
    P->>MOD: informarResposta(valor, observacoes)
    break Prestador desiste antes de confirmar
        P->>MOD: fechar()
    end
    P->>MOD: enviar()
    MOD->>+CTRL: responder(solicitacao_id, valor, observacao)
    Note over MOD,CTRL: POST /api/orcamentos/nova-resposta
    CTRL->>CTRL: validate(regras)
    alt valor válido (RN05)
        critical transação DB::transaction
            CTRL->>ORC: lockForUpdate()->findOrFail(solicitacao_id)
            ORC-->>CTRL: solicitacao
            CTRL->>+POL: responder(usuario, solicitacao)
            POL-->>-CTRL: autorizado
            CTRL->>CTRL: exigeAberta(solicitacao)
            alt Prestador destinatário (RN13) e solicitação aberta
                CTRL->>ORC: update(valor, observacao_prestador, respondido_em)
                ORC-)OBS: updated(solicitacao)
                OBS->>+NS: solicitacaoAlterada(solicitacao)
                Note over NS: cria a notificação "orcamento-recebido" para o Contratador
                deactivate NS
            else outro usuário ou solicitação cancelada ou decidida
                CTRL-->>MOD: 403 ou 422
                MOD-)P: informarErro(mensagem)
            end
        end
        opt resposta registrada
            CTRL->>ORC: solicitante() e usuarioPrestador()
            ORC-->>CTRL: contratador, prestador
            CTRL->>+LIS: handle(evento)
            LIS->>MAIL: «create» (email, nome, prestador)
            LIS->>MAIL: queue()
            deactivate LIS
            CTRL-->>MOD: 200 SolicitacaoCompletaResource
            MOD-)P: exibirConfirmacao()
            MAIL-)EM: send()
            Note over MAIL,EM: envio feito depois pelo worker da fila
        end
    else valor ausente, zero ou negativo (RN05)
        CTRL-->>MOD: 422 mensagens de validação
        MOD-)P: indicarCorrecoes(erros)
    end
    deactivate CTRL
    deactivate MOD
    deactivate SEC
```

### Sequência da UC27: Aceitar orçamento

A tela de detalhes carrega a solicitação pela operação `show`, que só a entrega às duas partes envolvidas. Depois que o Contratador confirma o aceite, a transação lê a solicitação com bloqueio, confere a política de acesso (RN14) e o estado do orçamento (RN15), marca o orçamento como aceito e cria o acordo (RN06 e RN16). Com o contato liberado (RN19), o Contratador pode abrir a conversa no WhatsApp, o que corresponde à UC28 (Enviar orçamento ao WhatsApp), incluída por este caso de uso.

```mermaid
sequenceDiagram
    actor C as Contratador
    participant UI as «boundary»<br/>:SolicitacaoView
    participant CTRL as «control»<br/>:IntegracaoOrcamentoController
    participant POL as «control»<br/>:PrestadorOrcamentoPolicy
    participant ORC as «entity»<br/>:PrestadorOrcamento
    participant OBS as «control»<br/>:SolicitacaoObserver
    participant NS as «control»<br/>:NotificacoesService
    participant ACO as «entity»<br/>:Acordo
    actor WA as WhatsApp

    C->>+UI: abrirSolicitacao(id)
    UI->>CTRL: show(solicitacao)
    Note over UI,CTRL: GET /api/orcamentos/{solicitacao}
    CTRL->>POL: view(usuario, solicitacao)
    CTRL-->>UI: 200 SolicitacaoCompletaResource
    UI-)C: exibirOrcamento(valor, observacao)
    C->>UI: aceitar()
    UI-)C: pedirConfirmacao()
    break Contratador desiste do aceite
        C->>UI: fechar()
    end
    C->>UI: confirmar()
    UI->>+CTRL: aceitar(idSolicitacao)
    Note over UI,CTRL: POST /api/orcamentos/aceitar/{idSolicitacao}
    critical transação DB::transaction (RN06 e RN16)
        CTRL->>ORC: lockForUpdate()->findOrFail(idSolicitacao)
        ORC-->>CTRL: solicitacao
        CTRL->>+POL: decidir(usuario, solicitacao)
        POL-->>-CTRL: autorizado
        CTRL->>CTRL: exigeAberta(solicitacao)
        alt Contratador da solicitação (RN14) e orçamento respondido e sem decisão (RN15)
            CTRL->>ORC: update(aceito = true, decidido_em)
            ORC-)OBS: updated(solicitacao)
            OBS->>+NS: solicitacaoAlterada(solicitacao)
            Note over NS: cria a notificação "orcamento-aceito" para o Prestador
            deactivate NS
            CTRL->>ACO: «create» firstOrCreate(orcamento_id, finalizado = false)
            CTRL-->>UI: 200 SolicitacaoCompletaResource
            UI-)C: exibirContatoLiberado()
        else outro usuário ou orçamento indisponível para aceite
            CTRL-->>UI: 403 ou 422
            UI-)C: informarIndisponibilidade(mensagem)
        end
    end
    deactivate CTRL
    opt orçamento aceito: UC28 Enviar orçamento ao WhatsApp (RN19)
        C->>UI: abrirWhatsapp()
        UI->>+CTRL: whatsapp(idSolicitacao, formato = json)
        Note over UI,CTRL: GET /api/orcamentos/redirect/{idSolicitacao}
        CTRL->>ORC: findOrFail(idSolicitacao)
        CTRL->>POL: view(usuario, solicitacao)
        CTRL->>ORC: usuarioPrestador()
        ORC-->>CTRL: prestador
        CTRL->>CTRL: montarUrl(telefone com 55, descrição do serviço)
        CTRL-->>-UI: 200 { url }
        UI-)WA: abrirConversa(url)
    end
    deactivate UI
```

### Sequência da UC29: Recusar orçamento

A recusa segue o mesmo caminho do aceite até a verificação do estado do orçamento, mas apenas registra a decisão, sem criar acordo (RN17). O observador notifica o Prestador.

```mermaid
sequenceDiagram
    actor C as Contratador
    participant UI as «boundary»<br/>:SolicitacaoView
    participant CTRL as «control»<br/>:IntegracaoOrcamentoController
    participant POL as «control»<br/>:PrestadorOrcamentoPolicy
    participant ORC as «entity»<br/>:PrestadorOrcamento
    participant OBS as «control»<br/>:SolicitacaoObserver
    participant NS as «control»<br/>:NotificacoesService

    Note over C,ORC: ref Consultar orçamento (mesma interação da UC27: GET /api/orcamentos/{solicitacao})
    C->>+UI: recusar()
    UI-)C: pedirConfirmacao()
    break Contratador desiste da recusa
        C->>UI: fechar()
    end
    C->>UI: confirmar()
    UI->>+CTRL: recusar(idSolicitacao)
    Note over UI,CTRL: PUT /api/orcamentos/recusar/{idSolicitacao}
    critical transação DB::transaction
        CTRL->>ORC: lockForUpdate()->findOrFail(idSolicitacao)
        ORC-->>CTRL: solicitacao
        CTRL->>+POL: decidir(usuario, solicitacao)
        POL-->>-CTRL: autorizado
        CTRL->>CTRL: exigeAberta(solicitacao)
        alt Contratador da solicitação (RN14) e orçamento respondido e sem decisão (RN15)
            CTRL->>ORC: update(aceito = false, decidido_em)
            Note over CTRL,ORC: nenhum acordo é criado (RN17)
            ORC-)OBS: updated(solicitacao)
            OBS->>+NS: solicitacaoAlterada(solicitacao)
            Note over NS: cria a notificação "orcamento-recusado" para o Prestador
            deactivate NS
            CTRL-->>UI: 200 SolicitacaoCompletaResource
            UI-)C: exibirConfirmacao()
        else outro usuário ou orçamento indisponível para recusa
            CTRL-->>UI: 403 ou 422
            UI-)C: informarIndisponibilidade(mensagem)
        end
    end
    deactivate CTRL
    deactivate UI
```

### Situação no código

Os quatro casos de uso estão implementados de ponta a ponta: as telas chamam as rotas da API, e as regras RN12 a RN17, RN19 e RN21 são verificadas no `IntegracaoOrcamentoController` e na `PrestadorOrcamentoPolicy`. O resumo do que está implementado em todo o sistema está na seção [Situação da implementação](#situação-da-implementação).

---

## Diagramas de Comunicação

O diagrama de comunicação apresenta as mesmas mensagens do diagrama de sequência, mas organizadas a partir dos vínculos entre os objetos, e não da linha do tempo. A ordem é dada pela numeração das mensagens, que segue o padrão decimal aninhado: a mensagem 4.1 é enviada durante a execução da mensagem 4, e a 4.1.2, durante a execução da 4.1 (BEZERRA, 2015). Os diagramas desta página são equivalentes aos [diagramas de sequência](#diagramas-de-sequência) dos mesmos casos de uso.

Convenções adotadas:

- cada mensagem segue o formato `número [condição]: retorno := operação(argumentos)`, em que a condição de guarda e a variável de retorno são opcionais;
- a condição de guarda entre colchetes indica que a mensagem só é enviada se a condição for verdadeira; na UC25, por exemplo, `3 [desiste]: fechar()` corresponde ao fluxo alternativo de desistência, e `4 [confirma]: enviar()`, ao fluxo principal;
- cada seta agrupa as mensagens enviadas naquele sentido entre dois objetos; a distinção entre mensagens síncronas e assíncronas aparece nos diagramas de sequência;
- as notas amarelas, ligadas aos objetos por linhas pontilhadas, indicam usos de interação (`ref`) e restrições que não são mensagens, como a transação do banco de dados.

### Comunicação da UC25: Solicitar orçamento

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}}}%%
flowchart TB
    C(["«actor»<br/>Contratador"])
    UI["«boundary»<br/>:ModalSolicitarOrcamento"]
    CTRL["«control»<br/>:IntegracaoOrcamentoController"]
    PRE["«entity»<br/>:Prestador"]
    ORC["«entity»<br/>:PrestadorOrcamento"]
    OBS["«control»<br/>:SolicitacaoObserver"]
    NS["«control»<br/>:NotificacoesService"]
    NOT["«entity»<br/>:Notificacao"]
    LIS["«control»<br/>:NovaSolicitacaoOrcamentoListener"]
    MAIL["«boundary»<br/>:NovaSolicitacaoOrcamentoMailable"]
    EM(["«actor»<br/>Serviço de e-mail"])
    N1["4.1.4 é executada em transação"]:::nota

    C -->|"1: solicitarOrcamento(prestador)<br/>2: informarDados(especialidade, servico, bairro, descricao, horarios, anexos)<br/>3 [desiste]: fechar()<br/>4 [confirma]: enviar()"| UI
    UI -->|"1.1: exibirFormulario(especialidades, bairros, horarios)<br/>4.2 [dados válidos]: exibirConfirmacao()<br/>4.3 [inválidos, especialidade não oferecida ou prestador indisponível]: indicarCorrecoes(erros)"| C
    UI -->|"4.1: resposta := criar(prestador_id, especialidade, servico, cidade, bairro, descricao, horarios, anexos)"| CTRL
    CTRL -->|"4.1.1: validate(regras)"| CTRL
    CTRL -->|"4.1.2: prestador := findOrFail(prestador_id)<br/>4.1.3: especialidade := especialidades()"| PRE
    CTRL -->|"4.1.4 [válido, RN12 e RN21]: «create» create(dados)"| ORC
    ORC -->|"4.1.4.1: created(solicitacao)"| OBS
    OBS -->|"4.1.4.1.1: novaSolicitacao(solicitacao)"| NS
    NS -->|"4.1.4.1.1.1: «create» create(usuario_id, nova-solicitacao, titulo, texto)"| NOT
    CTRL -->|"4.1.5 [válido]: handle(evento)"| LIS
    LIS -->|"4.1.5.1: «create» (email, nome)<br/>4.1.5.2: queue()"| MAIL
    MAIL -->|"4.1.5.2.1: send()"| EM
    N1 -.- CTRL

    classDef nota fill:#fff5ad,stroke:#aaaa33,color:#333333
```

As mensagens 1 a 4 são enviadas pelo Contratador à tela de solicitação. A mensagem 4.1 corresponde à requisição `POST /api/orcamentos/nova-solicitacao`, e as mensagens aninhadas nela (4.1.1 a 4.1.5) são executadas pelo controlador. A mensagem 4.1.4.1 é o evento de modelo do Eloquent que aciona o observador, e o envio do e-mail (4.1.5.2.1) é feito pelo worker da fila, depois da resposta ao Contratador.

### Comunicação da UC26: Responder orçamento

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}}}%%
flowchart TB
    P(["«actor»<br/>Prestador"])
    SEC["«boundary»<br/>:SecaoSolicitacoesRecebidas"]
    MOD["«boundary»<br/>:ModalResponderSolicitacao"]
    CTRL["«control»<br/>:IntegracaoOrcamentoController"]
    POL["«control»<br/>:PrestadorOrcamentoPolicy"]
    ORC["«entity»<br/>:PrestadorOrcamento"]
    OBS["«control»<br/>:SolicitacaoObserver"]
    NS["«control»<br/>:NotificacoesService"]
    LIS["«control»<br/>:RespostaSolicitacaoOrcamentoListener"]
    MAIL["«boundary»<br/>:RespostaSolicitacaoOrcamentoMailable"]
    EM(["«actor»<br/>Serviço de e-mail"])
    N1["3.1.2 a 3.1.5 são executadas na mesma<br/>transação, com bloqueio da linha"]:::nota

    P -->|"1: acessarSolicitacoesRecebidas()<br/>2: abrirResposta(solicitacao)"| SEC
    SEC -->|"1.2: exibirSolicitacoes(solicitacoes)"| P
    SEC -->|"1.1: lista := index(papel = prestador)"| CTRL
    SEC -->|"2.1: abrir(solicitacao)"| MOD
    P -->|"3: informarResposta(valor, observacoes)<br/>4 [desiste]: fechar()<br/>5 [confirma]: enviar()"| MOD
    MOD -->|"5.2 [respondida]: exibirConfirmacao()<br/>5.3 [inválida, sem permissão ou solicitação indisponível]: indicarCorrecoes(erros)"| P
    MOD -->|"5.1: resposta := responder(solicitacao_id, valor, observacao)"| CTRL
    CTRL -->|"5.1.1: validate(regras)<br/>5.1.4: exigeAberta(solicitacao)"| CTRL
    CTRL -->|"1.1.1: solicitacoes := query()->get()<br/>5.1.2 [valor válido]: solicitacao := lockForUpdate()->findOrFail(id)<br/>5.1.5 [autorizado e aberta]: update(valor, observacao_prestador, respondido_em)<br/>5.1.6: solicitante() e usuarioPrestador()"| ORC
    CTRL -->|"5.1.3: autorizado := responder(usuario, solicitacao)"| POL
    ORC -->|"5.1.5.1: updated(solicitacao)"| OBS
    OBS -->|"5.1.5.1.1: solicitacaoAlterada(solicitacao)"| NS
    CTRL -->|"5.1.7 [respondida]: handle(evento)"| LIS
    LIS -->|"5.1.7.1: «create» (email, nome, prestador)<br/>5.1.7.2: queue()"| MAIL
    MAIL -->|"5.1.7.2.1: send()"| EM
    N1 -.- CTRL

    classDef nota fill:#fff5ad,stroke:#aaaa33,color:#333333
```

A mensagem 1.1 corresponde à requisição `GET /api/orcamentos?papel=prestador`, e a 5.1, à requisição `POST /api/orcamentos/nova-resposta`. A política de acesso (5.1.3) confere a RN13, e a operação `exigeAberta` (5.1.4) recusa solicitações canceladas ou já decididas. A notificação "orcamento-recebido" é criada pelo serviço de notificações durante a mensagem 5.1.5.1.1.

### Comunicação da UC27: Aceitar orçamento

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}}}%%
flowchart TB
    C(["«actor»<br/>Contratador"])
    UI["«boundary»<br/>:SolicitacaoView"]
    CTRL["«control»<br/>:IntegracaoOrcamentoController"]
    POL["«control»<br/>:PrestadorOrcamentoPolicy"]
    ORC["«entity»<br/>:PrestadorOrcamento"]
    OBS["«control»<br/>:SolicitacaoObserver"]
    NS["«control»<br/>:NotificacoesService"]
    ACO["«entity»<br/>:Acordo"]
    WA(["«actor»<br/>WhatsApp"])
    N1["3.1.1 a 3.1.5 são executadas na mesma<br/>transação (RN06 e RN16)"]:::nota

    C -->|"1: abrirSolicitacao(id)<br/>2: aceitar()<br/>3 [desiste]: fechar()<br/>3 [confirma]: confirmar()<br/>4 [aceito]: abrirWhatsapp()"| UI
    UI -->|"1.2: exibirOrcamento(valor, observacao)<br/>2.1: pedirConfirmacao()<br/>3.2 [aceito]: exibirContatoLiberado()<br/>3.3 [indisponível para aceite]: informarIndisponibilidade()"| C
    UI -->|"1.1: solicitacao := show(solicitacao)<br/>3.1: resposta := aceitar(idSolicitacao)<br/>4.1: url := whatsapp(idSolicitacao, formato = json)"| CTRL
    CTRL -->|"1.1.1: view(usuario, solicitacao)<br/>3.1.2: autorizado := decidir(usuario, solicitacao)<br/>4.1.2: view(usuario, solicitacao)"| POL
    CTRL -->|"3.1.3: exigeAberta(solicitacao)<br/>4.1.4: url := montarUrl(telefone, descricao)"| CTRL
    CTRL -->|"3.1.1: solicitacao := lockForUpdate()->findOrFail(id)<br/>3.1.4 [apto para aceite]: update(aceito = true, decidido_em)<br/>4.1.1: solicitacao := findOrFail(id)<br/>4.1.3: prestador := usuarioPrestador()"| ORC
    ORC -->|"3.1.4.1: updated(solicitacao)"| OBS
    OBS -->|"3.1.4.1.1: solicitacaoAlterada(solicitacao)"| NS
    CTRL -->|"3.1.5 [apto para aceite]: «create» firstOrCreate(orcamento_id, finalizado = false)"| ACO
    UI -->|"4.2: abrirConversa(url)"| WA
    N1 -.- CTRL

    classDef nota fill:#fff5ad,stroke:#aaaa33,color:#333333
```

A mensagem 3.1 registra o aceite e cria o acordo; a 4.1 obtém o endereço do WhatsApp (UC28, incluída) e a 4.2 abre a conversa com o Prestador. As mensagens reflexivas 3.1.3 e 4.1.4 representam as operações privadas do próprio controlador. Quando o orçamento não está apto para aceite, as mensagens 3.1.4 e 3.1.5 não são enviadas, e a tela informa a indisponibilidade ao Contratador (3.3).

### Comunicação da UC29: Recusar orçamento

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}}}%%
flowchart TB
    C(["«actor»<br/>Contratador"])
    UI["«boundary»<br/>:SolicitacaoView"]
    CTRL["«control»<br/>:IntegracaoOrcamentoController"]
    POL["«control»<br/>:PrestadorOrcamentoPolicy"]
    ORC["«entity»<br/>:PrestadorOrcamento"]
    OBS["«control»<br/>:SolicitacaoObserver"]
    NS["«control»<br/>:NotificacoesService"]
    N1["ref: Consultar orçamento<br/>(mesma interação da UC27)"]:::nota
    N2["nenhum acordo é criado (RN17)"]:::nota

    C -->|"1: recusar()<br/>2 [desiste]: fechar()<br/>2 [confirma]: confirmar()"| UI
    UI -->|"1.1: pedirConfirmacao()<br/>2.2 [apto para recusa]: exibirConfirmacao()<br/>2.3 [indisponível para recusa]: informarIndisponibilidade()"| C
    UI -.- N1
    UI -->|"2.1: resposta := recusar(idSolicitacao)"| CTRL
    CTRL -->|"2.1.2: autorizado := decidir(usuario, solicitacao)"| POL
    CTRL -->|"2.1.3: exigeAberta(solicitacao)"| CTRL
    CTRL -->|"2.1.1: solicitacao := lockForUpdate()->findOrFail(id)<br/>2.1.4 [apto para recusa]: update(aceito = false, decidido_em)"| ORC
    ORC -->|"2.1.4.1: updated(solicitacao)"| OBS
    OBS -->|"2.1.4.1.1: solicitacaoAlterada(solicitacao)"| NS
    N2 -.- ORC

    classDef nota fill:#fff5ad,stroke:#aaaa33,color:#333333
```

A recusa altera apenas os campos `aceito` e `decidido_em` do orçamento (2.1.4) e não envolve a entidade `Acordo` (RN17). A notificação "orcamento-recusado" é criada para o Prestador durante a mensagem 2.1.4.1.1.

---

## Referências

BEZERRA, Eduardo. **Princípios de análise e projeto de sistemas com UML**. 3. ed. Rio de Janeiro: Elsevier, 2015. Cap. 5: Modelagem de classes de análise; Cap. 7: Modelagem de interações.

OLIVEIRA, Augusto Cesar Melo de. **Material de aula da disciplina Análise e Projeto de Sistemas de Informação**. Maceió: IFAL, 2026.

BEZERRA, Eduardo. **Princípios de análise e projeto de sistemas com UML**. 3. ed. Rio de Janeiro: Elsevier, 2015. Cap. 7: Modelagem de interações.

GUEDES, Gilleanes T. A. **UML 2**: uma abordagem prática. 3. ed. São Paulo: Novatec, 2018.

OBJECT MANAGEMENT GROUP. **OMG Unified Modeling Language (OMG UML)**: version 2.5.1. Needham: OMG, 2017. Disponível em: https://www.omg.org/spec/UML/2.5.1. Acesso em: 10 dez. 2026.

A fonte destes diagramas está em [docs/diagramas](https://github.com/quokequack/Workinhoo/tree/main/docs/diagramas) e no [site oficial](https://isaquebraga.github.io/docs-workinhoo/docs/diagramas).
