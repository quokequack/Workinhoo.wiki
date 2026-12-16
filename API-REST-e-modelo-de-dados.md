# API REST e modelo de dados

Resumo da API do Workinhoo e das tabelas do banco de dados, com base no site oficial de documentação ([API REST](https://isaquebraga.github.io/docs-workinhoo/docs/arquitetura/api-rest) e [Modelo de dados](https://isaquebraga.github.io/docs-workinhoo/docs/arquitetura/modelo-de-dados)).

## API REST

A API do Workinhoo responde em `http://localhost:8000` no ambiente local e troca dados no formato JSON. As rotas estão definidas nos arquivos `routes/api.php`, `routes/auth.php` e `routes/web.php` do repositório `workinhoo-api`, e as tabelas manipuladas por elas estão descritas no [modelo de dados](#modelo-de-dados).

### Autenticação

O front-end mantém a sessão por cookies. Antes do login, ele solicita o cookie CSRF em `/sanctum/csrf-cookie` e, a partir daí, envia o token em todas as requisições que alteram dados. O cliente HTTP do front-end é configurado para isso:

```ts
import axios from 'axios'

const api = axios.create({
  baseURL: import.meta.env.VITE_API_URL,
  withCredentials: true,
  withXSRFToken: true,
  headers: {
    'Content-Type': 'application/json',
    'Accept': 'application/json'
  },
})

export default api
```

O login recebe o e-mail no campo `credencial`:

```json
{
  "credencial": "usuario@email.com",
  "senha": "sua-senha"
}
```

> **⚠️ Testes com Insomnia ou Postman**
>
> Essas ferramentas não enviam o cabeçalho `Origin` automaticamente, e sem ele o Sanctum não inicia a sessão. Inclua `Origin: http://localhost` em todas as requisições e copie o valor do cookie `XSRF-TOKEN`, já decodificado, para o cabeçalho `X-XSRF-TOKEN`.

### Endpoints

#### Cadastro, autenticação e catálogos

| Método | Rota                          | Sessão | Descrição                                                   |
| ------ | ----------------------------- | ------ | ----------------------------------------------------------- |
| GET    | `/sanctum/csrf-cookie`        | Não    | Obtém o cookie CSRF.                                        |
| POST   | `/api/signup`                 | Não    | Cria o usuário e, quando for o caso, o perfil de prestador. |
| POST   | `/api/auth/login`             | Não    | Inicia a sessão.                                            |
| POST   | `/api/auth/email/verificacao` | Não    | Envia um novo código de verificação de e-mail.              |
| POST   | `/api/auth/email/verificar`   | Não    | Valida o código e confirma o e-mail.                        |
| GET    | `/api/auth/me`                | Sim    | Retorna o usuário autenticado.                              |
| POST   | `/api/auth/logout`            | Sim    | Encerra a sessão.                                           |
| GET    | `/api/cidades`                | Não    | Lista as cidades de uma UF, informada no parâmetro `uf`.    |
| GET    | `/api/bairros`                | Não    | Lista os bairros da cidade informada no parâmetro `cidade`. |
| GET    | `/api/especialidades`         | Não    | Lista as especialidades.                                    |

#### Recuperação de senha

| Método | Rota                             | Descrição                                              |
| ------ | -------------------------------- | ------------------------------------------------------ |
| POST   | `/recuperar-senha/enviar-codigo` | Envia o código de recuperação para o e-mail informado. |
| POST   | `/recuperar-senha/validar`       | Valida o código recebido.                              |
| POST   | `/recuperar-senha/alterar`       | Grava a nova senha.                                    |

#### Portfólio

Todas as rotas de portfólio exigem sessão ativa.

| Método | Rota                                      | Descrição                                                                 |
| ------ | ----------------------------------------- | ------------------------------------------------------------------------- |
| GET    | `/api/prestadores/{prestador}/portfolios` | Lista o portfólio do prestador.                                           |
| POST   | `/api/prestadores/{prestador}/portfolios` | Adiciona um item com descrição e mídia: imagem ou vídeo MP4 de até 10 MB. |
| GET    | `/api/portfolios/{portfolio}`             | Exibe um item do portfólio.                                               |
| PUT    | `/api/portfolios/{portfolio}`             | Altera a descrição e, opcionalmente, a mídia de um item.                  |
| PATCH  | `/api/portfolios/{portfolio}/foto`        | Substitui a mídia de um item.                                             |
| DELETE | `/api/portfolios/{portfolio}/foto`        | Remove a mídia de um item.                                                |
| DELETE | `/api/portfolios/{portfolio}`             | Exclui um item.                                                           |

#### Orçamentos

| Método | Rota                                       | Descrição                                                             |
| ------ | ------------------------------------------ | --------------------------------------------------------------------- |
| POST   | `/api/orcamentos/nova-solicitacao`         | Registra uma solicitação de orçamento e avisa o prestador por e-mail. |
| POST   | `/api/orcamentos/nova-resposta`            | Registra o valor e a observação do prestador e avisa o contratador.   |
| POST   | `/api/orcamentos/aceitar/{idSolicitacao}`  | Aceita o orçamento e cria o acordo.                                   |
| PUT    | `/api/orcamentos/recusar/{idSolicitacao}`  | Recusa o orçamento.                                                   |
| GET    | `/api/orcamentos/redirect/{idSolicitacao}` | Redireciona para a conversa com o prestador no WhatsApp.              |

> **📝 Módulo em desenvolvimento**
>
> As rotas de orçamento ainda estão em desenvolvimento e podem mudar. Em ambiente local (`APP_ENV=local`), a documentação interativa gerada pelo pacote Scramble, disponível em `/docs/api`, reflete o estado atual das rotas.

### Fluxo de orçamento

O diagrama de sequência a seguir mostra como as rotas de orçamento se combinam, desde a solicitação até a conversa pelo WhatsApp, descrita do ponto de vista do usuário no guia [Solicitar orçamentos](https://isaquebraga.github.io/docs-workinhoo/docs/guia-do-usuario/orcamentos).

```mermaid
sequenceDiagram
  actor C as Contratador
  participant A as API
  actor P as Prestador
  C->>A: POST /api/orcamentos/nova-solicitacao
  A-->>P: E-mail de nova solicitação
  P->>A: POST /api/orcamentos/nova-resposta
  A-->>C: E-mail com a resposta
  C->>A: POST /api/orcamentos/aceitar/{id}
  A->>A: Cria o acordo
  C->>A: GET /api/orcamentos/redirect/{id}
  A-->>C: Redireciona para wa.me
  C->>P: Conversa pelo WhatsApp
```

Os diagramas de sequência de cada caso de uso, com as classes da API que participam de cada etapa, estão em [Diagramas de sequência](https://github.com/quokequack/Workinhoo/wiki/Diagramas-UML#diagramas-de-sequência).

> **🚫 Arquivo .env**
>
> O arquivo `.env` contém a chave da aplicação (`APP_KEY`) e as credenciais do banco de dados e do servidor de e-mail. Ele nunca deve ser versionado nem compartilhado; novas variáveis devem ser documentadas no `.env.example`.

---

## Modelo de dados

Os dados do Workinhoo são armazenados no PostgreSQL 16. As tabelas são criadas pelas migrations do Laravel, na pasta `database/migrations` da API, e seguem o vocabulário do domínio em português.

### Tabelas principais

| Tabela | Descrição | Colunas principais |
| --- | --- | --- |
| `usuarios` | Pessoas cadastradas, contratadores ou prestadores | `uuid`, `nome`, `email`, `contato`, `path_foto`, `is_prestador` |
| `prestadores` | Dados profissionais do usuário prestador | `usuario_id`, `descricao`, `instagram`, `cidade_id`, `atende_cidade_toda`, `latitude`, `longitude` |
| `especialidades` | Catálogo de serviços, com 50 registros iniciais | `nome` |
| `prestador_especialidades` | Especialidades oferecidas por cada prestador | `prestador_id`, `especialidade_id`, `subcategorias` (JSON) |
| `estados`, `cidades` e `bairros` | Hierarquia geográfica | `uf`; `codigo_ibge` e `slug`; `latitude`, `longitude` e `ativo` |
| `prestador_bairros` | Bairros atendidos por cada prestador | `prestador_id`, `bairro_id` |
| `portfolios_prestadores` | Itens do portfólio dos prestadores | `uuid`, `prestador_id`, `descricao`, `midia_path` |
| `prestadores_orcamentos` | Solicitações de orçamento e respostas dos prestadores | `solicitante_id`, `prestador_id`, `especialidade_prestador_id`, `descricao`, `valor`, `aceito`, `observacao_prestador` |
| `acordos` | Orçamentos aceitos pelos contratadores | `orcamento_id`, `finalizado` |
| `recibos` | Registro dos serviços concluídos | `acordo_id`, `data_servico` |
| `email_verification_tokens` e `password_reset_tokens` | Códigos de verificação de e-mail e de recuperação de senha | `email`, `token`, `created_at` |

Além dessas, o Laravel mantém tabelas de infraestrutura para sessões, cache e fila (`sessions`, `cache` e `jobs`).

### Relacionamentos

```mermaid
erDiagram
  ESTADOS ||--o{ CIDADES : possui
  CIDADES ||--o{ BAIRROS : possui
  CIDADES ||--o{ PRESTADORES : "sede de"
  USUARIOS ||--o| PRESTADORES : "pode ser"
  PRESTADORES }o--o{ BAIRROS : atende
  PRESTADORES }o--o{ ESPECIALIDADES : oferece
  PRESTADORES ||--o{ PORTFOLIOS_PRESTADORES : exibe
  USUARIOS ||--o{ PRESTADORES_ORCAMENTOS : solicita
  PRESTADORES ||--o{ PRESTADORES_ORCAMENTOS : recebe
  ESPECIALIDADES ||--o{ PRESTADORES_ORCAMENTOS : "refere-se a"
  PRESTADORES_ORCAMENTOS ||--o| ACORDOS : gera
  ACORDOS ||--o| RECIBOS : gera
```

As relações de muitos para muitos entre prestadores e bairros e entre prestadores e especialidades são implementadas pelas tabelas associativas `prestador_bairros` e `prestador_especialidades`.

> **📝 Identificadores públicos**
>
> Usuários, prestadores e itens de portfólio possuem, além do `id` numérico, um `uuid` gerado automaticamente na criação do registro. Esse identificador público aparece, por exemplo, nas respostas de autenticação e nas rotas de portfólio da API.

### Modelo de localização

A localização é o centro da busca de prestadores. A hierarquia segue a divisão administrativa brasileira: o estado possui cidades, e cada cidade possui bairros. Cidades homônimas de estados diferentes são distinguidas pela combinação do estado com o `slug` da cidade, e cada bairro pode ser ativado ou desativado pela coluna `ativo`.

Cada bairro é representado por um único ponto central, o centroide, gravado nas colunas `latitude` e `longitude`, em vez de um polígono com os seus limites. Polígonos exigiriam dados geográficos precisos, difíceis de obter e de manter; para aproximar contratadores e prestadores, basta saber em que região o usuário está.

A busca "perto de mim" ocorre em dois passos:

1. a partir das coordenadas do usuário, o sistema calcula, pela fórmula de Haversine, a distância até o centroide de cada bairro ativo da cidade e considera o mais próximo como o bairro do usuário;
2. em seguida, seleciona os prestadores que atendem a cidade toda ou que incluíram esse bairro em `prestador_bairros`, ordenados pela distância entre a localização de referência do prestador e o usuário.

A escolha entre atender a cidade inteira ou bairros específicos é gravada na tabela `prestadores`:

```php
Schema::create('prestadores', function (Blueprint $table) {
    $table->id();
    $table->string('uuid', 36)->unique();
    $table->foreignId('usuario_id')->constrained('usuarios')->cascadeOnDelete();
    $table->longText('descricao');
    $table->string('instagram', 100)->nullable();
    $table->foreignId('cidade_id')->constrained('cidades')->cascadeOnDelete();
    $table->boolean('atende_cidade_toda')->default(false);
    $table->decimal('latitude', 10, 8)->nullable();
    $table->decimal('longitude', 10, 8)->nullable();
    $table->timestamps();
});
```

> **💡 Por que uma marcação para a cidade toda?**
>
> Com a coluna `atende_cidade_toda`, o prestador que atende a cidade inteira não precisa ter todos os bairros vinculados. Quando novos bairros são importados, ele passa a ser encontrado neles sem nenhuma alteração no seu cadastro.
