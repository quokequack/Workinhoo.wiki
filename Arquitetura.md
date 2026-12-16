# Arquitetura

Esta página descreve a arquitetura do Workinhoo, item 3 da AV2 da disciplina Análise e Projeto de Sistemas de Informação. O sistema segue a arquitetura cliente-servidor: o front-end é uma aplicação de página única (SPA) feita com Vue.js, que consome uma API REST feita com Laravel. A API concentra as regras de negócio, a validação dos dados, o acesso ao banco de dados PostgreSQL e o envio de e-mails.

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
| Usar o padrão MVC do Laravel com controladores enxutos | Os controladores apenas recebem a requisição e devolvem a resposta; a lógica de cada caso de uso fica em classes de ação (`Actions`) e serviços (`Services`) |
| Validar a entrada com Form Requests | A validação acontece antes da execução do controlador, e as mensagens de erro ficam junto das regras |
| Notificar por eventos e filas | O registro da solicitação não espera o envio do e-mail: o evento aciona o ouvinte, que coloca a mensagem na fila |
| Manter o vocabulário do domínio em português | Classes, tabelas e rotas usam os termos do negócio (solicitação, orçamento, acordo), o que aproxima o código da especificação |

---

## Diagrama de pacotes

O diagrama de pacotes é um diagrama estrutural da UML que agrupa os elementos do sistema em pacotes e mostra as dependências entre eles. Uma dependência, representada por uma seta tracejada com ponta aberta, indica que os elementos do pacote de origem usam elementos do pacote de destino, de modo que uma mudança no destino pode exigir mudanças na origem (BEZERRA, 2015).

No Workinhoo, os pacotes correspondem às pastas do código: no front-end, às pastas de `src/`; na API, aos namespaces de `app/` e às demais pastas do projeto Laravel. As dependências foram extraídas das declarações `use` (PHP) e `import` (TypeScript) da branch `main` da API e da versão do front-end reorganizada nos PRs [#10](https://github.com/quokequack/workinhoo-front/pull/10) e [#11](https://github.com/quokequack/workinhoo-front/pull/11), em 13/12/2026, e das referências aos templates de e-mail feitas pelas classes do pacote `Mail`.

O modelo é apresentado em dois diagramas: a visão geral do sistema e o detalhamento do pacote `app` da API, onde está a maior parte das classes. Clique em um diagrama para abri-lo em tamanho original.

### Visão geral do sistema

[![Diagrama de pacotes do Workinhoo: pacotes do front-end e da API, com a dependência HTTP/JSON entre services e routes e as dependências para Vue.js, Axios e Laravel](https://raw.githubusercontent.com/quokequack/Workinhoo/main/docs/arquitetura/diagrama-de-pacotes.png)](https://github.com/quokequack/Workinhoo/blob/main/docs/arquitetura/diagrama-de-pacotes.svg)

O sistema é formado por dois pacotes principais, que correspondem aos submódulos do repositório. O front-end (`workinhoo-front`) depende da API (`workinhoo-api`) apenas por meio do pacote `services`, que concentra as chamadas HTTP; nenhuma tela acessa a API diretamente. Os pacotes externos com o estereótipo «framework» ou «biblioteca» representam as dependências de terceiros, descritas em [Padrão MVC e frameworks](#padrão-mvc-e-frameworks).

| Pacote | Conteúdo | Responsabilidade |
|---|---|---|
| `router` | `index.ts` | Define as rotas da SPA (Vue Router), carrega as telas sob demanda e protege as rotas que exigem sessão |
| `views` | 15 telas, como `PaginaInicialView`, `PrestadorView` e `InicioContratadorView` | Páginas da aplicação, compostas pelos componentes |
| `components` | 48 componentes, como `PerfilCabecalho` e `ModalSolicitarOrcamento` | Partes reutilizáveis das telas, incluindo os modais |
| `composables` | `useRecuperacaoSenha.ts` e `useRevelarAoRolar.ts` | Lógica reutilizável escrita com a Composition API do Vue |
| `stores` | `auth.ts` | Estado global com Pinia, como o usuário autenticado |
| `services` | `api.ts`, `autenticacao.ts`, `catalogo.ts` e `recuperacaoSenha.ts` | Comunicação com a API por meio do Axios |
| `types` | `prestador.ts`, `solicitacao.ts` e `usuario.ts` | Interfaces TypeScript dos dados exibidos nas telas |
| `mocks` | `inicioContratador.ts`, `inicioPrestador.ts` e `prestador.ts` | Dados fictícios das telas que ainda não consomem a API |
| `utils` | `estrelas.ts` | Funções auxiliares, como a escolha do ícone de estrela pela nota |
| `assets` | Imagens (WebP), ícones (SVG) e estilos | Recursos estáticos |
| `routes` | `api.php`, `auth.php` e `web.php` | Associação entre as rotas HTTP e os métodos dos controladores |
| `app` | 101 classes PHP | Código da aplicação, detalhado no próximo diagrama |
| `database` | Migrations, seeders e factories | Estrutura e carga inicial do banco de dados |
| `resources` | Templates Blade | Corpo dos e-mails enviados pelo sistema |
| `tests` | Testes de funcionalidade e de integração (Pest) | Verificação automatizada das rotas e das ações |

### Pacote app da API

[![Diagrama de pacotes do pacote app da API do Workinhoo, com o pacote Http contendo Controllers, Requests e Resources e as dependências entre Actions, Services, DTO, Models, Events, Listeners, Mail e os demais pacotes](https://raw.githubusercontent.com/quokequack/Workinhoo/main/docs/arquitetura/diagrama-de-pacotes-api.png)](https://github.com/quokequack/Workinhoo/blob/main/docs/arquitetura/diagrama-de-pacotes-api.svg)

| Pacote | Classes | Responsabilidade | Exemplos |
|---|---|---|---|
| `Http\Controllers` | 11 | Receber as requisições HTTP e devolver as respostas em JSON | `SolicitacaoOrcamentoController`, `PortfolioController`, `AuthController` |
| `Http\Requests` | 11 | Validar os dados de entrada antes da execução do controlador | `SolicitacaoOrcamentoRequest`, `RespostaOrcamentoRequest`, `LoginRequest` |
| `Http\Resources` | 5 | Converter modelos na representação JSON devolvida ao front-end | `PortfolioResource`, `UsuarioAutenticadoResource` |
| `Actions` | 24 | Executar uma operação de caso de uso por classe | `CriaSolicitacao`, `AceitaOrcamento`, `CriaPrestador` |
| `Services` | 4 | Coordenar operações compostas e integrações externas | `OrcamentoService`, `TokenService`, `IbgeClient` |
| `DTO` | 9 | Transportar dados entre as camadas | `SolicitacaoOrcamentoDTO`, `NovoPrestadorDTO` |
| `Models` | 14 | Representar as entidades persistentes (Eloquent) | `Usuario`, `Prestador`, `PrestadorOrcamento`, `Acordo` |
| `Events` | 4 | Representar fatos do domínio que geram notificações | `NovaSolicitacaoOrcamentoEvent` |
| `Listeners` | 4 | Reagir aos eventos e colocar os e-mails na fila | `NovaSolicitacaoOrcamentoListener` |
| `Mail` | 4 | Montar as mensagens de e-mail | `NovaSolicitacaoOrcamentoMailable` |
| `Policies` | 1 | Regras de autorização sobre os modelos | `PortfolioPolicy` |
| `Providers` | 2 | Registrar eventos, ouvintes e políticas na inicialização | `AppServiceProvider`, `EventServiceProvider` |
| `Exceptions` | 3 | Exceções da aplicação | `SolicitacaoNaoEncontradaException` |
| `Support` | 3 | Utilitários e objetos de valor | `UUID`, `Arquivo`, `GeraSlug` |
| `Console` | 2 | Comandos Artisan para a carga de cidades e bairros | `CargaCidades`, `CargaBairros` |

### Dependências entre os pacotes

| Pacote | Depende de | Exemplo da dependência |
|---|---|---|
| `services` (front) | `routes` (API) | `autenticacao.ts` e `catalogo.ts` usam a instância do Axios de `api.ts` para enviar as requisições HTTP com JSON |
| `routes` | `Http\Controllers` | `api.php` associa `POST /api/orcamentos/nova-solicitacao` a `SolicitacaoOrcamentoController@novaSolicitacao` |
| `Http\Controllers` | `Http\Requests`, `Http\Resources`, `Actions`, `Services`, `DTO`, `Events`, `Exceptions`, `Models` | `SolicitacaoOrcamentoController` recebe `SolicitacaoOrcamentoRequest`, monta o `SolicitacaoOrcamentoDTO` e chama `CriaSolicitacao` |
| `Http\Resources` | `Models` | `PortfolioResource` converte o modelo `Portfolio` |
| `Actions` | `DTO`, `Models`, `Services`, `Exceptions`, `Support` | `CriaSolicitacao` recebe o DTO e grava `PrestadorOrcamento` |
| `Services` | `Actions`, `Models`, `Exceptions` | `OrcamentoService` coordena `AceitaOrcamento` e `CriaAcordo` |
| `DTO` | `Http\Requests` | `SolicitacaoOrcamentoDTO::fromRequest` lê os dados validados do Form Request |
| `Listeners` | `Events`, `Mail` | `NovaSolicitacaoOrcamentoListener` trata o evento e cria o `NovaSolicitacaoOrcamentoMailable` |
| `Mail` | `resources` | O e-mail de nova solicitação usa o template `emails.nova_solicitacao_orcamento` |
| `Providers` | `Events`, `Listeners`, `Models`, `Policies` | `EventServiceProvider` associa os eventos aos ouvintes |
| `Policies` | `Models` | `PortfolioPolicy` autoriza operações sobre `Portfolio` |
| `Models` | `Support` | Os modelos geram o `uuid` com o objeto de valor `UUID` |
| `Console` | `Actions` | `CargaCidades` executa `ImportaCidades` |
| `database` | `Models`, `Support` | Seeders e factories criam registros dos modelos |

### Observações de projeto

- Há uma dependência cíclica entre os pacotes `Actions` e `Services`: `ImportaCidades` (Actions) usa o `IbgeClient` (Services), enquanto `OrcamentoService`, `TokenService` e `AlterarSenhaService` (Services) usam classes de Actions. Não há ciclo entre classes, mas mover o `IbgeClient`, que é um cliente de API externa, para um pacote próprio eliminaria o ciclo entre os pacotes.
- O pacote `DTO` depende de `Http\Requests` porque os métodos `fromRequest` recebem o Form Request. Isso acopla os DTOs à camada HTTP; a dependência inversa (o controlador entregar ao DTO apenas um array validado) tornaria os DTOs reutilizáveis em comandos de console e testes.
- No front-end, todas as chamadas à API passam pelo pacote `services`, o que centraliza a configuração do Axios (cookies de sessão e token CSRF) em um único ponto.
- Os pacotes do front-end não têm dependências cíclicas: o tipo do usuário autenticado fica em `types`, e não em `stores`, para que `services` não dependa de `stores`.

---

## Classes e interfaces

Esta seção apresenta as classes e as interfaces que estruturam o Workinhoo. Na API, as classes da aplicação estendem classes do Laravel e implementam contratos (interfaces) do framework e do pacote `tymon/jwt-auth`; a aplicação não declara interfaces próprias, e as dependências entre as suas classes são resolvidas pelo contêiner de serviços do Laravel, que injeta as instâncias pelos construtores. No front-end, as interfaces TypeScript definem o formato dos dados manipulados pelas telas.

Os diagramas foram construídos a partir do código da branch `main` da API e da versão do front-end reorganizada nos PRs [#10](https://github.com/quokequack/workinhoo-front/pull/10) e [#11](https://github.com/quokequack/workinhoo-front/pull/11), em 13/12/2026. A organização das classes em pacotes está no [diagrama de pacotes](#diagrama-de-pacotes).

### Hierarquias e contratos da API

O diagrama mostra, à esquerda, as interfaces; no centro, as classes do framework (estereótipo «Laravel») e a classe abstrata `Controller` da aplicação; à direita, exemplos de classes do Workinhoo que as especializam. A seta contínua com triângulo vazado representa a generalização (herança), e a seta tracejada com triângulo vazado, a realização de uma interface.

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
    SolicitacaoOrcamentoController --|> Controller
    PortfolioController --|> Controller
    SolicitacaoOrcamentoRequest --|> FormRequest
    RespostaOrcamentoRequest --|> FormRequest
    PortfolioResource --|> JsonResource
    NovaSolicitacaoOrcamentoMailable --|> Mailable
    RespostaSolicitacaoOrcamentoMailable --|> Mailable
    PrestadorOrcamento --|> Model
    Acordo --|> Model
    Prestador --|> Model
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

O módulo de orçamento implementa os casos de uso principais (UC25, UC26, UC27 e UC29). O primeiro diagrama mostra o controlador, o serviço, as ações e as entidades. As associações com navegabilidade indicam as dependências injetadas pelo construtor, e as dependências tracejadas indicam o uso de uma classe dentro de um método.

```mermaid
classDiagram
    direction TB
    class SolicitacaoOrcamentoController {
        -criaSolicitacao: CriaSolicitacao
        -respondeSolicitacao: RespondeSolicitacao
        -service: OrcamentoService
        -exibeAcordosPorUsuario: ExibeAcordosPorUsuario
        +novaSolicitacao(request) JsonResponse
        +novaResposta(request) JsonResponse
        +aceitaOrcamento(idSolicitacao) JsonResponse
        +recusaOrcamento(idSolicitacao) JsonResponse
        +acordosPorUsuario(idUsuario) JsonResponse
        +redirecionaWhatsapp(idSolicitacao) RedirectResponse
    }
    class OrcamentoService {
        -criaAcordoAction: CriaAcordo
        -aceitaOrcamentoAction: AceitaOrcamento
        -recusaOrcamentoAction: RecusaOrcamento
        +aceitaOrcamento(idSolicitacao) Acordo
        +recusaOrcamento(idSolicitacao) PrestadorOrcamento
        +redirecionaWhatsapp(idSolicitacao) string
        -formatoInternacionalCelular(celular) string
    }
    class CriaSolicitacao {
        +executa(dto) PrestadorOrcamento
    }
    class RespondeSolicitacao {
        +executa(dto) PrestadorOrcamento
    }
    class ExibeAcordosPorUsuario {
        +executa(idUsuario) Collection
    }
    class AceitaOrcamento {
        +executa(solicitacao) PrestadorOrcamento
    }
    class RecusaOrcamento {
        +executa(solicitacao) PrestadorOrcamento
    }
    class CriaAcordo {
        +executa(solicitacao) Acordo
    }
    class PrestadorOrcamento {
        descricao: string
        valor: decimal
        observacao_prestador: string
        aceito: bool
        +solicitante() Usuario
        +usuarioPrestador() Usuario
        +porId(id)$ PrestadorOrcamento
    }
    class Acordo {
        finalizado: bool
        +orcamento() PrestadorOrcamento
    }
    class Recibo {
        data_servico: date
        +acordo() Acordo
    }
    SolicitacaoOrcamentoController --> CriaSolicitacao
    SolicitacaoOrcamentoController --> RespondeSolicitacao
    SolicitacaoOrcamentoController --> ExibeAcordosPorUsuario
    SolicitacaoOrcamentoController --> OrcamentoService
    OrcamentoService --> AceitaOrcamento
    OrcamentoService --> RecusaOrcamento
    OrcamentoService --> CriaAcordo
    CriaSolicitacao ..> PrestadorOrcamento : «create»
    RespondeSolicitacao ..> PrestadorOrcamento
    ExibeAcordosPorUsuario ..> PrestadorOrcamento
    AceitaOrcamento ..> PrestadorOrcamento
    RecusaOrcamento ..> PrestadorOrcamento
    CriaAcordo ..> Acordo : «create»
    Acordo "0..1" --> "1" PrestadorOrcamento : orcamento
    Recibo "0..1" --> "1" Acordo : acordo
```

O segundo diagrama mostra as classes de apoio do módulo: os DTOs, criados a partir das requisições validadas; os eventos, disparados pelo controlador; os ouvintes, que tratam os eventos; e os e-mails, criados pelos ouvintes.

```mermaid
classDiagram
    direction LR
    class SolicitacaoOrcamentoController
    class SolicitacaoOrcamentoDTO {
        -solicitante_id: int
        -prestador_id: int
        -especialidade_id: int
        -descricao: string
        -valor: float
        -observacao_prestador: string
        -aceito: bool
        +fromRequest(request)$ SolicitacaoOrcamentoDTO
        +toArray() array
    }
    class RespostaOrcamentoDTO {
        +solicitacao_id: int
        -valor: float
        -observacao_prestador: string
        +fromRequest(request)$ RespostaOrcamentoDTO
        +toArray() array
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
    SolicitacaoOrcamentoController ..> SolicitacaoOrcamentoDTO : «create»
    SolicitacaoOrcamentoController ..> RespostaOrcamentoDTO : «create»
    SolicitacaoOrcamentoController ..> NovaSolicitacaoOrcamentoEvent : dispara
    SolicitacaoOrcamentoController ..> RespostaSolicitacaoOrcamentoEvent : dispara
    NovaSolicitacaoOrcamentoListener ..> NovaSolicitacaoOrcamentoEvent : trata
    RespostaSolicitacaoOrcamentoListener ..> RespostaSolicitacaoOrcamentoEvent : trata
    NovaSolicitacaoOrcamentoListener ..> NovaSolicitacaoOrcamentoMailable : «create»
    RespostaSolicitacaoOrcamentoListener ..> RespostaSolicitacaoOrcamentoMailable : «create»
```

### Inventário das classes da API

| Pacote | Superclasse ou contrato | Classes |
|---|---|---|
| `Http\Controllers` | `Controller` (abstrata, da aplicação) | `SolicitacaoOrcamentoController`, `PortfolioController`, `SignupController`, `AuthController`, `AlterarSenhaController`, `RecuperacaoSenhaController`, `VerificacaoEmailController` |
| `Http\Controllers` | Nenhuma | `BairroController`, `CidadeController`, `EspecialidadeController` |
| `Http\Requests` | `FormRequest` | 11 classes, como `SolicitacaoOrcamentoRequest`, `RespostaOrcamentoRequest`, `AcordoRequest`, `LoginRequest` e `SignupRequest` |
| `Http\Resources` | `JsonResource` | `PortfolioResource`, `UsuarioAutenticadoResource`, `ListaBairroResource`, `ListaCidadeResource`, `ListaEspecialidadeResource` |
| `Models` | `Model` | 13 modelos, como `Prestador`, `PrestadorOrcamento`, `Acordo`, `Recibo`, `Especialidade`, `Bairro` e `Cidade` |
| `Models` | `User` e `JWTSubject` | `Usuario` |
| `Mail` | `Mailable` | `NovaSolicitacaoOrcamentoMailable`, `RespostaSolicitacaoOrcamentoMailable`, `RecuperarSenhaMailable`, `VerificarEmailMailable` |
| `Exceptions` | `Exception` (PHP) | `SolicitacaoNaoEncontradaException`, `TokenInvalidoException`, `UsuarioNaoEncontradoException` |
| `Console` | `Command` | `CargaCidades`, `CargaBairros` |
| `Providers` | `ServiceProvider` | `AppServiceProvider`, `EventServiceProvider` |
| `Actions`, `Services`, `DTO`, `Events`, `Listeners`, `Policies` e `Support` | Nenhuma (classes simples) | 49 classes, como `CriaSolicitacao`, `OrcamentoService`, `SolicitacaoOrcamentoDTO`, `NovaSolicitacaoOrcamentoListener` e `UUID` |

### Interfaces TypeScript do front-end

No front-end, as interfaces TypeScript do arquivo `src/types/prestador.ts` descrevem os dados de um prestador exibidos no perfil, e a interface `AuthUser`, em `src/types/usuario.ts`, descreve o usuário autenticado devolvido por `GET /api/auth/me`. A composição indica que as especialidades, os itens de portfólio e as avaliações fazem parte do objeto `Prestador`.

```mermaid
classDiagram
    direction LR
    class Prestador {
        <<interface>>
        id: number
        nome: string
        roles: string[]
        nota: number
        totalAvaliacoes: number
        instagram: string
        fotoPerfil: string
        bio: string
        area: AreaAtendida
        especialidades: Especialidade[]
        portfolio: PortfolioItem[]
        avaliacoes: Avaliacao[]
    }
    class AreaAtendida {
        <<interface>>
        cidade: string
        estado: string
        bairros: string[]
    }
    class Especialidade {
        <<interface>>
        id: number
        nome: string
        servicos: string[]
        precoBase: number
    }
    class PortfolioItem {
        <<interface>>
        id: number | string
        imagemUrl: string
        alt: string
        titulo: string
        descricao: string
        data: string
        categorias: string[]
    }
    class Avaliacao {
        <<interface>>
        id: number
        nota: number
        texto: string
        autor: string
        avatarUrl: string
        data: string
    }
    class BarraRating {
        <<interface>>
        nota: number
        count: number
        percentual: number
    }
    class AuthUser {
        <<interface>>
        uuid: string
        nome: string
        email: string
        is_prestador: boolean
    }
    Prestador "1" *-- "1" AreaAtendida : area
    Prestador "1" *-- "*" Especialidade : especialidades
    Prestador "1" *-- "*" PortfolioItem : portfolio
    Prestador "1" *-- "*" Avaliacao : avaliacoes
```

A interface `BarraRating` descreve cada barra do resumo de notas da aba de avaliações. A interface `Solicitacao`, em `src/types/solicitacao.ts` (PR [#10](https://github.com/quokequack/workinhoo-front/pull/10)), descreve cada item da lista de solicitações recebidas pelo Prestador.

---

## Padrão MVC e frameworks

O Workinhoo é construído com dois frameworks: o **Laravel**, na API, e o **Vue.js**, no front-end. O Laravel organiza a aplicação segundo o padrão MVC (Model-View-Controller), e o Vue.js organiza a interface em componentes. Esta seção descreve os frameworks e as bibliotecas utilizados, mostra como o padrão MVC aparece no código e o relaciona às categorias de classes usadas na modelagem (BCE).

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
    end
    subgraph M["Model"]
        ACT["Actions e Services<br/>(regras de negócio)"]
        MOD["Models<br/>(Eloquent)"]
    end
    DB[("PostgreSQL")]
    U -->|"ação na tela"| SPA
    SPA -->|"requisição HTTP"| ROT
    ROT --> CTRL
    CTRL --> REQ
    CTRL --> ACT
    ACT --> MOD
    MOD --> DB
    CTRL --> JSON
    JSON -->|"resposta HTTP"| SPA
    ACT -.->|"eventos e filas"| MAIL
```

| Camada MVC | Onde está no código | Responsabilidade no Workinhoo |
|---|---|---|
| Model | `app/Models` (Eloquent), `app/Actions` e `app/Services` | Os modelos mapeiam as tabelas e os relacionamentos; as ações e os serviços aplicam as regras de negócio, como criar o acordo na mesma transação do aceite |
| View | `workinhoo-front/src/views` e `src/components`; na API, `app/Http/Resources` e `resources/views/emails` | As telas exibem os dados e capturam as ações do usuário; na API, a visão é a representação JSON das respostas e o corpo dos e-mails |
| Controller | `routes/api.php`, `app/Http/Controllers` e `app/Http/Requests` | As rotas direcionam cada requisição a um método de controlador; os Form Requests validam a entrada; o controlador aciona as ações e devolve a resposta |

#### O padrão no código

O fluxo do aceite de um orçamento (UC27) ilustra as três camadas. A rota associa a URL ao método do controlador:

```php title="workinhoo-api/routes/api.php"
Route::prefix('orcamentos')->group(function () {
    Route::controller(SolicitacaoOrcamentoController::class)->group(function () {
        Route::post('/nova-solicitacao', 'novaSolicitacao');
        Route::post('/nova-resposta', 'novaResposta');
        Route::post('/aceitar/{idSolicitacao}', 'aceitaOrcamento');
        Route::put('/recusar/{idSolicitacao}', 'recusaOrcamento');
        Route::get('/redirect/{idSolicitacao}', 'redirecionaWhatsapp');
    });
});
```

O controlador não contém regras de negócio: ele delega a operação ao serviço e devolve a resposta em JSON.

```php title="workinhoo-api/app/Http/Controllers/Orcamento/SolicitacaoOrcamentoController.php"
public function aceitaOrcamento(int $idSolicitacao): JsonResponse
{
    try {
        $this->service->aceitaOrcamento($idSolicitacao);

        return $this->sucesso('Acordo criado!');
    } catch (\Exception $e) {
        Log::error($e->getMessage());

        return response()->json($e->getMessage(), Response::HTTP_INTERNAL_SERVER_ERROR);
    }
}
```

A regra de negócio fica no modelo, no sentido amplo do MVC: o serviço localiza o orçamento e executa, na mesma transação, as ações que o marcam como aceito e criam o acordo (RN06).

```php title="workinhoo-api/app/Services/OrcamentoService.php"
public function aceitaOrcamento(int $idSolicitacao): Acordo
{
    $solicitacao = PrestadorOrcamento::porId($idSolicitacao);

    if (! $solicitacao) {
        throw SolicitacaoNaoEncontradaException::exception();
    }

    return DB::transaction(function () use ($solicitacao) {
        $this->aceitaOrcamentoAction->executa($solicitacao);

        return $this->criaAcordoAction->executa($solicitacao);
    });
}
```

#### MVC e as categorias BCE

O MVC e as categorias fronteira, controle e entidade (BCE), usadas nos [diagramas VCP](https://github.com/quokequack/Workinhoo/wiki/Diagramas-UML#diagramas-de-classes-vcp), separam responsabilidades de forma parecida, mas não são equivalentes. O MVC organiza a implementação da interação com o usuário, enquanto o BCE organiza as classes que realizam cada caso de uso. A principal diferença está nas classes de controle: no BCE, o controle inclui a lógica do caso de uso, que no MVC pertence ao modelo.

| Elemento do código | Camada MVC | Categoria BCE |
|---|---|---|
| Telas e componentes Vue | View | «boundary» |
| Mailables e templates de e-mail | View | «boundary» (fronteira com o serviço de e-mail) |
| Controladores e Form Requests | Controller | «control» |
| Actions, Services e Listeners | Model (regras de negócio) | «control» |
| Models Eloquent | Model | «entity» |

### Organização do front-end

O Vue.js organiza a interface em componentes de arquivo único (`.vue`), que reúnem o template da tela, o estado reativo e a lógica, escrita com a Composition API (`<script setup>`). As telas (`views`) são compostas por componentes (`components`); o Vue Router carrega cada tela sob demanda e bloqueia as rotas que exigem sessão; o Pinia guarda o usuário autenticado (`stores/auth.ts`); e o pacote `services` concentra as chamadas à API feitas com o Axios. Assim, a separação entre apresentação, estado e acesso a dados também existe no front-end, embora o Vue não siga o MVC de forma estrita.

---

## Referências

BEZERRA, Eduardo. **Princípios de análise e projeto de sistemas com UML**. 3. ed. Rio de Janeiro: Elsevier, 2015. Cap. 11: Arquitetura do sistema.

A fonte desta página está em [docs/arquitetura](https://github.com/quokequack/Workinhoo/tree/main/docs/arquitetura) e no [site oficial](https://isaquebraga.github.io/docs-workinhoo/docs/arquitetura). Os diagramas de pacotes também estão disponíveis em [PNG](https://github.com/quokequack/Workinhoo/blob/main/docs/arquitetura/diagrama-de-pacotes.png) e em [PNG do pacote app](https://github.com/quokequack/Workinhoo/blob/main/docs/arquitetura/diagrama-de-pacotes-api.png).
