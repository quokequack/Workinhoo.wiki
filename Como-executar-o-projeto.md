# Como executar o projeto

O Workinhoo é uma aplicação web: o usuário final acessa o sistema pelo navegador, sem instalar nada. Esta página descreve como executar o sistema localmente, procedimento necessário para avaliar o projeto ou contribuir com o seu desenvolvimento. O código está dividido em dois repositórios, a API (`workinhoo-api`) e o front-end (`workinhoo-front`), reunidos como submódulos do repositório principal.

## 1. Instale os pré-requisitos

São necessários o Git, o Docker com o Docker Compose e o Node.js 20.19 ou superior. Escolha o seu sistema operacional:

**Windows**

No PowerShell, instale as ferramentas com o `winget`:

```powershell
winget install --id Git.Git -e
winget install --id Docker.DockerDesktop -e
winget install --id OpenJS.NodeJS.LTS -e
```

Em seguida, abra o Docker Desktop e mantenha-o em execução.

**Linux (Ubuntu)**

No terminal, instale o Git, o Docker e o plugin do Docker Compose:

```bash
sudo apt update
sudo apt install -y git docker.io docker-compose-v2
sudo usermod -aG docker $USER
```

Encerre a sessão e entre novamente para que o usuário passe a fazer parte do grupo `docker`. Depois, instale o Node.js com o `nvm`:

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
source ~/.bashrc
nvm install --lts
```

> **📝 Docker Desktop no Windows**
>
> O Docker Desktop utiliza o WSL 2 para executar os contêineres. Caso o instalador solicite, permita a ativação do WSL e reinicie o computador.

## 2. Clone o repositório com os submódulos

```bash
git clone --recursive https://github.com/quokequack/Workinhoo.git
cd Workinhoo
```

> **💡 Clonou sem os submódulos?**
>
> Se as pastas `workinhoo-api` e `workinhoo-front` estiverem vazias, execute `git submodule update --init --recursive` na raiz do repositório.

## 3. Configure e inicie a API

Copie o arquivo de exemplo das variáveis de ambiente e suba os contêineres da aplicação (PHP 8.4), do Nginx e do PostgreSQL 16:

**Windows**

```powershell
cd workinhoo-api
Copy-Item .env.example .env
docker compose up -d --build
```

**Linux (Ubuntu)**

```bash
cd workinhoo-api
cp .env.example .env
docker compose up -d --build
```

O arquivo `.env` já traz as variáveis de banco de dados esperadas pelo Docker Compose:

```ini
DB_CONNECTION=pgsql
DB_HOST=workinhoo_db
DB_PORT=5432
DB_DATABASE=workinhoo_api
DB_USERNAME=workinhoo
DB_PASSWORD=secret
```

> **⚠️ Atenção ao DB_HOST**
>
> Com o Docker, o `DB_HOST` deve ser `workinhoo_db`, nome do serviço do PostgreSQL, e não `127.0.0.1`. Com o endereço local, a API não encontra o banco de dados.

Com os contêineres em execução, gere a chave da aplicação e carregue os dados iniciais: estados, especialidades e as cidades e bairros de Alagoas. Os comandos são iguais nos dois sistemas operacionais:

```bash
docker compose exec app php artisan key:generate
docker compose exec app php artisan config:clear
docker compose exec app php artisan db:seed
docker compose exec app php artisan app:carga-cidades --uf=al
docker compose exec app php artisan app:carga-bairros --uf=al
```

As migrations são executadas automaticamente na inicialização do contêiner, e a API passa a responder em `http://localhost:8000`.

> **💡 Envio de e-mails**
>
> Os e-mails de verificação de cadastro, de recuperação de senha e de orçamentos são enviados por uma fila. Para processá-los, mantenha em execução o comando `docker compose exec app php artisan queue:work`. Com `MAIL_MAILER=log`, valor do `.env.example`, as mensagens são gravadas no log da aplicação em vez de enviadas.

## 4. Configure e inicie o front-end

Informe ao front-end o endereço da API e inicie o servidor de desenvolvimento do Vite:

**Windows**

```powershell
cd ..\workinhoo-front
npm install
Set-Content .env "VITE_API_URL=http://localhost:8000"
npm run dev
```

**Linux (Ubuntu)**

```bash
cd ../workinhoo-front
npm install
echo "VITE_API_URL=http://localhost:8000" > .env
npm run dev
```

O front-end fica disponível em `http://localhost:5173`.

> **⚠️ Origens permitidas pela API**
>
> A API aceita requisições do navegador apenas das origens listadas em `config/cors.php`, que hoje contém somente o domínio de produção. Para usar o front-end local, acrescente `http://localhost:5173` à lista `allowed_origins` desse arquivo e defina `SANCTUM_STATEFUL_DOMAINS=localhost:5173` no `.env` da API, para que o login por sessão funcione.

Com o ambiente pronto, siga para os [primeiros passos](https://isaquebraga.github.io/docs-workinhoo/docs/guia-do-usuario/primeiros-passos) no sistema.

## Verificações de qualidade

Cada submódulo executa as próprias verificações de qualidade:

| Parte | Ferramentas |
|---|---|
| API | Pint (estilo), PHPStan nível 5 (análise estática) e Pest (testes) |
| Front-end | ESLint, oxlint e `vue-tsc` (checagem de tipos) |

Com o ambiente local em execução, a documentação interativa da API, gerada pelo Scramble, fica disponível em `http://localhost:8000/docs/api`. Os endpoints estão resumidos em [API REST e modelo de dados](https://github.com/quokequack/Workinhoo/wiki/API-REST-e-modelo-de-dados).

> Os commits seguem o [Guia de Commits](https://github.com/quokequack/Workinhoo/wiki/Guia-de-Commits).
