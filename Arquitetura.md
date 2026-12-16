# Arquitetura

Esta seção descreve a arquitetura do Workinhoo, item 3 da AV2 da disciplina Análise e Projeto de Sistemas de Informação. O sistema segue a arquitetura cliente-servidor: o front-end é uma aplicação de página única (SPA) feita com Vue.js, que consome uma API REST feita com Laravel. A API concentra as regras de negócio, a validação dos dados, o acesso ao banco de dados PostgreSQL e o envio de e-mails.

| Artefato | Conteúdo |
|---|---|
| [Diagrama de pacotes](#diagrama-de-pacotes) | Pacotes do front-end e da API, com as dependências extraídas do código |
| [Classes e interfaces](#classes-e-interfaces) | Hierarquias de classes da API, contratos (interfaces) do framework implementados pelo sistema, classes do módulo de orçamento e interfaces TypeScript do front-end |
| [Padrão MVC e frameworks](#padrão-mvc-e-frameworks) | Aplicação do padrão MVC no Laravel e no Vue.js, relação com as categorias BCE e frameworks e bibliotecas utilizados |

## Visão geral

```mermaid
flowchart LR
    U(["Contratador e Prestador"]) --> F["workinhoo-front<br/>SPA Vue.js 3"]
    F -->|"HTTP/JSON (Axios)"| A["workinhoo-api<br/>API REST Laravel 13"]
    A --> B[("PostgreSQL 16")]
    A -->|"fila de e-mails"| E(["Serviço de e-mail"])
    U -.->|"negociação"| W(["WhatsApp"])
```

O repositório principal ([quokequack/Workinhoo](https://github.com/quokequack/Workinhoo)) reúne a API (`workinhoo-api`) e o front-end (`workinhoo-front`) como submódulos do Git, de modo que cada parte tem o seu próprio histórico e o seu próprio processo de integração contínua.

## Decisões de arquitetura

| Decisão | Justificativa |
|---|---|
| Separar front-end e API em aplicações distintas | Permite evoluir a interface e as regras de negócio de forma independente e prepara o front-end para funcionar como PWA (RP01) |
| Usar o padrão MVC do Laravel | Os controladores recebem a requisição e devolvem a resposta. Na maior parte dos módulos, a lógica de cada caso de uso fica em classes de ação (`Actions`) e serviços (`Services`); no processo de orçamento, ela está concentrada no `IntegracaoOrcamentoController` |
| Validar a entrada antes de alterar os dados | Os Form Requests validam a requisição antes da execução do controlador; no processo de orçamento, a validação é feita no início de cada método com `$request->validate` |
| Autorizar com políticas de acesso | As regras sobre quem pode ver, responder ou decidir uma solicitação, alterar um portfólio ou finalizar um acordo ficam nas `Policies`, separadas dos controladores |
| Gravar operações compostas em transação | Aceite e criação do acordo, finalização e recibo, e criação da avaliação são executados em transação, com bloqueio da linha da solicitação, para evitar decisões duplicadas |
| Notificar por eventos, filas e observadores | O registro da solicitação não espera o envio do e-mail: o evento aciona o ouvinte, que coloca a mensagem na fila. As notificações exibidas no sistema são criadas pelos observadores dos modelos, sempre que uma solicitação, um acordo ou uma avaliação muda |
| Manter o vocabulário do domínio em português | Classes, tabelas e rotas usam os termos do negócio (solicitação, orçamento, acordo), o que aproxima o código da especificação |

---

## Diagrama de Pacotes

O diagrama de pacotes é um diagrama estrutural da UML que agrupa os elementos do sistema em pacotes e mostra as dependências entre eles. Uma dependência, representada por uma seta tracejada com ponta aberta, indica que os elementos do pacote de origem usam elementos do pacote de destino, de modo que uma mudança no destino pode exigir mudanças na origem (BEZERRA, 2015).

No Workinhoo, os pacotes correspondem às pastas do código: no front-end, às pastas de `src/`; na API, aos namespaces de `app/` e às demais pastas do projeto Laravel. As dependências foram extraídas das declarações `use` (PHP) e `import` (TypeScript, incluindo as importações dinâmicas do roteador) da branch `main` da API e do front-end, em 16/12/2026, e das referências aos templates de e-mail feitas pelas classes do pacote `Mail`.

O modelo é apresentado em dois diagramas: a visão geral do sistema e o detalhamento do pacote `app` da API, onde está a maior parte das classes. Clique em um diagrama para abri-lo em tamanho original.

### Visão geral do sistema

[![Diagrama de pacotes do Workinhoo: pacotes do front-end e da API, com a dependência HTTP/JSON entre services e routes e as dependências para Vue.js, Axios, Leaflet e Laravel](https://raw.githubusercontent.com/quokequack/Workinhoo/main/docs/arquitetura/diagrama-de-pacotes.svg)](https://raw.githubusercontent.com/quokequack/Workinhoo/main/docs/arquitetura/diagrama-de-pacotes.svg)

O sistema é formado por dois pacotes principais, que correspondem aos submódulos do repositório. O front-end (`workinhoo-front`) depende da API (`workinhoo-api`) apenas por meio do pacote `services`, que concentra as chamadas HTTP; nenhuma tela acessa a API diretamente. Os pacotes externos com o estereótipo «framework» ou «biblioteca» representam as dependências de terceiros, descritas em [Padrão MVC e frameworks](#padrão-mvc-e-frameworks).

| Pacote | Conteúdo | Responsabilidade |
|---|---|---|
| `router` | `index.ts` | Define as rotas da SPA (Vue Router), carrega as telas sob demanda e protege as rotas que exigem sessão |
| `views` | 26 telas e abas, como `PaginaInicialView`, `BuscarView`, `PrestadorView`, `SolicitacaoView` e `PerfilPrestadorView` | Páginas da aplicação, compostas pelos componentes |
| `components` | 71 componentes em 14 pastas, como `ModalSolicitarOrcamento`, `SinoNotificacoes` e `GerenciarPortfolio` | Partes reutilizáveis das telas, incluindo os modais |
| `composables` | 6 arquivos, como `useAoAlterarDados.ts` e `useNavegacaoLogada.ts` | Lógica reutilizável escrita com a Composition API do Vue |
| `stores` | `auth.ts` e `avisos.ts` | Estado global com Pinia: usuário autenticado e avisos exibidos na tela |
| `services` | 10 arquivos, como `api.ts`, `solicitacoes.ts`, `prestadores.ts`, `perfil.ts` e `adaptadores.ts` | Comunicação com a API por meio do Axios e conversão das respostas para os tipos das telas |
| `types` | 6 arquivos, como `prestador.ts`, `solicitacao.ts` e `notificacao.ts` | Interfaces TypeScript dos dados exibidos nas telas |
| `utils` | 8 arquivos, como `formatos.ts`, `datas.ts` e `solicitacoes.ts` | Funções auxiliares de formatação, datas e status |
| `mocks` | `api/` (9 arquivos) | API simulada no navegador, carregada por `main.ts` apenas quando `VITE_API_SIMULADA=true` |
| `assets` | Imagens (WebP), ícones (SVG) e estilos | Recursos estáticos |
| `routes` | `api.php`, `auth.php` e `web.php` | Associação entre as rotas HTTP e os métodos dos controladores |
| `app` | 155 classes PHP | Código da aplicação, detalhado no próximo diagrama |
| `database` | Migrations, seeders e factories | Estrutura e carga inicial do banco de dados |
| `resources` | Templates Blade | Corpo dos e-mails enviados pelo sistema |
| `tests` | Testes de funcionalidade e de integração (Pest) | Verificação automatizada das rotas e das ações |

### Pacote app da API

[![Diagrama de pacotes do pacote app da API do Workinhoo, com o pacote Http contendo Controllers, Requests e Resources e as dependências entre Actions, Services, DTO, Enums, Models, Observers, Policies, Events, Listeners, Mail e os demais pacotes](https://raw.githubusercontent.com/quokequack/Workinhoo/main/docs/arquitetura/diagrama-de-pacotes-api.svg)](https://raw.githubusercontent.com/quokequack/Workinhoo/main/docs/arquitetura/diagrama-de-pacotes-api.svg)

| Pacote | Classes | Responsabilidade | Exemplos |
|---|---|---|---|
| `Http\Controllers` | 25 | Receber as requisições HTTP e devolver as respostas em JSON | `IntegracaoOrcamentoController`, `PrestadorController`, `PerfilController`, `AvaliacaoServicoController` |
| `Http\Requests` | 20 | Validar os dados de entrada antes da execução do controlador | `SignupRequest`, `BuscaPrestadorRequest`, `TornaPrestadorRequest` |
| `Http\Resources` | 13 | Converter modelos na representação JSON devolvida ao front-end | `SolicitacaoCompletaResource`, `PerfilPrestadorResource`, `ReciboResource` |
| `Actions` | 31 | Executar uma operação de caso de uso por classe | `BuscaPrestadores`, `CriaAvaliacao`, `TornaPrestador`, `GeraRecibo` |
| `Services` | 7 | Coordenar operações compostas e integrações externas | `NotificacoesService`, `ViaCepClient`, `GeocodificacaoClient`, `IbgeClient` |
| `DTO` | 11 | Transportar dados entre as camadas | `NovaAvaliacaoDTO`, `NovoPrestadorDTO`, `ReciboDTO` |
| `Enums` | 1 | Enumerações do domínio | `StatusSolicitacao` |
| `Models` | 19 | Representar as entidades persistentes (Eloquent) | `Usuario`, `Prestador`, `PrestadorOrcamento`, `Acordo`, `Avaliacao`, `Notificacao` |
| `Observers` | 3 | Reagir à criação e à alteração dos modelos e gerar notificações | `SolicitacaoObserver`, `AcordoObserver`, `AvaliacaoObserver` |
| `Policies` | 3 | Regras de autorização sobre os modelos | `PrestadorOrcamentoPolicy`, `AcordoPolicy`, `PortfolioPolicy` |
| `Events` | 4 | Representar fatos do domínio que geram e-mails | `NovaSolicitacaoOrcamentoEvent` |
| `Listeners` | 4 | Reagir aos eventos e colocar os e-mails na fila | `NovaSolicitacaoOrcamentoListener` |
| `Mail` | 4 | Montar as mensagens de e-mail | `NovaSolicitacaoOrcamentoMailable` |
| `Providers` | 2 | Registrar eventos, ouvintes, observadores e políticas na inicialização | `AppServiceProvider`, `EventServiceProvider` |
| `Exceptions` | 3 | Exceções da aplicação | `SolicitacaoNaoEncontradaException` |
| `Support` | 3 | Utilitários e objetos de valor | `UUID`, `Arquivo`, `GeraSlug` |
| `Console` | 2 | Comandos Artisan para a carga de cidades e bairros | `CargaCidades`, `CargaBairros` |

### Dependências entre os pacotes

| Pacote | Depende de | Exemplo da dependência |
|---|---|---|
| `services` (front) | `routes` (API) | `solicitacoes.ts` usa a instância do Axios de `api.ts` para enviar as requisições HTTP com JSON |
| `routes` | `Http\Controllers` | `api.php` associa `POST /api/orcamentos/nova-solicitacao` a `IntegracaoOrcamentoController@criar` |
| `Http\Controllers` | `Http\Requests`, `Http\Resources`, `Actions`, `Services`, `DTO`, `Events`, `Exceptions`, `Models` | `IntegracaoOrcamentoController` grava `PrestadorOrcamento`, dispara `NovaSolicitacaoOrcamentoEvent` e devolve `SolicitacaoCompletaResource` |
| `Http\Requests` e `Http\Resources` | `Enums`, `Models` | `SolicitacaoOrcamentoResource` usa `StatusSolicitacao` para exibir o status de cada solicitação |
| `Actions` | `DTO`, `Enums`, `Models`, `Services`, `Exceptions`, `Support` | `CriaAvaliacao` recebe o `NovaAvaliacaoDTO`, grava `Avaliacao` e guarda as mídias com o `Arquivo` |
| `Services` | `Actions`, `Models`, `Exceptions` | `NotificacoesService` grava `Notificacao`; `TokenService` usa ações de `Auth` |
| `Observers` | `Models`, `Services` | `SolicitacaoObserver` chama o `NotificacoesService` quando uma `PrestadorOrcamento` é criada ou alterada |
| `Policies` | `Models` | `PrestadorOrcamentoPolicy` autoriza operações sobre `PrestadorOrcamento` |
| `DTO` | `Http\Requests` | `SolicitacaoOrcamentoDTO::fromRequest` lê os dados validados do Form Request |
| `Enums` | `Models` | `StatusSolicitacao::daSolicitacao` recebe uma `PrestadorOrcamento` |
| `Listeners` | `Events`, `Mail` | `NovaSolicitacaoOrcamentoListener` trata o evento e cria o `NovaSolicitacaoOrcamentoMailable` |
| `Mail` | `resources` | O e-mail de nova solicitação usa o template `emails.nova_solicitacao_orcamento` |
| `Providers` | `Events`, `Listeners`, `Models`, `Observers`, `Policies` | `AppServiceProvider` registra os observadores dos modelos e a `PortfolioPolicy`; as demais políticas são encontradas pelo Laravel pela convenção de nomes |
| `Models` | `Support` | Os modelos geram o `uuid` com o objeto de valor `UUID` |
| `Console` | `Actions` | `CargaCidades` executa `ImportaCidades` |
| `database` | `Models`, `Support` | Seeders e factories criam registros dos modelos |

### Observações de projeto

- Há uma dependência cíclica entre os pacotes `Actions` e `Services`: `ImportaCidades` e `ResolveLocalizacaoBusca` (Actions) usam os clientes de APIs externas `IbgeClient`, `ViaCepClient` e `GeocodificacaoClient` (Services), enquanto `TokenService` e `AlterarSenhaService` (Services) usam classes de Actions. Não há ciclo entre classes, mas mover os clientes de APIs externas para um pacote próprio eliminaria o ciclo entre os pacotes.
- O pacote `DTO` depende de `Http\Requests` porque os métodos `fromRequest` recebem o Form Request. Isso acopla os DTOs à camada HTTP; a dependência inversa (o controlador entregar ao DTO apenas um array validado) tornaria os DTOs reutilizáveis em comandos de console e testes.
- O `IntegracaoOrcamentoController` concentra o processo de orçamento e valida a entrada no próprio método, sem `FormRequest`. Ainda existem no pacote a primeira versão do módulo (`SolicitacaoOrcamentoController`, `OrcamentoService` e as ações de orçamento), sem rotas associadas, que podem ser removidas em uma limpeza do código.
- No front-end, todas as chamadas à API passam pelo pacote `services`, o que centraliza a configuração do Axios (cookies de sessão e token CSRF) em um único ponto.
- Os pacotes do front-end não têm dependências cíclicas: o tipo do usuário autenticado fica em `types`, e não em `stores`, para que `services` não dependa de `stores`.

---

## Classes e Interfaces

Esta página apresenta as classes e as interfaces que estruturam o Workinhoo. Na API, as classes da aplicação estendem classes do Laravel e implementam contratos (interfaces) do framework e do pacote `tymon/jwt-auth`; a aplicação não declara interfaces próprias, e as dependências entre as suas classes são resolvidas pelo contêiner de serviços do Laravel, que injeta as instâncias pelos construtores. No front-end, as interfaces TypeScript definem o formato dos dados manipulados pelas telas.

Os diagramas foram construídos a partir do código da branch `main` da API e do front-end, em 16/12/2026. A organização das classes em pacotes está no [diagrama de pacotes](#diagrama-de-pacotes).

### Hierarquias e contratos da API

O diagrama mostra, à esquerda, as interfaces; no centro, as classes do framework (estereótipo «Laravel») e a classe base `Controller` da aplicação; à direita, exemplos de classes do Workinhoo que as especializam. A seta contínua com triângulo vazado representa a generalização (herança), e a seta tracejada com triângulo vazado, a realização de uma interface.

```mermaid
classDiagram
    direction RL
    class ValidatesWhenResolved {
        <<interface>>
        +validateResolved() void
    }
    class Responsable {
        <<interface>>
        +toResponse(request) Response
    }
    class MailableContract {
        <<interface>>
        +send(mailer)
        +queue(queue)
        +to(address)
    }
    class AuthenticatableContract {
        <<interface>>
        +getAuthIdentifier() mixed
        +getAuthPassword() string
    }
    class JWTSubject {
        <<interface>>
        +getJWTIdentifier() mixed
        +getJWTCustomClaims() array
    }
    class Arrayable {
        <<interface>>
        +toArray() array
    }
    class Jsonable {
        <<interface>>
        +toJson(options) string
    }
    class FormRequest {
        <<Laravel>>
        +validated(key) mixed
    }
    class JsonResource {
        <<Laravel>>
        +toArray(request) array
    }
    class Mailable {
        <<Laravel>>
        +envelope() Envelope
        +content() Content
    }
    class Model {
        <<Laravel>>
        +save() bool
        +update(attributes) bool
    }
    class User {
        <<Laravel>>
    }
    class Controller {
        <<abstract>>
        +sucesso(data) JsonResponse
        +criado(registro) JsonResponse
        +semConteudo(data) JsonResponse
        +erro(data) JsonResponse
    }
    FormRequest ..|> ValidatesWhenResolved
    JsonResource ..|> Responsable
    Mailable ..|> MailableContract
    Model ..|> Arrayable
    Model ..|> Jsonable
    User --|> Model
    User ..|> AuthenticatableContract
    ReciboController --|> Controller
    PortfolioController --|> Controller
    SignupRequest --|> FormRequest
    BuscaPrestadorRequest --|> FormRequest
    SolicitacaoCompletaResource --|> JsonResource
    PerfilPrestadorResource --|> JsonResource
    NovaSolicitacaoOrcamentoMailable --|> Mailable
    RespostaSolicitacaoOrcamentoMailable --|> Mailable
    PrestadorOrcamento --|> Model
    Acordo --|> Model
    Notificacao --|> Model
    Usuario --|> User
    Usuario ..|> JWTSubject
```

| Interface | Origem | Métodos exigidos | Quem a realiza no Workinhoo |
|---|---|---|---|
| `ValidatesWhenResolved` | `Illuminate\Contracts\Validation` | `validateResolved()` | Todos os Form Requests, por herança de `FormRequest`. O Laravel valida a requisição ao injetá-la no controlador |
| `Responsable` | `Illuminate\Contracts\Support` | `toResponse($request)` | Todos os API Resources, por herança de `JsonResource`. Um resource pode ser devolvido diretamente pelo controlador |
| `Mailable` (`MailableContract`) | `Illuminate\Contracts\Mail` | `send()`, `queue()`, `to()`, entre outros | Os quatro e-mails do sistema, por herança da classe `Mailable` |
| `Authenticatable` (`AuthenticatableContract`) | `Illuminate\Contracts\Auth` | `getAuthIdentifier()`, `getAuthPassword()`, entre outros | `Usuario`, por herança de `Illuminate\Foundation\Auth\User`. É o que permite ao Sanctum autenticar o usuário por sessão |
| `JWTSubject` | `Tymon\JWTAuth\Contracts` | `getJWTIdentifier()` e `getJWTCustomClaims()` | `Usuario`, diretamente. O pacote `tymon/jwt-auth` está instalado e configurado, mas nenhum guard de autenticação o utiliza; a autenticação em uso é a do Sanctum |
| `Arrayable` e `Jsonable` | `Illuminate\Contracts\Support` | `toArray()` e `toJson()` | Todos os modelos, por herança de `Model`. Permitem devolver modelos como JSON |

Os nomes `MailableContract` e `AuthenticatableContract` são os apelidos usados pelo próprio Laravel para diferenciar as interfaces das classes de mesmo nome.

### Classes do módulo de orçamento

O módulo de orçamento implementa os casos de uso principais (UC25, UC26, UC27 e UC29) e também o cancelamento, a finalização do serviço e o recibo. O primeiro diagrama mostra o controlador, a política de acesso, o observador, o serviço de notificações e as entidades. As associações com navegabilidade indicam as dependências injetadas pelo construtor, e as dependências tracejadas indicam o uso de uma classe dentro de um método.

```mermaid
classDiagram
    direction TB
    class IntegracaoOrcamentoController {
        +index(request) AnonymousResourceCollection
        +show(solicitacao) SolicitacaoCompletaResource
        +criar(request) JsonResponse
        +responder(request) SolicitacaoCompletaResource
        +aceitar(idSolicitacao) SolicitacaoCompletaResource
        +recusar(idSolicitacao) SolicitacaoCompletaResource
        +cancelar(idSolicitacao) SolicitacaoCompletaResource
        +finalizar(idSolicitacao) SolicitacaoCompletaResource
        +whatsapp(request, idSolicitacao) Response
        +anexo(solicitacao, indice) Response
        -alterar(id, acao) PrestadorOrcamento
        -exigeAberta(solicitacao) void
    }
    class PrestadorOrcamentoPolicy {
        +responder(usuario, solicitacao) bool
        +decidir(usuario, solicitacao) bool
        +view(usuario, solicitacao) bool
    }
    class SolicitacaoObserver {
        -notificacoes: NotificacoesService
        +created(solicitacao) void
        +updated(solicitacao) void
    }
    class AcordoObserver {
        -notificacoes: NotificacoesService
        +updated(acordo) void
    }
    class NotificacoesService {
        +novaSolicitacao(solicitacao) void
        +solicitacaoAlterada(solicitacao) void
        +servicoConcluido(solicitacao) void
        +avaliacaoRecebida(avaliacao) void
        -enviar(usuarioId, solicitacaoId, tipo, titulo, texto) void
    }
    class StatusSolicitacao {
        <<enumeration>>
        AguardandoResposta
        Respondida
        Aceita
        Recusada
        Concluida
        Cancelada
        +daSolicitacao(solicitacao)$ StatusSolicitacao
    }
    class PrestadorOrcamento {
        descricao: string
        servico: string
        cidade: string
        bairro: string
        horarios: array
        anexos: array
        valor: decimal
        observacao_prestador: string
        aceito: bool
        respondido_em: datetime
        decidido_em: datetime
        cancelado_em: datetime
        +solicitante() Usuario
        +usuarioPrestador() Usuario
        +acordo() Acordo
        +porId(id)$ PrestadorOrcamento
    }
    class Acordo {
        finalizado: bool
        +orcamento() PrestadorOrcamento
        +recibo() Recibo
    }
    class Recibo {
        data_servico: date
        +acordo() Acordo
    }
    class Notificacao {
        tipo: string
        titulo: string
        texto: string
        lida_em: datetime
    }
    IntegracaoOrcamentoController ..> PrestadorOrcamentoPolicy : Gate
    IntegracaoOrcamentoController ..> PrestadorOrcamento
    IntegracaoOrcamentoController ..> Acordo : «create»
    IntegracaoOrcamentoController ..> Recibo : «create»
    SolicitacaoObserver --> NotificacoesService
    AcordoObserver --> NotificacoesService
    SolicitacaoObserver ..> PrestadorOrcamento : observa
    AcordoObserver ..> Acordo : observa
    NotificacoesService ..> Notificacao : «create»
    StatusSolicitacao ..> PrestadorOrcamento
    Acordo "0..1" --> "1" PrestadorOrcamento : orcamento
    Recibo "0..1" --> "1" Acordo : acordo
```

O segundo diagrama mostra as classes de apoio do módulo: o recurso que converte a solicitação em JSON, os eventos disparados pelo controlador, os ouvintes que tratam os eventos e os e-mails criados pelos ouvintes.

```mermaid
classDiagram
    direction LR
    class IntegracaoOrcamentoController
    class SolicitacaoCompletaResource {
        +toArray(request) array
    }
    class NovaSolicitacaoOrcamentoEvent {
        +email: string
        +nomeProvedor: string
        +broadcastOn() array
    }
    class RespostaSolicitacaoOrcamentoEvent {
        +email: string
        +nome: string
        +prestador: string
        +broadcastOn() array
    }
    class NovaSolicitacaoOrcamentoListener {
        +handle(evento) void
    }
    class RespostaSolicitacaoOrcamentoListener {
        +handle(evento) void
    }
    class NovaSolicitacaoOrcamentoMailable {
        +email: string
        +nome: string
        +envelope() Envelope
        +content() Content
    }
    class RespostaSolicitacaoOrcamentoMailable {
        +email: string
        +nome: string
        +prestador: string
        +envelope() Envelope
        +content() Content
    }
    IntegracaoOrcamentoController ..> SolicitacaoCompletaResource : «create»
    IntegracaoOrcamentoController ..> NovaSolicitacaoOrcamentoEvent : dispara
    IntegracaoOrcamentoController ..> RespostaSolicitacaoOrcamentoEvent : dispara
    NovaSolicitacaoOrcamentoListener ..> NovaSolicitacaoOrcamentoEvent : trata
    RespostaSolicitacaoOrcamentoListener ..> RespostaSolicitacaoOrcamentoEvent : trata
    NovaSolicitacaoOrcamentoListener ..> NovaSolicitacaoOrcamentoMailable : «create»
    RespostaSolicitacaoOrcamentoListener ..> RespostaSolicitacaoOrcamentoMailable : «create»
```

A primeira versão do módulo (`SolicitacaoOrcamentoController`, `OrcamentoService`, `SolicitacaoOrcamentoDTO`, `RespostaOrcamentoDTO` e as ações `CriaSolicitacao`, `RespondeSolicitacao`, `AceitaOrcamento`, `RecusaOrcamento` e `CriaAcordo`) continua no código, mas não está associada a nenhuma rota e por isso não aparece nos diagramas.

### Inventário das classes da API

| Pacote | Superclasse ou contrato | Classes |
|---|---|---|
| `Http\Controllers` | `Controller` (da aplicação) | 9 classes: `AuthController`, `SignupController`, `AlterarSenhaController`, `RecuperacaoSenhaController`, `VerificacaoEmailController`, `PortfolioController`, `AvaliacaoController`, `ReciboController` e `SolicitacaoOrcamentoController` |
| `Http\Controllers` | Nenhuma | 15 classes, como `IntegracaoOrcamentoController`, `PrestadorController`, `PerfilController`, `AvaliacaoServicoController`, `NotificacaoController` e `TornaPrestadorController` |
| `Http\Requests` | `FormRequest` | 20 classes, como `SignupRequest`, `LoginRequest`, `BuscaPrestadorRequest`, `TornaPrestadorRequest` e `StoreAvaliacaoRequest` |
| `Http\Resources` | `JsonResource` | 13 classes, como `SolicitacaoCompletaResource`, `PerfilPrestadorResource`, `ResumoPrestadorResource`, `ReciboResource` e `NotificacaoResource` |
| `Models` | `Model` | 18 modelos, como `Prestador`, `PrestadorOrcamento`, `Acordo`, `Recibo`, `Avaliacao`, `AvaliacaoEstatistica`, `CategoriaServico` e `Notificacao` |
| `Models` | `User` e `JWTSubject` | `Usuario` |
| `Mail` | `Mailable` | `NovaSolicitacaoOrcamentoMailable`, `RespostaSolicitacaoOrcamentoMailable`, `RecuperarSenhaMailable`, `VerificarEmailMailable` |
| `Enums` | `enum` (PHP) | `StatusSolicitacao` |
| `Exceptions` | `Exception` (PHP) | `SolicitacaoNaoEncontradaException`, `TokenInvalidoException`, `UsuarioNaoEncontradoException` |
| `Console` | `Command` | `CargaCidades`, `CargaBairros` |
| `Providers` | `ServiceProvider` | `AppServiceProvider`, `EventServiceProvider` |
| `Actions`, `Services`, `DTO`, `Events`, `Listeners`, `Observers`, `Policies` e `Support` | Nenhuma (classes simples) | 66 classes, como `BuscaPrestadores`, `CriaAvaliacao`, `NotificacoesService`, `NovaAvaliacaoDTO`, `SolicitacaoObserver`, `PrestadorOrcamentoPolicy` e `UUID` |

### Interfaces TypeScript do front-end

No front-end, as interfaces TypeScript da pasta `src/types` descrevem os dados exibidos nas telas, já convertidos pelos adaptadores de `services/adaptadores.ts`. O diagrama mostra as interfaces do perfil do prestador (`prestador.ts`), da solicitação de orçamento (`solicitacao.ts`) e do usuário autenticado (`usuario.ts`). A composição indica que as especialidades, os itens de portfólio e as avaliações fazem parte do objeto `Prestador`, e que as partes e a resposta fazem parte da `Solicitacao`.

```mermaid
classDiagram
    direction LR
    class Prestador {
        <<interface>>
        id: number
        usuarioUuid: string
        nome: string
        nota: number
        totalAvaliacoes: number
        bio: string
        area: AreaAtendida
        especialidades: Especialidade[]
        portfolio: PortfolioItem[]
        avaliacoes: Avaliacao[]
        precosReferencia: PrecosReferencia
        formasPagamento: string[]
        extras: ServicoOferecido[]
        servicosConcluidos: number
    }
    class AreaAtendida {
        <<interface>>
        cidade: string
        estado: string
        atendeCidadeToda: boolean
        bairros: string[]
    }
    class Especialidade {
        <<interface>>
        id: number
        nome: string
        precoBase: number
        servicos: ServicoOferecido[]
    }
    class ServicoOferecido {
        <<interface>>
        nome: string
        preco: number
    }
    class PortfolioItem {
        <<interface>>
        id: number | string
        tipoMidia: imagem | video
        imagemUrl: string
        titulo: string
        descricao: string
    }
    class Avaliacao {
        <<interface>>
        id: number
        nota: number
        texto: string
        autor: string
        tags: string[]
    }
    class PrecosReferencia {
        <<interface>>
        hora: number
        diaria: number
        quinzena: number
        mes: number
    }
    class Solicitacao {
        <<interface>>
        id: number
        papel: PapelSolicitacao
        status: StatusSolicitacao
        especialidade: string
        descricao: string
        horarios: string[]
        anexos: string[]
        contratador: ParteSolicitacao
        prestador: PrestadorSolicitacao
        resposta: RespostaOrcamento
        reciboId: number
    }
    class ParteSolicitacao {
        <<interface>>
        uuid: string
        nome: string
        contato: string
    }
    class PrestadorSolicitacao {
        <<interface>>
        id: number
        profissao: string
    }
    class RespostaOrcamento {
        <<interface>>
        valor: number
        observacao: string
        respondidaEm: string
    }
    class AuthUser {
        <<interface>>
        uuid: string
        nome: string
        email: string
        is_prestador: boolean
        email_verificado: boolean
        prestador_id: number
    }
    Prestador "1" *-- "1" AreaAtendida : area
    Prestador "1" *-- "*" Especialidade : especialidades
    Especialidade "1" *-- "*" ServicoOferecido : servicos
    Prestador "1" *-- "*" PortfolioItem : portfolio
    Prestador "1" *-- "*" Avaliacao : avaliacoes
    Prestador "1" *-- "1" PrecosReferencia : precosReferencia
    Solicitacao "1" *-- "1" ParteSolicitacao : contratador
    Solicitacao "1" *-- "1" PrestadorSolicitacao : prestador
    Solicitacao "1" *-- "0..1" RespostaOrcamento : resposta
    PrestadorSolicitacao --|> ParteSolicitacao
```

Os tipos `StatusSolicitacao` (`aguardando`, `respondida`, `aceita`, `recusada`, `concluida` e `cancelada`) e `PapelSolicitacao` (`contratador` e `prestador`) são uniões de textos. As demais interfaces da pasta descrevem o resumo do prestador nas listas (`PrestadorResumo`), o recibo (`Recibo`), as notificações (`notificacao.ts`) e os catálogos de cidades, bairros e categorias (`catalogo.ts`).

---

## Padrão MVC e Frameworks

O Workinhoo é construído com dois frameworks: o **Laravel**, na API, e o **Vue.js**, no front-end. O Laravel organiza a aplicação segundo o padrão MVC (Model-View-Controller), e o Vue.js organiza a interface em componentes. Esta página descreve os frameworks e as bibliotecas utilizados, mostra como o padrão MVC aparece no código e o relaciona às categorias de classes usadas na modelagem (BCE).

### Frameworks e bibliotecas

As versões abaixo são as declaradas no `composer.json` da API e no `package.json` do front-end; entre parênteses, a versão instalada quando ela consta do arquivo de bloqueio ou da imagem Docker.

| Camada | Tecnologia | Versão | Uso no Workinhoo |
|---|---|---|---|
| API | Laravel | ^13.0 (13.8.0) | Framework MVC: rotas, controladores, validação, ORM Eloquent, eventos, filas e e-mails |
| API | PHP | ^8.3 (8.4 na imagem Docker) | Linguagem da API |
| API | Laravel Sanctum | ^4.0 | Autenticação da SPA por sessão, com cookie HTTP-only e proteção CSRF |
| API | Scramble | ^0.13 | Documentação OpenAPI gerada a partir das rotas, disponível em `/docs/api` no ambiente local |
| API | Pest | ^4.4 | Testes automatizados |
| API | PostgreSQL | 16 | Banco de dados relacional |
| Front-end | Vue.js | ^3.5 | Framework de interface baseado em componentes reativos |
| Front-end | Vue Router | ^5.0 | Navegação entre as telas da SPA |
| Front-end | Pinia | ^3.0 | Gerenciamento do estado global, como o usuário autenticado |
| Front-end | Axios | ^1.16 | Cliente HTTP usado para chamar a API |
| Front-end | Leaflet | ^1.9 | Mapa em que o prestador marca a sua localização de referência durante o cadastro |
| Front-end | TypeScript e Vite | ~5.9 e ^7.3 | Tipagem estática e ferramenta de build |

### O padrão MVC

O padrão MVC divide a aplicação em três responsabilidades (BEZERRA, 2015):

- **Model (modelo):** os dados e as regras de negócio;
- **View (visão):** a apresentação dos dados ao usuário;
- **Controller (controlador):** o tratamento das ações do usuário, que aciona o modelo e devolve o resultado para a visão.

No Workinhoo, essas responsabilidades estão distribuídas entre as duas aplicações. A API não gera as telas: ela devolve dados em JSON, e as telas são montadas pelo front-end. Por isso, a camada de visão do sistema é a SPA em Vue.js, enquanto o modelo e o controlador ficam na API.

```mermaid
flowchart LR
    U(["Contratador ou Prestador"])
    subgraph V["View"]
        SPA["SPA Vue.js<br/>views e components"]
        JSON["Representação JSON<br/>Http/Resources e respostas"]
        MAIL["Templates Blade<br/>dos e-mails"]
    end
    subgraph C["Controller"]
        ROT["routes/api.php"]
        CTRL["Http/Controllers"]
        REQ["Http/Requests<br/>(validação)"]
        POL["Policies<br/>(autorização)"]
    end
    subgraph M["Model"]
        ACT["Actions, Services e Observers<br/>(regras de negócio)"]
        MOD["Models<br/>(Eloquent)"]
    end
    DB[("PostgreSQL")]
    U -->|"ação na tela"| SPA
    SPA -->|"requisição HTTP"| ROT
    ROT --> CTRL
    CTRL --> REQ
    CTRL --> POL
    CTRL --> ACT
    ACT --> MOD
    MOD --> DB
    CTRL --> JSON
    JSON -->|"resposta HTTP"| SPA
    ACT -.->|"eventos e filas"| MAIL
```

| Camada MVC | Onde está no código | Responsabilidade no Workinhoo |
|---|---|---|
| Model | `app/Models` (Eloquent), `app/Actions`, `app/Services` e `app/Observers` | Os modelos mapeiam as tabelas e os relacionamentos; as ações e os serviços aplicam as regras de negócio, e os observadores reagem às alterações dos modelos para gerar as notificações |
| View | `workinhoo-front/src/views` e `src/components`; na API, `app/Http/Resources` e `resources/views/emails` | As telas exibem os dados e capturam as ações do usuário; na API, a visão é a representação JSON das respostas e o corpo dos e-mails |
| Controller | `routes/api.php`, `app/Http/Controllers`, `app/Http/Requests` e `app/Policies` | As rotas direcionam cada requisição a um método de controlador; os Form Requests ou o próprio controlador validam a entrada; as políticas autorizam o acesso; o controlador aciona o modelo e devolve a resposta |

#### O padrão no código

O fluxo do aceite de um orçamento (UC27) ilustra as três camadas. A rota associa a URL ao método do controlador:

`workinhoo-api/routes/api.php`

```php
Route::middleware('auth:sanctum')->prefix('orcamentos')->group(function () {
    Route::controller(IntegracaoOrcamentoController::class)->group(function () {
        Route::get('/', 'index');
        Route::get('/{solicitacao}', 'show')->whereNumber('solicitacao');
        Route::post('/nova-solicitacao', 'criar');
        Route::post('/nova-resposta', 'responder');
        Route::post('/aceitar/{idSolicitacao}', 'aceitar');
        Route::put('/recusar/{idSolicitacao}', 'recusar');
        Route::put('/cancelar/{idSolicitacao}', 'cancelar');
        Route::post('/finalizar/{idSolicitacao}', 'finalizar');
        Route::get('/redirect/{idSolicitacao}', 'whatsapp');
    });
});
```

O controlador recebe a requisição, consulta a política de acesso para saber se o usuário pode decidir sobre o orçamento (RN14) e confere se ele ainda está aberto (RN15). Em seguida, aciona o modelo: marca o orçamento como aceito e cria o acordo na mesma transação (RN06 e RN16). A resposta é devolvida em JSON pelo `SolicitacaoCompletaResource`.

`workinhoo-api/app/Http/Controllers/Orcamento/IntegracaoOrcamentoController.php`

```php
public function aceitar(int $idSolicitacao)
{
    return new SolicitacaoCompletaResource($this->alterar($idSolicitacao, function ($solicitacao) {
        Gate::authorize('decidir', $solicitacao);
        if ($solicitacao->aceito === true && ! $solicitacao->cancelado_em) {
            return;
        }
        $this->exigeAberta($solicitacao);
        abort_if($solicitacao->valor === null, 422, 'Aguarde a resposta do prestador.');
        $solicitacao->update(['aceito' => true, 'decidido_em' => now()]);
        Acordo::query()->firstOrCreate(['orcamento_id' => $solicitacao->id], ['finalizado' => false]);
    }));
}

private function alterar(int $id, callable $acao): PrestadorOrcamento
{
    return DB::transaction(function () use ($id, $acao) {
        $solicitacao = PrestadorOrcamento::query()->lockForUpdate()->findOrFail($id);
        $acao($solicitacao);

        return $solicitacao->fresh();
    });
}
```

A regra de autorização fica separada do controlador, na política de acesso. O Laravel a encontra pelo nome do modelo e a executa quando o controlador chama `Gate::authorize`:

`workinhoo-api/app/Policies/PrestadorOrcamentoPolicy.php`

```php
public function decidir(Usuario $usuario, PrestadorOrcamento $solicitacao): bool
{
    return $solicitacao->solicitante_id === $usuario->id;
}
```

Por fim, a alteração do modelo aciona o `SolicitacaoObserver`, que pede ao `NotificacoesService` a notificação "orcamento-aceito" para o Prestador. Assim, a notificação não depende de o controlador lembrar de criá-la.

No processo de orçamento, a lógica do caso de uso ficou concentrada no controlador, que grava os modelos diretamente. Nos demais módulos, como busca, avaliações e cadastro, os controladores delegam a regra de negócio a classes de ação (`BuscaPrestadores`, `CriaAvaliacao`, `CriaPrestador`), que fazem parte do modelo no sentido amplo do MVC.

#### MVC e as categorias BCE

O MVC e as categorias fronteira, controle e entidade (BCE), usadas nos [diagramas VCP](https://github.com/quokequack/Workinhoo/wiki/Diagramas-UML#diagramas-de-classes-vcp), separam responsabilidades de forma parecida, mas não são equivalentes. O MVC organiza a implementação da interação com o usuário, enquanto o BCE organiza as classes que realizam cada caso de uso. A principal diferença está nas classes de controle: no BCE, o controle inclui a lógica do caso de uso, que no MVC pertence ao modelo.

| Elemento do código | Camada MVC | Categoria BCE |
|---|---|---|
| Telas e componentes Vue | View | «boundary» |
| Mailables e templates de e-mail | View | «boundary» (fronteira com o serviço de e-mail) |
| Controladores, Form Requests e Policies | Controller | «control» |
| Actions, Services, Observers e Listeners | Model (regras de negócio) | «control» |
| Models Eloquent | Model | «entity» |

### Organização do front-end

O Vue.js organiza a interface em componentes de arquivo único (`.vue`), que reúnem o template da tela, o estado reativo e a lógica, escrita com a Composition API (`<script setup>`). As telas (`views`) são compostas por componentes (`components`); o Vue Router carrega cada tela sob demanda e bloqueia as rotas que exigem sessão; o Pinia guarda o usuário autenticado e os avisos exibidos na tela (`stores/auth.ts` e `stores/avisos.ts`); e o pacote `services` concentra as chamadas à API feitas com o Axios e converte as respostas para os tipos das telas (`adaptadores.ts`). Assim, a separação entre apresentação, estado e acesso a dados também existe no front-end, embora o Vue não siga o MVC de forma estrita.

---

## Referências

BEZERRA, Eduardo. **Princípios de análise e projeto de sistemas com UML**. 3. ed. Rio de Janeiro: Elsevier, 2015. Cap. 11: Arquitetura do sistema.

BEZERRA, Eduardo. **Princípios de análise e projeto de sistemas com UML**. 3. ed. Rio de Janeiro: Elsevier, 2015. Cap. 3: Mecanismos gerais (seção 3.5, Pacotes); Cap. 11: Arquitetura do sistema.

OBJECT MANAGEMENT GROUP. **OMG Unified Modeling Language (OMG UML)**: version 2.5.1. Needham: OMG, 2017. Disponível em: https://www.omg.org/spec/UML/2.5.1. Acesso em: 10 dez. 2026.

BEZERRA, Eduardo. **Princípios de análise e projeto de sistemas com UML**. 3. ed. Rio de Janeiro: Elsevier, 2015. Cap. 8: Modelagem de classes de projeto.

LARAVEL. **Laravel 13.x documentation**. 2026. Disponível em: https://laravel.com/docs/13.x. Acesso em: 10 dez. 2026.

BEZERRA, Eduardo. **Princípios de análise e projeto de sistemas com UML**. 3. ed. Rio de Janeiro: Elsevier, 2015. Cap. 11: Arquitetura do sistema (seção 11.1.3, O padrão MVC e sua relação com a arquitetura lógica).

VUE.JS. **Vue.js guide**. 2026. Disponível em: https://vuejs.org/guide/introduction.html. Acesso em: 10 dez. 2026.

A fonte desta página está em [docs/arquitetura](https://github.com/quokequack/Workinhoo/tree/main/docs/arquitetura) e no [site oficial](https://isaquebraga.github.io/docs-workinhoo/docs/arquitetura). Os diagramas de pacotes também estão disponíveis em [SVG](https://github.com/quokequack/Workinhoo/blob/main/docs/arquitetura/diagrama-de-pacotes.svg), [SVG do pacote app](https://github.com/quokequack/Workinhoo/blob/main/docs/arquitetura/diagrama-de-pacotes-api.svg) e nos arquivos Graphviz (`.dot`) que os geram.
