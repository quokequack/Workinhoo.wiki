# Escopo do Projeto Workinhoo

O Workinhoo é um PWA de marketplace que conecta prestadores de serviços informais à comunidade local, com foco no registro e na divulgação de profissionais como costureiras, pedreiros, pintores, eletricistas, diaristas, tatuadores e professores de reforço escolar.

Não há intermediação financeira: o sistema aproxima o contratador e o prestador, e a negociação final ocorre pelo WhatsApp.

> Esta página descreve o escopo do produto. O detalhamento de cada funcionalidade em requisitos verificáveis, com prioridade e situação de implementação, está no [Documento de requisitos](https://github.com/quokequack/Workinhoo/wiki/Documento-de-requisitos).

---

## Usuários e perfis

| Perfil | Descrição |
|---|---|
| **Visitante** | Pessoa sem login. Acessa a página inicial, o cadastro, o login e a recuperação de senha. |
| **Contratador** | Usuário autenticado que busca prestadores e solicita orçamentos. |
| **Prestador** | Usuário autenticado que oferece serviços, divulga o portfólio e responde às solicitações. |
| **Sistema** | Executa as ações automáticas: envio de e-mails, registro do acordo, recibo e ranking. |

---

## Cadastro e login

### Etapa 1: dados pessoais (todos os usuários)

Na página inicial há um botão de cadastro que abre um formulário com os campos:

- Foto de perfil (com recorte da imagem após o envio)
- Nome completo
- E-mail
- Telefone para contato
- Senha e confirmação de senha

### Etapa 2: prestação de serviços

O formulário pergunta se o usuário deseja oferecer serviços na plataforma. Se a resposta for positiva, são exibidos os campos profissionais:

- Especialidades, escolhidas em um catálogo com 50 opções (ao menos uma)
- Descrição profissional
- Instagram (opcional)
- Cidade e área de atendimento: **cidade toda** ou **bairros específicos**
- Localização-base (opcional), marcada no mapa e usada para ordenar os resultados das buscas

O usuário já cadastrado como contratador poderá passar a prestar serviços por um botão no cabeçalho, que o levará à etapa 2.

### Acesso à conta

- Login com e-mail e senha, com a sessão mantida por cookies seguros
- Confirmação do e-mail por código
- Recuperação de senha por código enviado ao e-mail

### Perfil do prestador

O perfil público do prestador é organizado nas abas **Sobre**, **Portfólio** e **Avaliações**, e reúne:

- Especialidades e categorias específicas por serviço, cada uma com preço próprio (por exemplo, o serviço "tatuagem" com as categorias "flash" e "blackwork")
- Bairros ou cidade atendidos
- Link do WhatsApp
- Portfólio por serviço, com fotos ou vídeos
- Serviços extras
- Preços de referência (por hora, diária, quinzena ou mês)
- Formas de pagamento aceitas (apenas informativas)

---

## Fluxo após o login

### Contratador

- Visualiza as categorias de serviço e o **Top 10 de prestadores por serviço**, com base nas avaliações dos clientes.
- Busca prestadores por serviço e por CEP, bairro ou localização atual.
- Com a geolocalização habilitada, recebe a recomendação de prestadores que atendem o bairro em que está (ver [Modelo de localização](https://github.com/quokequack/Workinhoo/wiki/Modelo-de-localização)).
- Com a geolocalização desabilitada, busca prestadores pelo bairro informado.
- Acompanha as próprias solicitações de orçamento e os acordos, com o status de cada um.

### Prestador

- É direcionado ao **próprio perfil** ao entrar.
- Adiciona e gerencia o portfólio por serviço prestado.
- Configura categorias específicas dentro de cada serviço, com preços independentes.
- Recebe e responde às solicitações de orçamento.

---

## Funcionalidades principais

### Busca e filtros

Os contratadores filtram prestadores por serviço e por CEP, bairro ou localização atual. Entre os prestadores que atendem o mesmo bairro, aparecem primeiro aqueles cuja localização-base está mais próxima do usuário.

### Orçamento (simulador de orçamento)

1. O contratador solicita um orçamento ao prestador, informando o serviço, o local do atendimento, a descrição do trabalho, a faixa de horário (manhã, tarde ou noite) e, se quiser, fotos.
2. O prestador recebe um e-mail e responde com o valor e uma observação opcional.
3. O contratador recebe a resposta por e-mail e aceita ou recusa o orçamento.
4. Se aceitar, o sistema registra um **acordo** entre as partes e encaminha o contratador ao **WhatsApp do prestador** com o resumo do orçamento, para o fechamento fora do app.

### Recibo de serviço

Quando o prestador marca o serviço como **finalizado**, o sistema gera automaticamente um recibo para o contratador com os dados principais: partes envolvidas, serviço, valor acordado e data de conclusão.

### Sistema de avaliações

- Após a finalização, as duas partes se avaliam mutuamente, com nota e comentário.
- O sistema registra as interações e lembra as partes de avaliar após o serviço.
- As avaliações alimentam o ranking Top 10 de prestadores por serviço.

O processo completo, da busca à avaliação, está representado no [Diagrama de Atividades](https://github.com/quokequack/Workinhoo/wiki/Diagrama-de-Atividades).

---

## Limitações do sistema

- Sem processamento de pagamentos.
- Sem controle de fluxo de caixa ou status financeiro.
- Sem gestão formal de contratos.
- Sem rastreamento de serviços em andamento além do vínculo entre contratador e prestador (o acordo).
- Sem chat interno: a comunicação e a negociação acontecem pelo WhatsApp.

---

## Stack tecnológico

| Camada | Tecnologias |
|---|---|
| Back-end | Laravel 13 (PHP 8.4), Laravel Sanctum e PostgreSQL 16 |
| Front-end | Vue.js 3, TypeScript, Vite, Pinia, Vue Router, Axios e Leaflet |
| Infraestrutura | Docker (PHP-FPM, Nginx, PostgreSQL e Caddy) |

O Workinhoo é desenvolvido como **Progressive Web App (PWA)**, o que permite a instalação no dispositivo e o uso responsivo em diferentes navegadores e sistemas operacionais. Mais detalhes estão na página [Arquitetura](https://github.com/quokequack/Workinhoo/wiki/Arquitetura).

---

## Premissas

- O escopo prioriza a simplicidade e o foco local (IFAL e comunidade alagoana); o cadastro lista as cidades de Alagoas.
- A interface deve ser acessível a públicos com baixo letramento digital.
- O app funciona como vitrine, ponte de contato e registro básico de interações, sem complexidade financeira ou operacional interna.
