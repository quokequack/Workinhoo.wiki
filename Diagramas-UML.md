# Diagramas UML

Esta página reúne os diagramas UML da especificação do Workinhoo, entregue na AV2 da disciplina Análise e Projeto de Sistemas de Informação (APSI). Os diagramas modelam o processo de orçamento, que concentra os casos de uso principais do sistema: UC25 (Solicitar orçamento), UC26 (Responder orçamento), UC27 (Aceitar orçamento) e UC29 (Recusar orçamento), detalhados na página de [casos de uso](https://github.com/quokequack/Workinhoo/wiki/Detalhamento-dos-Casos-de-Uso).

| Diagrama | Categoria UML | O que representa |
|---|---|---|
| [Diagrama de atividades](https://github.com/quokequack/Workinhoo/wiki/Diagrama-de-Atividades) | Comportamental | O processo de contratação de serviço, da busca do prestador à avaliação mútua |
| [Diagramas de classes VCP](#diagramas-de-classes-vcp) | Estrutural | As classes de fronteira, de controle e de entidade que participam de cada caso de uso principal |
| [Diagramas de sequência](#diagramas-de-sequência) | Interação | A troca de mensagens entre os objetos de cada caso de uso, ordenada no tempo |
| [Diagramas de comunicação](#diagramas-de-comunicação) | Interação | As mesmas trocas de mensagens, organizadas pelos vínculos entre os objetos |

Os diagramas VCP, de sequência e de comunicação compõem a realização dos casos de uso principais: a VCP mostra quais classes participam de cada caso de uso, e os diagramas de interação mostram como os objetos dessas classes colaboram para executar o fluxo descrito. Os diagramas de sequência e de comunicação de um mesmo caso de uso são equivalentes, pois apresentam as mesmas mensagens sob duas perspectivas (BEZERRA, 2015).

## Como os diagramas foram construídos

Cada realização partiu da descrição do caso de uso (fluxo principal, fluxos alternativos, fluxos de exceção e regras de negócio) e foi conferida com o código da API (`workinhoo-api`) e do front-end (`workinhoo-front`). Assim, os nomes de classes e operações correspondem aos do código; os elementos que o caso de uso exige, mas que ainda não foram implementados, aparecem identificados como planejados, com a issue correspondente.

Os diagramas VCP, de sequência e de comunicação foram escritos em Mermaid, linguagem textual que o GitHub e o site de documentação convertem em imagem. Com isso, a fonte dos diagramas fica versionada junto com o restante da documentação e pode ser revisada em pull requests. O diagrama de atividades foi produzido como imagem (SVG, PNG e arquivo editável do diagrams.net), pois exige partições (raias), que o Mermaid não oferece.

## Categorias de classes (BCE)

As classes participantes foram categorizadas segundo o modelo fronteira, controle e entidade (BCE, do inglês *boundary*, *control* e *entity*), adotado por Bezerra (2015) na modelagem de classes de análise e apresentado em aula (OLIVEIRA, 2026).

| Estereótipo | Categoria | Responsabilidade | Exemplos no Workinhoo |
|---|---|---|---|
| «boundary» | Fronteira | Comunicar o sistema com os atores: telas usadas pelas pessoas e interfaces com sistemas externos | `ModalSolicitarOrcamento` (tela do Contratador), `NovaSolicitacaoOrcamentoMailable` (e-mail enviado pelo serviço de e-mail) |
| «control» | Controle | Coordenar a realização de um caso de uso: receber as requisições, validar os dados, aplicar as regras e acionar as entidades | `SolicitacaoOrcamentoController`, `SolicitacaoOrcamentoRequest`, `CriaSolicitacao`, `OrcamentoService` |
| «entity» | Entidade | Manter as informações persistentes do domínio | `PrestadorOrcamento`, `Acordo`, `Usuario`, `Prestador` |

As interações respeitam as regras de comunicação entre essas categorias:

1. atores se comunicam apenas com objetos de fronteira;
2. objetos de fronteira se comunicam apenas com atores e com controladores;
3. objetos de entidade recebem mensagens apenas de controladores;
4. controladores se comunicam com fronteiras, com entidades e com outros controladores, mas não com atores.

### Correspondência com o código

No Workinhoo, um único controlador HTTP, `SolicitacaoOrcamentoController`, recebe todas as requisições do processo de orçamento. A lógica de cada caso de uso fica nas classes do pacote `Actions` (uma por operação, como `CriaSolicitacao` e `AceitaOrcamento`) e no `OrcamentoService`, que coordena as operações compostas. A validação da entrada fica nas classes `FormRequest`, e o envio de e-mails, nos ouvintes de eventos (`Listeners`). Todas essas classes foram categorizadas como «control».

As telas do front-end (componentes Vue) e as mensagens de e-mail (`Mailables`) são as fronteiras com os atores, e os modelos Eloquent são as entidades. As classes de apoio que não pertencem a nenhuma das três categorias, como os DTOs (`SolicitacaoOrcamentoDTO` e `RespostaOrcamentoDTO`) e os eventos (`NovaSolicitacaoOrcamentoEvent` e `RespostaSolicitacaoOrcamentoEvent`), aparecem como argumentos das mensagens, e não como classes participantes.

## Convenções de notação

| Elemento | Convenção adotada |
|---|---|
| Objetos | Representados como instâncias anônimas, no formato `:Classe` |
| Mensagem síncrona | Seta contínua com ponta cheia; o emissor aguarda o término da operação |
| Mensagem assíncrona | Seta contínua com ponta aberta; usada para as saídas exibidas ao ator e para o envio de e-mails pela fila |
| Retorno | Seta tracejada; informa o valor devolvido ou a resposta HTTP |
| Nome das mensagens | Entre objetos do sistema, é o nome da operação no código. Entre ator e fronteira, descreve a ação na tela, como `informarDados` e `enviar` |
| Fragmentos combinados | `alt` para alternativas com condição de guarda, `break` para a desistência do ator (fluxo alternativo) e `critical` para a transação do banco de dados |
| Uso de interação (`ref`) | Nota que atravessa as linhas de vida com a palavra `ref`, usada para trechos detalhados em outra interação |
| Elementos planejados | Notas que indicam o que ainda não foi implementado e, quando houver, a issue correspondente |

---

## Diagramas de classes VCP

A Visão de Classes Participantes (VCP) de um caso de uso é o diagrama de classes que reúne as classes de fronteira, de controle e de entidade envolvidas na realização desse caso de uso, com as associações que permitem a troca de mensagens entre os seus objetos (BEZERRA, 2015). Esta página apresenta a VCP dos quatro casos de uso principais do Workinhoo.

As operações exibidas são as que aparecem nos [diagramas de sequência](#diagramas-de-sequência) e nos [diagramas de comunicação](#diagramas-de-comunicação), com os nomes usados no código. As associações entre entidades trazem a multiplicidade definida pelas chaves estrangeiras do banco de dados. As categorias BCE e as regras de comunicação entre elas estão descritas no início desta página.

### VCP da UC25: Solicitar orçamento

O Contratador preenche a solicitação na tela `ModalSolicitarOrcamento`. O controlador valida a requisição com `SolicitacaoOrcamentoRequest`, registra a solicitação por meio de `CriaSolicitacao` e dispara o evento de nova solicitação, tratado por `NovaSolicitacaoOrcamentoListener`, que coloca na fila o e-mail `NovaSolicitacaoOrcamentoMailable` destinado ao Prestador.

```mermaid
classDiagram
    direction TB
    class ModalSolicitarOrcamento {
        <<boundary>>
        servicoSelecionado: string
        bairroSelecionado: string
        cidadeSelecionada: string
        descricao: string
        horarios: string[]
        +enviar() void
    }
    class SolicitacaoOrcamentoController {
        <<control>>
        +novaSolicitacao(request) JsonResponse
        -enviaEmailPrestador(solicitacao) void
    }
    class SolicitacaoOrcamentoRequest {
        <<control>>
        +authorize() bool
        +rules() array
        +messages() array
    }
    class CriaSolicitacao {
        <<control>>
        +executa(dto) PrestadorOrcamento
    }
    class NovaSolicitacaoOrcamentoListener {
        <<control>>
        +handle(evento) void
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
        valor: decimal
        observacao_prestador: string
        aceito: bool
        +solicitante() Usuario
        +usuarioPrestador() Usuario
        +porId(id)$ PrestadorOrcamento
    }
    class Usuario {
        <<entity>>
        nome: string
        email: string
        contato: string
    }
    class Prestador {
        <<entity>>
        descricao: string
        atende_cidade_toda: bool
    }
    class Especialidade {
        <<entity>>
        nome: string
    }
    ModalSolicitarOrcamento -- SolicitacaoOrcamentoController
    SolicitacaoOrcamentoController -- SolicitacaoOrcamentoRequest
    SolicitacaoOrcamentoController -- CriaSolicitacao
    SolicitacaoOrcamentoController -- NovaSolicitacaoOrcamentoListener
    NovaSolicitacaoOrcamentoListener -- NovaSolicitacaoOrcamentoMailable
    CriaSolicitacao -- PrestadorOrcamento
    SolicitacaoOrcamentoController -- PrestadorOrcamento
    PrestadorOrcamento "*" -- "1" Usuario : solicitante
    PrestadorOrcamento "*" -- "1" Prestador : destinatário
    PrestadorOrcamento "*" -- "1" Especialidade : serviço
    Prestador "0..1" -- "1" Usuario : perfil de
    Prestador "*" -- "*" Especialidade : oferece
```

Leitura do diagrama:

- a solicitação (`PrestadorOrcamento`) pertence a um único solicitante (`Usuario`), é destinada a um único `Prestador` e se refere a uma única `Especialidade`, que o prestador deve oferecer (RN12);
- um `Usuario` pode ter no máximo um perfil de `Prestador`, e cada prestador oferece várias especialidades;
- `NovaSolicitacaoOrcamentoMailable` é uma fronteira porque representa a comunicação com um ator externo, o serviço de e-mail.

### VCP da UC26: Responder orçamento

O Prestador encontra a solicitação na lista de solicitações recebidas (`SecaoSolicitacoesRecebidas`, na `InicioPrestadorView`) e informa o valor e as observações em `ModalResponderSolicitacao`. O controlador valida a resposta com `RespostaOrcamentoRequest`, que exige um valor numérico maior que zero (RN05), e a registra por meio de `RespondeSolicitacao`. O e-mail para o Contratador é montado em `RespostaSolicitacaoOrcamentoMailable`.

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
        valorEmCentavos: number
        observacoes: string
        +enviar() void
    }
    class SolicitacaoOrcamentoController {
        <<control>>
        +novaResposta(request) JsonResponse
        -enviaEmailSolicitante(solicitacao) void
    }
    class RespostaOrcamentoRequest {
        <<control>>
        +authorize() bool
        +rules() array
        +messages() array
    }
    class RespondeSolicitacao {
        <<control>>
        +executa(dto) PrestadorOrcamento
    }
    class RespostaSolicitacaoOrcamentoListener {
        <<control>>
        +handle(evento) void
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
        aceito: bool
        +solicitante() Usuario
        +usuarioPrestador() Usuario
        +porId(id)$ PrestadorOrcamento
    }
    class Usuario {
        <<entity>>
        nome: string
        email: string
    }
    class Prestador {
        <<entity>>
        descricao: string
        +solicitacoesOrcamento() PrestadorOrcamento[]
    }
    SecaoSolicitacoesRecebidas -- SolicitacaoOrcamentoController
    ModalResponderSolicitacao -- SolicitacaoOrcamentoController
    SolicitacaoOrcamentoController -- RespostaOrcamentoRequest
    SolicitacaoOrcamentoController -- RespondeSolicitacao
    SolicitacaoOrcamentoController -- RespostaSolicitacaoOrcamentoListener
    RespostaSolicitacaoOrcamentoListener -- RespostaSolicitacaoOrcamentoMailable
    RespondeSolicitacao -- PrestadorOrcamento
    SolicitacaoOrcamentoController -- PrestadorOrcamento
    SolicitacaoOrcamentoController -- Prestador
    PrestadorOrcamento "*" -- "1" Usuario : solicitante
    PrestadorOrcamento "*" -- "1" Prestador : destinatário
    Prestador "0..1" -- "1" Usuario : perfil de
```

Leitura do diagrama:

- a listagem das solicitações recebidas usa a associação entre `Prestador` e `PrestadorOrcamento` (operação `solicitacoesOrcamento()`, já existente no modelo); a tela de listagem está em desenvolvimento ([#64](https://github.com/quokequack/Workinhoo/issues/64)), e a rota que fornecerá a lista ao front-end ainda não existe;
- o controlador se associa a `PrestadorOrcamento` para obter o solicitante e o usuário do prestador, usados no e-mail de resposta, e a `Prestador` para listar as solicitações recebidas.

### VCP da UC27: Aceitar orçamento

O Contratador aceita o orçamento na tela de detalhes da solicitação (`DetalhesSolicitacaoView`, planejada na issue [#71](https://github.com/quokequack/Workinhoo/issues/71)). O controlador delega a operação ao `OrcamentoService`, que, na mesma transação, marca o orçamento como aceito (`AceitaOrcamento`) e cria o acordo (`CriaAcordo`). Em seguida, o serviço monta o endereço do WhatsApp do Prestador, o que corresponde à UC28, incluída por este caso de uso.

```mermaid
classDiagram
    direction TB
    class DetalhesSolicitacaoView {
        <<boundary>>
        solicitacao: Solicitacao
        +aceitar() void
    }
    class SolicitacaoOrcamentoController {
        <<control>>
        +aceitaOrcamento(idSolicitacao) JsonResponse
        +redirecionaWhatsapp(idSolicitacao) RedirectResponse
    }
    class OrcamentoService {
        <<control>>
        +aceitaOrcamento(idSolicitacao) Acordo
        +redirecionaWhatsapp(idSolicitacao) string
        -formatoInternacionalCelular(celular) string
    }
    class AceitaOrcamento {
        <<control>>
        +executa(solicitacao) PrestadorOrcamento
    }
    class CriaAcordo {
        <<control>>
        +executa(solicitacao) Acordo
    }
    class PrestadorOrcamento {
        <<entity>>
        descricao: string
        valor: decimal
        observacao_prestador: string
        aceito: bool
        +usuarioPrestador() Usuario
        +porId(id)$ PrestadorOrcamento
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
    DetalhesSolicitacaoView -- SolicitacaoOrcamentoController
    SolicitacaoOrcamentoController -- OrcamentoService
    OrcamentoService -- AceitaOrcamento
    OrcamentoService -- CriaAcordo
    OrcamentoService -- PrestadorOrcamento
    AceitaOrcamento -- PrestadorOrcamento
    CriaAcordo -- Acordo
    PrestadorOrcamento "1" -- "0..1" Acordo : origina
    PrestadorOrcamento "*" -- "1" Usuario : solicitante
    PrestadorOrcamento "*" -- "1" Prestador : destinatário
    Prestador "0..1" -- "1" Usuario : perfil de
```

Leitura do diagrama:

- cada orçamento aceito origina no máximo um `Acordo`, criado como não finalizado (RN16);
- o número de WhatsApp vem do campo `contato` do `Usuario` vinculado ao `Prestador`, e a operação privada `formatoInternacionalCelular` o converte para o formato internacional (+55).

### VCP da UC29: Recusar orçamento

A recusa usa a mesma tela de detalhes da solicitação. O `OrcamentoService` localiza o orçamento e delega a gravação da recusa a `RecusaOrcamento`, sem criar acordo (RN17). Por isso, a entidade `Acordo` não participa deste caso de uso.

```mermaid
classDiagram
    direction TB
    class DetalhesSolicitacaoView {
        <<boundary>>
        solicitacao: Solicitacao
        +recusar() void
    }
    class SolicitacaoOrcamentoController {
        <<control>>
        +recusaOrcamento(idSolicitacao) JsonResponse
    }
    class OrcamentoService {
        <<control>>
        +recusaOrcamento(idSolicitacao) PrestadorOrcamento
    }
    class RecusaOrcamento {
        <<control>>
        +executa(solicitacao) PrestadorOrcamento
    }
    class PrestadorOrcamento {
        <<entity>>
        descricao: string
        valor: decimal
        observacao_prestador: string
        aceito: bool
        +porId(id)$ PrestadorOrcamento
    }
    class Usuario {
        <<entity>>
        nome: string
    }
    class Prestador {
        <<entity>>
        descricao: string
    }
    DetalhesSolicitacaoView -- SolicitacaoOrcamentoController
    SolicitacaoOrcamentoController -- OrcamentoService
    OrcamentoService -- RecusaOrcamento
    OrcamentoService -- PrestadorOrcamento
    RecusaOrcamento -- PrestadorOrcamento
    PrestadorOrcamento "*" -- "1" Usuario : solicitante
    PrestadorOrcamento "*" -- "1" Prestador : destinatário
```

### Observações sobre o código

- O código centraliza as requisições do processo de orçamento em um único controlador HTTP, `SolicitacaoOrcamentoController`. Por esse motivo, a mesma classe aparece nas quatro VCPs, cada uma exibindo apenas as operações usadas no caso de uso correspondente.
- A coluna `especialidade_prestador_id` da tabela `prestadores_orcamentos` referencia a tabela `especialidades`, como representado na VCP da UC25. O relacionamento `especialidadePrestador()` do modelo `PrestadorOrcamento`, porém, aponta para a tabela associativa `prestador_especialidades`. Convém alinhar o modelo à chave estrangeira antes de implementar a verificação da RN12.

---

## Diagramas de interação

Os diagramas de sequência e de comunicação de um mesmo caso de uso são equivalentes: apresentam as mesmas mensagens, ordenadas no tempo ou organizadas pelos vínculos entre os objetos.

## Diagramas de sequência

O diagrama de sequência mostra a troca de mensagens entre os objetos que realizam um caso de uso, na ordem em que ocorrem: o tempo corre de cima para baixo, e cada objeto tem a sua linha de vida (BEZERRA, 2015). Os diagramas desta página realizam o fluxo principal, os fluxos alternativos e os fluxos de exceção dos casos de uso principais do Workinhoo, com as classes apresentadas nas [VCPs](#diagramas-de-classes-vcp).

Convenções adotadas (detalhadas no início desta página):

- as barras de ativação indicam o período em que cada objeto executa uma operação;
- o fragmento `break` representa a desistência do ator (fluxo alternativo): quando a condição é verdadeira, o restante da interação não é executado;
- o fragmento `alt` separa o fluxo principal do fluxo de exceção, com as condições de guarda entre colchetes;
- as notas com a palavra `ref` indicam trechos detalhados em outra interação, e as notas com rotas informam a requisição HTTP correspondente à mensagem;
- os e-mails são enviados de forma assíncrona: o ouvinte coloca a mensagem na fila, e o worker da fila faz o envio depois que a resposta HTTP já foi devolvida.

### Sequência da UC25: Solicitar orçamento

A interação começa quando o Contratador abre o formulário de solicitação no perfil do Prestador. Ao confirmar o envio, a tela chama a operação `novaSolicitacao` do controlador. O Laravel valida a requisição com `SolicitacaoOrcamentoRequest` antes de executar o método; se os dados forem válidos, `CriaSolicitacao` registra a solicitação, e o evento de nova solicitação leva o ouvinte a colocar na fila o e-mail para o Prestador.

```mermaid
sequenceDiagram
    actor C as Contratador
    participant UI as «boundary»<br/>:ModalSolicitarOrcamento
    participant CTRL as «control»<br/>:SolicitacaoOrcamentoController
    participant REQ as «control»<br/>:SolicitacaoOrcamentoRequest
    participant ACT as «control»<br/>:CriaSolicitacao
    participant ORC as «entity»<br/>:PrestadorOrcamento
    participant LIS as «control»<br/>:NovaSolicitacaoOrcamentoListener
    participant MAIL as «boundary»<br/>:NovaSolicitacaoOrcamentoMailable
    actor EM as Serviço de e-mail

    C->>+UI: solicitarOrcamento(prestador)
    UI-)C: exibirFormulario(servicos, bairros, horarios)
    C->>UI: informarDados(servico, local, descricao, horarios)
    break Contratador desiste antes de confirmar
        C->>UI: fechar()
    end
    C->>UI: enviar()
    UI->>+CTRL: novaSolicitacao(prestador_id, especialidade_prestador_id, descricao)
    Note over UI,CTRL: POST /api/orcamentos/nova-solicitacao
    CTRL->>+REQ: validateResolved()
    REQ-->>-CTRL: resultado da validação
    Note over CTRL,REQ: verificação da RN12 planejada
    alt dados válidos
        CTRL->>+ACT: executa(dto)
        ACT->>ORC: «create» create(dados)
        ACT-->>-CTRL: solicitacao
        CTRL->>ORC: usuarioPrestador()
        ORC-->>CTRL: prestador
        CTRL->>+LIS: handle(evento)
        LIS->>MAIL: «create» (email, nome)
        LIS->>MAIL: queue()
        deactivate LIS
        CTRL-->>UI: 200 Solicitação enviada com sucesso!
        UI-)C: exibirConfirmacao()
        MAIL-)EM: send()
        Note over MAIL,EM: envio feito depois pelo worker da fila
    else dados inválidos ou incompletos
        CTRL-->>UI: 422 mensagens de validação
        UI-)C: indicarCorrecoes(erros)
    end
    deactivate CTRL
    deactivate UI
```

### Sequência da UC26: Responder orçamento

Os passos 1 a 4 (acessar a lista de solicitações recebidas e selecionar uma delas) aparecem como uso de interação (`ref`), pois a tela de listagem está em desenvolvimento ([#64](https://github.com/quokequack/Workinhoo/issues/64)) e a API ainda não tem a rota que fornecerá essa lista. A partir da seleção, o Prestador informa o valor e as observações, e o sistema valida a resposta (RN05), registra o orçamento e notifica o Contratador por e-mail.

```mermaid
sequenceDiagram
    actor P as Prestador
    participant MOD as «boundary»<br/>:ModalResponderSolicitacao
    participant CTRL as «control»<br/>:SolicitacaoOrcamentoController
    participant REQ as «control»<br/>:RespostaOrcamentoRequest
    participant ACT as «control»<br/>:RespondeSolicitacao
    participant ORC as «entity»<br/>:PrestadorOrcamento
    participant LIS as «control»<br/>:RespostaSolicitacaoOrcamentoListener
    participant MAIL as «boundary»<br/>:RespostaSolicitacaoOrcamentoMailable
    actor EM as Serviço de e-mail

    Note over P,ORC: ref Consultar solicitações recebidas (passos 1 a 4, planejado, issue 64)
    P->>MOD: informarResposta(valor, observacoes)
    break Prestador desiste antes de confirmar
        P->>MOD: fechar()
    end
    P->>+MOD: enviar()
    MOD->>+CTRL: novaResposta(solicitacao_id, valor, observacao_prestador)
    Note over MOD,CTRL: POST /api/orcamentos/nova-resposta
    CTRL->>+REQ: validateResolved()
    REQ-->>-CTRL: resultado da validação
    alt valor válido (RN05)
        CTRL->>+ACT: executa(dto)
        ACT->>ORC: porId(solicitacao_id)
        ORC-->>ACT: solicitacao
        Note over ACT,ORC: verificação da RN13 planejada
        ACT->>ORC: update(valor, observacao_prestador)
        ACT-->>-CTRL: solicitacao
        CTRL->>ORC: solicitante()
        ORC-->>CTRL: contratador
        CTRL->>ORC: usuarioPrestador()
        ORC-->>CTRL: prestador
        CTRL->>+LIS: handle(evento)
        LIS->>MAIL: «create» (email, nome, prestador)
        LIS->>MAIL: queue()
        deactivate LIS
        CTRL-->>MOD: 200 Resposta enviada com sucesso!
        MOD-)P: exibirConfirmacao()
        MAIL-)EM: send()
        Note over MAIL,EM: envio feito depois pelo worker da fila
    else valor inválido (RN05)
        CTRL-->>MOD: 422 mensagens de validação
        MOD-)P: indicarCorrecoes(erros)
    end
    deactivate CTRL
    deactivate MOD
```

### Sequência da UC27: Aceitar orçamento

O aceite e a criação do acordo ocorrem dentro do fragmento `critical`, que representa a transação do banco de dados (`DB::transaction`): ou as duas gravações acontecem, ou nenhuma acontece (RN06). Depois do aceite, a tela solicita o endereço do WhatsApp do Prestador, o que corresponde à UC28 (Enviar orçamento ao WhatsApp), incluída por este caso de uso.

```mermaid
sequenceDiagram
    actor C as Contratador
    participant UI as «boundary»<br/>:DetalhesSolicitacaoView
    participant CTRL as «control»<br/>:SolicitacaoOrcamentoController
    participant SRV as «control»<br/>:OrcamentoService
    participant ACE as «control»<br/>:AceitaOrcamento
    participant CRI as «control»<br/>:CriaAcordo
    participant ORC as «entity»<br/>:PrestadorOrcamento
    participant ACO as «entity»<br/>:Acordo
    actor WA as WhatsApp

    Note over C,ORC: ref Consultar orçamento respondido (passos 1 a 4, planejado, issues 64 e 71)
    break Contratador desiste do aceite
        C->>UI: fechar()
    end
    C->>+UI: aceitar()
    UI->>+CTRL: aceitaOrcamento(idSolicitacao)
    Note over UI,CTRL: POST /api/orcamentos/aceitar/{idSolicitacao}
    CTRL->>+SRV: aceitaOrcamento(idSolicitacao)
    SRV->>ORC: porId(idSolicitacao)
    ORC-->>SRV: solicitacao
    Note over SRV,ORC: verificação da RN14 e da RN15 planejada
    alt orçamento apto para aceite (RN14 e RN15)
        critical transação DB::transaction (RN06 e RN16)
            SRV->>+ACE: executa(solicitacao)
            ACE->>ORC: update(aceito = true)
            ACE-->>-SRV: solicitacao
            SRV->>+CRI: executa(solicitacao)
            CRI->>ACO: «create» create(orcamento_id, finalizado = false)
            CRI-->>-SRV: acordo
        end
        SRV-->>CTRL: acordo
        CTRL-->>UI: 200 Acordo criado!
        Note over UI,WA: UC28 Enviar orçamento ao WhatsApp (incluído)
        UI->>CTRL: redirecionaWhatsapp(idSolicitacao)
        Note over UI,CTRL: GET /api/orcamentos/redirect/{idSolicitacao}
        CTRL->>SRV: redirecionaWhatsapp(idSolicitacao)
        SRV->>ORC: porId(idSolicitacao)
        ORC-->>SRV: solicitacao
        SRV->>ORC: usuarioPrestador()
        ORC-->>SRV: prestador
        SRV->>SRV: formatoInternacionalCelular(contato)
        SRV-->>CTRL: url wa.me
        CTRL-->>UI: 302 redirecionamento para a url
        UI-)WA: abrirConversa(url)
    else orçamento indisponível para aceite
        SRV-->>CTRL: orçamento indisponível
        CTRL-->>UI: erro
        UI-)C: informarIndisponibilidade()
    end
    deactivate SRV
    deactivate CTRL
    deactivate UI
```

### Sequência da UC29: Recusar orçamento

A recusa segue o mesmo caminho do aceite até o `OrcamentoService`, mas a ação `RecusaOrcamento` apenas registra a decisão no orçamento, sem criar acordo (RN17).

```mermaid
sequenceDiagram
    actor C as Contratador
    participant UI as «boundary»<br/>:DetalhesSolicitacaoView
    participant CTRL as «control»<br/>:SolicitacaoOrcamentoController
    participant SRV as «control»<br/>:OrcamentoService
    participant REC as «control»<br/>:RecusaOrcamento
    participant ORC as «entity»<br/>:PrestadorOrcamento

    Note over C,ORC: ref Consultar orçamento respondido (passos 1 a 4, planejado, issues 64 e 71)
    break Contratador desiste da recusa
        C->>UI: fechar()
    end
    C->>+UI: recusar()
    UI->>+CTRL: recusaOrcamento(idSolicitacao)
    Note over UI,CTRL: PUT /api/orcamentos/recusar/{idSolicitacao}
    CTRL->>+SRV: recusaOrcamento(idSolicitacao)
    SRV->>ORC: porId(idSolicitacao)
    ORC-->>SRV: solicitacao
    Note over SRV,ORC: verificação da RN14 e da RN15 planejada
    alt orçamento apto para recusa (RN14 e RN15)
        SRV->>+REC: executa(solicitacao)
        REC->>ORC: update(aceito = false)
        REC-->>-SRV: solicitacao
        Note over SRV,ORC: nenhum acordo é criado (RN17)
        SRV-->>CTRL: solicitacao
        CTRL-->>UI: 200 Orçamento recusado com sucesso!
        UI-)C: exibirConfirmacao()
    else orçamento indisponível para recusa
        SRV-->>CTRL: orçamento indisponível
        CTRL-->>UI: erro
        UI-)C: informarIndisponibilidade()
    end
    deactivate SRV
    deactivate CTRL
    deactivate UI
```

### Situação no código

Os diagramas representam o comportamento especificado nos casos de uso. As verificações indicadas nas notas como planejadas (RN12 na UC25, RN13 na UC26, RN14 e RN15 na UC27 e na UC29) ainda não existem no código, e as telas que iniciam a UC26, a UC27 e a UC29 estão em desenvolvimento. O resumo do que já está implementado está na página [Situação do projeto](https://github.com/quokequack/Workinhoo/wiki/Situação-do-projeto).

---

## Diagramas de comunicação

O diagrama de comunicação apresenta as mesmas mensagens do diagrama de sequência, mas organizadas a partir dos vínculos entre os objetos, e não da linha do tempo. A ordem é dada pela numeração das mensagens, que segue o padrão decimal aninhado: a mensagem 4.1 é enviada durante a execução da mensagem 4, e a 4.1.2, durante a execução da 4.1 (BEZERRA, 2015). Os diagramas desta página são equivalentes aos [diagramas de sequência](#diagramas-de-sequência) dos mesmos casos de uso.

Convenções adotadas:

- cada mensagem segue o formato `número [condição]: retorno := operação(argumentos)`, em que a condição de guarda e a variável de retorno são opcionais;
- a condição de guarda entre colchetes indica que a mensagem só é enviada se a condição for verdadeira; na UC25, por exemplo, `3 [desiste]: fechar()` corresponde ao fluxo alternativo de desistência, e `4 [confirma]: enviar()`, ao fluxo principal;
- cada seta agrupa as mensagens enviadas naquele sentido entre dois objetos; a distinção entre mensagens síncronas e assíncronas aparece nos diagramas de sequência;
- as notas amarelas, ligadas aos objetos por linhas pontilhadas, indicam usos de interação (`ref`) e restrições que não são mensagens.

### Comunicação da UC25: Solicitar orçamento

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}}}%%
flowchart TB
    C(["«actor»<br/>Contratador"])
    UI["«boundary»<br/>:ModalSolicitarOrcamento"]
    CTRL["«control»<br/>:SolicitacaoOrcamentoController"]
    REQ["«control»<br/>:SolicitacaoOrcamentoRequest"]
    ACT["«control»<br/>:CriaSolicitacao"]
    ORC["«entity»<br/>:PrestadorOrcamento"]
    LIS["«control»<br/>:NovaSolicitacaoOrcamentoListener"]
    MAIL["«boundary»<br/>:NovaSolicitacaoOrcamentoMailable"]
    EM(["«actor»<br/>Serviço de e-mail"])

    C -->|"1: solicitarOrcamento(prestador)<br/>2: informarDados(servico, local, descricao, horarios)<br/>3 [desiste]: fechar()<br/>4 [confirma]: enviar()"| UI
    UI -->|"1.1: exibirFormulario(servicos, bairros, horarios)<br/>4.2 [dados válidos]: exibirConfirmacao()<br/>4.3 [dados inválidos ou incompletos]: indicarCorrecoes(erros)"| C
    UI -->|"4.1: resposta := novaSolicitacao(prestador_id, especialidade_prestador_id, descricao)"| CTRL
    CTRL -->|"4.1.1: resultado := validateResolved()"| REQ
    CTRL -->|"4.1.2 [dados válidos]: solicitacao := executa(dto)"| ACT
    ACT -->|"4.1.2.1: «create» create(dados)"| ORC
    CTRL -->|"4.1.3 [dados válidos]: prestador := usuarioPrestador()"| ORC
    CTRL -->|"4.1.4 [dados válidos]: handle(evento)"| LIS
    LIS -->|"4.1.4.1: «create» (email, nome)<br/>4.1.4.2: queue()"| MAIL
    MAIL -->|"4.1.4.2.1: send()"| EM
```

As mensagens 1 a 4 são enviadas pelo Contratador à tela de solicitação. A mensagem 4.1 corresponde à requisição `POST /api/orcamentos/nova-solicitacao`, e as mensagens aninhadas nela (4.1.1 a 4.1.4) são executadas pelo controlador. O envio do e-mail (4.1.4.2.1) é feito pelo worker da fila, depois da resposta ao Contratador.

### Comunicação da UC26: Responder orçamento

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}}}%%
flowchart TB
    P(["«actor»<br/>Prestador"])
    MOD["«boundary»<br/>:ModalResponderSolicitacao"]
    CTRL["«control»<br/>:SolicitacaoOrcamentoController"]
    REQ["«control»<br/>:RespostaOrcamentoRequest"]
    ACT["«control»<br/>:RespondeSolicitacao"]
    ORC["«entity»<br/>:PrestadorOrcamento"]
    LIS["«control»<br/>:RespostaSolicitacaoOrcamentoListener"]
    MAIL["«boundary»<br/>:RespostaSolicitacaoOrcamentoMailable"]
    EM(["«actor»<br/>Serviço de e-mail"])
    N1["ref: Consultar solicitações recebidas<br/>(passos 1 a 4, planejado, issue 64)"]:::nota

    P -->|"1: informarResposta(valor, observacoes)<br/>2 [desiste]: fechar()<br/>3 [confirma]: enviar()"| MOD
    MOD -->|"3.2 [valor válido]: exibirConfirmacao()<br/>3.3 [valor inválido]: indicarCorrecoes(erros)"| P
    MOD -.- N1
    MOD -->|"3.1: resposta := novaResposta(solicitacao_id, valor, observacao_prestador)"| CTRL
    CTRL -->|"3.1.1: resultado := validateResolved()"| REQ
    CTRL -->|"3.1.2 [valor válido]: solicitacao := executa(dto)"| ACT
    ACT -->|"3.1.2.1: solicitacao := porId(solicitacao_id)<br/>3.1.2.2: update(valor, observacao_prestador)"| ORC
    CTRL -->|"3.1.3 [valor válido]: contratador := solicitante()<br/>3.1.4 [valor válido]: prestador := usuarioPrestador()"| ORC
    CTRL -->|"3.1.5 [valor válido]: handle(evento)"| LIS
    LIS -->|"3.1.5.1: «create» (email, nome, prestador)<br/>3.1.5.2: queue()"| MAIL
    MAIL -->|"3.1.5.2.1: send()"| EM

    classDef nota fill:#fff5ad,stroke:#aaaa33,color:#333333
```

A resposta é registrada pela mensagem 3.1.2, que localiza a solicitação (3.1.2.1) e grava o valor e as observações (3.1.2.2). As mensagens 3.1.3 e 3.1.4 obtêm o Contratador e o Prestador, cujos nomes e e-mail compõem a notificação enviada pela mensagem 3.1.5.

### Comunicação da UC27: Aceitar orçamento

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}}}%%
flowchart TB
    C(["«actor»<br/>Contratador"])
    UI["«boundary»<br/>:DetalhesSolicitacaoView"]
    CTRL["«control»<br/>:SolicitacaoOrcamentoController"]
    SRV["«control»<br/>:OrcamentoService"]
    ACE["«control»<br/>:AceitaOrcamento"]
    CRI["«control»<br/>:CriaAcordo"]
    ORC["«entity»<br/>:PrestadorOrcamento"]
    ACO["«entity»<br/>:Acordo"]
    WA(["«actor»<br/>WhatsApp"])
    N1["ref: Consultar orçamento respondido<br/>(passos 1 a 4, planejado, issues 64 e 71)"]:::nota
    N2["2.1.1.2 e 2.1.1.3 são executadas na<br/>mesma transação (RN06 e RN16)"]:::nota

    C -->|"1 [desiste]: fechar()<br/>2 [confirma]: aceitar()"| UI
    UI -->|"2.4 [indisponível para aceite]: informarIndisponibilidade()"| C
    UI -.- N1
    UI -->|"2.1: resposta := aceitaOrcamento(idSolicitacao)<br/>2.2 [apto para aceite]: url := redirecionaWhatsapp(idSolicitacao)"| CTRL
    CTRL -->|"2.1.1: acordo := aceitaOrcamento(idSolicitacao)<br/>2.2.1: url := redirecionaWhatsapp(idSolicitacao)"| SRV
    SRV -->|"2.1.1.1: solicitacao := porId(idSolicitacao)<br/>2.2.1.1: solicitacao := porId(idSolicitacao)<br/>2.2.1.2: prestador := usuarioPrestador()"| ORC
    SRV -->|"2.1.1.2 [apto para aceite]: solicitacao := executa(solicitacao)"| ACE
    ACE -->|"2.1.1.2.1: update(aceito = true)"| ORC
    SRV -->|"2.1.1.3 [apto para aceite]: acordo := executa(solicitacao)"| CRI
    CRI -->|"2.1.1.3.1: «create» create(orcamento_id, finalizado = false)"| ACO
    SRV -->|"2.2.1.3: numero := formatoInternacionalCelular(contato)"| SRV
    UI -->|"2.3 [apto para aceite]: abrirConversa(url)"| WA
    N2 -.- SRV

    classDef nota fill:#fff5ad,stroke:#aaaa33,color:#333333
```

A mensagem 2.1 registra o aceite e cria o acordo; a 2.2 obtém o endereço do WhatsApp (UC28, incluída) e a 2.3 abre a conversa com o Prestador. A mensagem reflexiva 2.2.1.3 representa a chamada da operação privada `formatoInternacionalCelular` pelo próprio `OrcamentoService`. Quando o orçamento não está apto para aceite, as mensagens 2.1.1.2 a 2.3 não são enviadas, e a tela informa a indisponibilidade ao Contratador (2.4).

### Comunicação da UC29: Recusar orçamento

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}}}%%
flowchart TB
    C(["«actor»<br/>Contratador"])
    UI["«boundary»<br/>:DetalhesSolicitacaoView"]
    CTRL["«control»<br/>:SolicitacaoOrcamentoController"]
    SRV["«control»<br/>:OrcamentoService"]
    REC["«control»<br/>:RecusaOrcamento"]
    ORC["«entity»<br/>:PrestadorOrcamento"]
    N1["ref: Consultar orçamento respondido<br/>(passos 1 a 4, planejado, issues 64 e 71)"]:::nota
    N2["nenhum acordo é criado (RN17)"]:::nota

    C -->|"1 [desiste]: fechar()<br/>2 [confirma]: recusar()"| UI
    UI -->|"2.2 [apto para recusa]: exibirConfirmacao()<br/>2.3 [indisponível para recusa]: informarIndisponibilidade()"| C
    UI -.- N1
    UI -->|"2.1: resposta := recusaOrcamento(idSolicitacao)"| CTRL
    CTRL -->|"2.1.1: solicitacao := recusaOrcamento(idSolicitacao)"| SRV
    SRV -->|"2.1.1.1: solicitacao := porId(idSolicitacao)"| ORC
    SRV -->|"2.1.1.2 [apto para recusa]: solicitacao := executa(solicitacao)"| REC
    REC -->|"2.1.1.2.1: update(aceito = false)"| ORC
    N2 -.- REC

    classDef nota fill:#fff5ad,stroke:#aaaa33,color:#333333
```

A recusa altera apenas o campo `aceito` do orçamento (2.1.1.2.1) e não envolve a entidade `Acordo` (RN17).

---

## Referências

BEZERRA, Eduardo. **Princípios de análise e projeto de sistemas com UML**. 3. ed. Rio de Janeiro: Elsevier, 2015. Cap. 5: Modelagem de classes de análise; Cap. 7: Modelagem de interações.

OLIVEIRA, Augusto Cesar Melo de. **Material de aula da disciplina Análise e Projeto de Sistemas de Informação**. Maceió: IFAL, 2026.

A fonte destes diagramas está em [docs/diagramas](https://github.com/quokequack/Workinhoo/tree/main/docs/diagramas) e no [site oficial](https://isaquebraga.github.io/docs-workinhoo/docs/diagramas).
