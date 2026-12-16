# API REST e modelo de dados

Resumo da API do Workinhoo e das tabelas do banco de dados, com base no site oficial de documentação ([API REST](https://isaquebraga.github.io/docs-workinhoo/docs/arquitetura/api-rest) e [Modelo de dados](https://isaquebraga.github.io/docs-workinhoo/docs/arquitetura/modelo-de-dados)).

## API REST

A API do Workinhoo responde em `http://localhost:8000` no ambiente local e troca dados no formato JSON. As rotas estão definidas nos arquivos `routes/api.php`, `routes/auth.php` e `routes/web.php` do repositório `workinhoo-api`, e as tabelas manipuladas por elas estão descritas no [modelo de dados](https://isaquebraga.github.io/docs-workinhoo/docs/arquitetura/modelo-de-dados).

### Autenticação

O front-end mantém a sessão por cookies. Antes do login, ele solicita o cookie CSRF em `/sanctum/csrf-cookie` e, a partir daí, envia o token em todas as requisições que alteram dados. O cliente HTTP do front-end é configurado para isso:

`workinhoo-front/src/services/api.ts`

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

`POST /api/auth/login - corpo da requisição`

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

As rotas marcadas com "Sim" na coluna Sessão exigem o usuário autenticado; sem sessão, a API responde 401. As ações sobre uma solicitação, um acordo ou um item de portfólio também passam pelas políticas de acesso (`Policies`), que respondem 403 quando o usuário não participa do recurso.

#### Cadastro, autenticação e conta

| Método | Rota | Sessão | Descrição |
| --- | --- | --- | --- |
| GET | `/sanctum/csrf-cookie` | Não | Obtém o cookie CSRF. |
| POST | `/api/signup` | Não | Cria o usuário e, quando for o caso, o perfil de prestador. |
| POST | `/api/auth/login` | Não | Inicia a sessão. |
| POST | `/api/auth/email/verificacao` | Não | Envia um novo código de verificação de e-mail. |
| POST | `/api/auth/email/verificar` | Não | Valida o código e confirma o e-mail. |
| GET | `/api/auth/me` | Sim | Retorna o usuário autenticado. |
| POST | `/api/auth/logout` | Sim | Encerra a sessão. |
| POST | `/api/prestadores` | Sim | Transforma o contratador autenticado em prestador. |
| GET | `/api/perfil/prestador` | Sim | Retorna o perfil profissional do prestador autenticado. |
| GET | `/api/perfil/resumo` | Sim | Retorna os números do contratador: solicitações, serviços em andamento e concluídos e avaliações recebidas. |
| PUT | `/api/perfil/usuario` | Sim | Altera o nome e o telefone. |
| PUT | `/api/perfil/email` | Sim | Altera o e-mail. |
| POST | `/api/perfil/foto` | Sim | Substitui a foto de perfil. |
| PUT | `/api/perfil/senha` | Sim | Altera a senha, mediante a senha atual. |
| PUT | `/api/perfil/prestador` | Sim | Altera os dados profissionais: descrição, Instagram, cidade, bairros e localização. |
| PUT | `/api/perfil/prestador/servicos` | Sim | Altera as especialidades, os serviços com preço, os preços de referência, os extras e as formas de pagamento. |
| DELETE | `/api/perfil` | Sim | Exclui a conta, mediante a senha. |
| GET | `/api/usuarios/{usuario}/foto` | Não | Retorna a foto de perfil de um usuário. |

#### Recuperação de senha

| Método | Rota | Descrição |
| --- | --- | --- |
| POST | `/recuperar-senha/enviar-codigo` | Envia o código de recuperação para o e-mail informado. |
| POST | `/recuperar-senha/validar` | Valida o código recebido. |
| POST | `/recuperar-senha/alterar` | Grava a nova senha. |

#### Catálogos e localização

| Método | Rota | Sessão | Descrição |
| --- | --- | --- | --- |
| GET | `/api/cidades` | Não | Lista as cidades de uma UF, informada no parâmetro `uf`. |
| GET | `/api/bairros` | Não | Lista os bairros da cidade informada no parâmetro `cidade`. |
| GET | `/api/bairros/proximo` | Não | Identifica o bairro mais próximo das coordenadas informadas. |
| GET | `/api/especialidades` | Não | Lista as especialidades. |
| GET | `/api/categorias-servicos` | Não | Lista as categorias de serviço com as suas especialidades. |

#### Prestadores e busca

| Método | Rota | Sessão | Descrição |
| --- | --- | --- | --- |
| GET | `/api/prestadores` | Não | Busca paginada de prestadores por termo, especialidade, categoria, cidade, bairro, CEP ou localização, com ordenação por nota, avaliações, preço ou distância. |
| GET | `/api/prestadores/top-10` | Não | Lista os dez prestadores com as melhores notas, com os mesmos filtros da busca. |
| GET | `/api/prestadores/destaques` | Não | Lista os prestadores em destaque da tela inicial. |
| GET | `/api/prestadores/{prestador}` | Não | Retorna o perfil público do prestador, com especialidades, área atendida, portfólio e avaliações. |
| GET | `/api/prestadores/{prestador}/foto` | Não | Retorna a foto do prestador. |
| GET | `/api/prestadores/{prestador}/portfolio/{portfolio}/midia` | Não | Retorna a mídia de um item do portfólio. |

#### Portfólio

Todas as rotas de portfólio exigem sessão ativa, e as alterações só são permitidas ao prestador dono do item.

| Método | Rota | Descrição |
| --- | --- | --- |
| GET | `/api/prestadores/{prestador}/portfolios` | Lista o portfólio do prestador. |
| POST | `/api/prestadores/{prestador}/portfolios` | Adiciona um item com descrição e mídia: imagem ou vídeo MP4 de até 10 MB. |
| GET | `/api/portfolios/{portfolio}` | Exibe um item do portfólio. |
| PUT | `/api/portfolios/{portfolio}` | Altera a descrição e, opcionalmente, a mídia de um item. |
| PATCH | `/api/portfolios/{portfolio}/foto` | Substitui a mídia de um item. |
| DELETE | `/api/portfolios/{portfolio}/foto` | Remove a mídia de um item. |
| DELETE | `/api/portfolios/{portfolio}` | Exclui um item. |

#### Orçamentos

Todas as rotas de orçamento exigem sessão ativa e são atendidas pelo `IntegracaoOrcamentoController`. As respostas trazem a solicitação completa, com o status calculado, as partes, a resposta do prestador e as avaliações.

| Método | Rota | Quem pode usar | Descrição |
| --- | --- | --- | --- |
| GET | `/api/orcamentos` | Contratador e prestador | Lista as solicitações do usuário; o parâmetro `papel` (`contratador` ou `prestador`) filtra as enviadas ou as recebidas. |
| GET | `/api/orcamentos/{solicitacao}` | As duas partes | Exibe uma solicitação. |
| GET | `/api/orcamentos/{solicitacao}/anexos/{indice}` | As duas partes | Retorna um anexo da solicitação. |
| POST | `/api/orcamentos/nova-solicitacao` | Contratador | Registra a solicitação, com até 5 anexos, e avisa o prestador por e-mail e no sistema. |
| POST | `/api/orcamentos/nova-resposta` | Prestador destinatário | Registra o valor e a observação do prestador e avisa o contratador. |
| POST | `/api/orcamentos/aceitar/{idSolicitacao}` | Contratador | Aceita o orçamento e cria o acordo. |
| PUT | `/api/orcamentos/recusar/{idSolicitacao}` | Contratador | Recusa o orçamento. |
| PUT | `/api/orcamentos/cancelar/{idSolicitacao}` | Contratador | Cancela a solicitação enquanto ela não tem decisão. |
| POST | `/api/orcamentos/finalizar/{idSolicitacao}` | Prestador destinatário | Marca o serviço como concluído e gera o recibo. |
| GET | `/api/orcamentos/redirect/{idSolicitacao}` | As duas partes | Redireciona para a conversa no WhatsApp com a outra parte, depois do aceite; com `formato=json`, devolve o endereço em JSON. |
| GET | `/api/orcamentos/minhas-solicitacoes` | Contratador | Lista as solicitações do contratador no formato resumido da primeira versão da API. |

#### Recibos, avaliações e notificações

| Método | Rota | Sessão | Descrição |
| --- | --- | --- | --- |
| GET | `/api/recibos/{recibo}` | Sim | Exibe o recibo de um serviço concluído. |
| POST | `/api/acordos/{acordo}/finalizar` | Sim | Finaliza um acordo e gera o recibo, rota mantida da primeira versão da API. |
| POST | `/api/avaliacoes` | Sim | Registra a avaliação de uma das partes sobre um serviço concluído, com nota de 1 a 5, texto e etiquetas. |
| GET | `/api/avaliacoes/recebidas` | Sim | Lista as avaliações recebidas pelo usuário; o parâmetro `como` filtra pelo papel. |
| GET | `/api/prestadores/{prestador}/avaliacao-pendente` | Sim | Informa se o contratador tem um serviço concluído com o prestador ainda sem avaliação. |
| POST | `/api/prestadores/{prestador}/avaliacoes` | Sim | Registra uma avaliação com mídias, rota mantida da primeira versão da API. |
| GET | `/api/avaliacoes/{avaliacao}/midias/{midia}` | Não | Retorna uma mídia de avaliação. |
| GET | `/api/notificacoes` | Sim | Lista as notificações do usuário. |
| PUT | `/api/notificacoes/lidas` | Sim | Marca notificações como lidas. |

> **💡 Documentação interativa**
>
> Em ambiente local (`APP_ENV=local`), a documentação gerada pelo pacote Scramble, disponível em `/docs/api`, mostra os parâmetros e as respostas de cada rota.

### Fluxo de orçamento

O diagrama de sequência a seguir mostra como as rotas de orçamento se combinam, desde a solicitação até a avaliação mútua, descrita do ponto de vista do usuário no guia [Solicitar orçamentos](https://isaquebraga.github.io/docs-workinhoo/docs/guia-do-usuario/orcamentos).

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
  P->>A: POST /api/orcamentos/finalizar/{id}
  A->>A: Finaliza o acordo e gera o recibo
  C->>A: POST /api/avaliacoes
  P->>A: POST /api/avaliacoes
```

Os diagramas de sequência de cada caso de uso, com as classes da API que participam de cada etapa, estão em [Diagramas de sequência](https://isaquebraga.github.io/docs-workinhoo/docs/diagramas/sequencia).

> **🚫 Arquivo .env**
>
> O arquivo `.env` contém a chave da aplicação (`APP_KEY`) e as credenciais do banco de dados e do servidor de e-mail. Ele nunca deve ser versionado nem compartilhado; novas variáveis devem ser documentadas no `.env.example`.

---

## Modelo de dados

Os dados do Workinhoo são armazenados no PostgreSQL 16. As tabelas são criadas pelas migrations do Laravel, na pasta `database/migrations` da API, e seguem o vocabulário do domínio em português.

### Tabelas principais

| Tabela | Descrição | Colunas principais |
| --- | --- | --- |
| `usuarios` | Pessoas cadastradas, contratadores ou prestadores | `uuid`, `nome`, `email`, `email_verified_at`, `contato`, `path_foto`, `is_prestador`, `excluido_em` |
| `prestadores` | Dados profissionais do usuário prestador | `usuario_id`, `descricao`, `instagram`, `cidade_id`, `atende_cidade_toda`, `latitude`, `longitude`, `precos_referencia`, `formas_pagamento`, `extras` |
| `categorias_servicos` | Categorias que agrupam as especialidades, com 10 registros iniciais | `nome`, `slug` |
| `especialidades` | Catálogo de serviços, com 50 registros iniciais | `nome`, `categoria_id` |
| `prestador_especialidades` | Especialidades oferecidas por cada prestador | `prestador_id`, `especialidade_id`, `preco_base`, `servicos` (JSON) |
| `estados`, `cidades` e `bairros` | Hierarquia geográfica | `uf`; `codigo_ibge` e `slug`; `latitude`, `longitude` e `ativo` |
| `prestador_bairros` | Bairros atendidos por cada prestador | `prestador_id`, `bairro_id` |
| `portfolios_prestadores` | Itens do portfólio dos prestadores | `uuid`, `prestador_id`, `titulo`, `descricao`, `categorias`, `midia_path` |
| `prestadores_orcamentos` | Solicitações de orçamento e respostas dos prestadores | `solicitante_id`, `prestador_id`, `especialidade_prestador_id`, `servico`, `descricao`, `cidade`, `bairro`, `horarios`, `anexos`, `valor`, `observacao_prestador`, `aceito`, `respondido_em`, `decidido_em`, `cancelado_em` |
| `acordos` | Orçamentos aceitos pelos contratadores | `orcamento_id`, `finalizado` |
| `recibos` | Registro dos serviços concluídos | `acordo_id`, `data_servico` |
| `avaliacoes` | Avaliações feitas pelas duas partes depois da conclusão do serviço | `solicitacao_id`, `prestador_id`, `usuario_id` (autor), `avaliado_id`, `papel_avaliado`, `nota`, `comentario`, `tags` |
| `avaliacoes_midias` e `avaliacoes_estatisticas` | Fotos das avaliações e quantidade de avaliações de cada prestador | `avaliacao_id`, `midia_path`; `prestador_id`, `qtd_avaliacoes` |
| `notificacoes` | Notificações exibidas no sistema | `id` (UUID), `usuario_id`, `solicitacao_id`, `tipo`, `titulo`, `texto`, `lida_em` |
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
  CATEGORIAS_SERVICOS ||--o{ ESPECIALIDADES : agrupa
  PRESTADORES ||--o{ PORTFOLIOS_PRESTADORES : exibe
  USUARIOS ||--o{ PRESTADORES_ORCAMENTOS : solicita
  PRESTADORES ||--o{ PRESTADORES_ORCAMENTOS : recebe
  ESPECIALIDADES ||--o{ PRESTADORES_ORCAMENTOS : "refere-se a"
  PRESTADORES_ORCAMENTOS ||--o| ACORDOS : gera
  ACORDOS ||--o| RECIBOS : gera
  PRESTADORES_ORCAMENTOS ||--o{ AVALIACOES : recebe
  USUARIOS ||--o{ AVALIACOES : escreve
  AVALIACOES ||--o{ AVALIACOES_MIDIAS : contem
  PRESTADORES ||--o| AVALIACOES_ESTATISTICAS : resume
  USUARIOS ||--o{ NOTIFICACOES : recebe
  PRESTADORES_ORCAMENTOS |o--o{ NOTIFICACOES : "referente a"
```

As relações de muitos para muitos entre prestadores e bairros e entre prestadores e especialidades são implementadas pelas tabelas associativas `prestador_bairros` e `prestador_especialidades`.

O status de uma solicitação não é gravado em uma coluna própria: ele é calculado a partir dos campos `cancelado_em`, `aceito`, `valor` e `observacao_prestador` e do campo `finalizado` do acordo, pela enumeração `StatusSolicitacao` (aguardando resposta, respondida, aceita, recusada, concluída ou cancelada).

> **ℹ️ Identificadores públicos**
>
> Usuários, prestadores e itens de portfólio possuem, além do `id` numérico, um `uuid` gerado automaticamente na criação do registro. Esse identificador público aparece, por exemplo, nas respostas de autenticação e nas rotas de portfólio da API.

### Modelo de localização

A localização é o centro da busca de prestadores. A hierarquia segue a divisão administrativa brasileira: o estado possui cidades, e cada cidade possui bairros. Cidades homônimas de estados diferentes são distinguidas pela combinação do estado com o `slug` da cidade, e cada bairro pode ser ativado ou desativado pela coluna `ativo`.

Cada bairro é representado por um único ponto central, o centroide, gravado nas colunas `latitude` e `longitude`, em vez de um polígono com os seus limites. Polígonos exigiriam dados geográficos precisos, difíceis de obter e de manter; para aproximar contratadores e prestadores, basta saber em que região o usuário está.

A busca "perto de mim" ocorre em dois passos:

1. a partir das coordenadas do usuário, o sistema calcula, pela fórmula de Haversine, a distância até o centroide de cada bairro ativo da cidade e considera o mais próximo como o bairro do usuário;
2. em seguida, seleciona os prestadores que atendem a cidade toda ou que incluíram esse bairro em `prestador_bairros`, ordenados pela distância entre a localização de referência do prestador e o usuário.

A escolha entre atender a cidade inteira ou bairros específicos é gravada na tabela `prestadores`:

`database/migrations/2026_04_13_142709_create_prestadores_table.php`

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
