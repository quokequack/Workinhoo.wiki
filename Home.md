# Workinhoo 🔨

O **Workinhoo** é um marketplace de trabalhos informais, desenvolvido como Progressive Web App (PWA), que aproxima quem precisa de um serviço dos profissionais autônomos da própria região, como pintores, costureiras, encanadores, eletricistas, diaristas e tatuadores. O sistema funciona como vitrine e ponte de contato: o contratador encontra o prestador, solicita um orçamento pela plataforma e conclui a negociação diretamente pelo WhatsApp.

O projeto nasceu no componente curricular **Projeto Integrador** do Bacharelado em Sistemas de Informação do Instituto Federal de Alagoas (IFAL) e teve a sua especificação elaborada na disciplina **Análise e Projeto de Sistemas de Informação (APSI)**. Somos uma equipe pequena e, após deliberarmos, decidimos destinar a nossa solução aos trabalhadores informais da cidade.

| | |
|---|---|
| 📘 Documentação oficial | [isaquebraga.github.io/docs-workinhoo](https://isaquebraga.github.io/docs-workinhoo/) |
| 💻 Repositório principal | [quokequack/Workinhoo](https://github.com/quokequack/Workinhoo) |
| ⚙️ API (Laravel) | [workinhoo-api](https://github.com/igorrochap/workinhoo-api) |
| 🖥️ Front-end (Vue.js) | [workinhoo-front](https://github.com/igorrochap/workinhoo-front) |
| 📂 Especificação versionada | [pasta docs](https://github.com/quokequack/Workinhoo/tree/main/docs) |

## O problema

Os trabalhadores informais, como pintores, costureiras e encanadores, encontram dificuldades na divulgação dos seus serviços e dependem quase exclusivamente de uma rede de indicações "boca a boca". Quem precisa contratar, por sua vez, nem sempre sabe a quem recorrer. O Workinhoo surge como uma iniciativa para facilitar a promoção desses serviços, tanto para quem os oferece quanto para quem precisa deles e não sabe quem contatar.

## Como pode impactar?

- **Para o prestador:** amplia o alcance dos seus serviços para além do círculo de conhecidos, com um perfil público que reúne especialidades, área de atendimento, portfólio e avaliações, sem custo e sem intermediação financeira.
- **Para o contratador:** encontra profissionais que atendem o seu bairro, compara perfis e portfólios e solicita orçamentos em um só lugar, com mais segurança graças às avaliações de outros clientes.
- **Para a comunidade:** fortalece a economia local, dá visibilidade ao trabalho informal e registra as interações entre as partes, o que gera confiança e reputação para os bons profissionais.

## Critérios utilizados para a escolha do projeto final

Escolhemos essa solução porque ela oferece praticidade na produção e resolve uma dor antiga e persistente da sociedade, embora pouco discutida fora da esfera comunitária. Além disso, possui potencial de crescimento e envolve tecnologias de fácil acesso para os usuários e de implementação simples para os desenvolvedores. As outras soluções ponderadas pela equipe estão em [Outras soluções](https://github.com/quokequack/Workinhoo/wiki/Outras-soluções).

## Como funciona

```mermaid
flowchart LR
    A["Contratador busca<br/>prestadores do bairro"] --> B["Consulta perfil<br/>e portfólio"]
    B --> C["Solicita<br/>orçamento"]
    C --> D["Prestador responde<br/>com o valor"]
    D --> E{"Contratador<br/>decide"}
    E -->|"aceita"| F["Acordo registrado e<br/>conversa no WhatsApp"]
    E -->|"recusa"| G["Fim"]
    F --> H["Serviço finalizado,<br/>recibo e avaliações"]
```

## Navegação da wiki

### Projeto

| Página | Conteúdo |
|---|---|
| [Equipe](https://github.com/quokequack/Workinhoo/wiki/Equipe) | Integrantes e papéis no projeto |
| [Escopo do projeto](https://github.com/quokequack/Workinhoo/wiki/Escopo-do-projeto) | Perfis, funcionalidades, limitações e premissas |
| [Outras soluções](https://github.com/quokequack/Workinhoo/wiki/Outras-soluções) | Ideias avaliadas antes da escolha do Workinhoo |
| [Situação do projeto](https://github.com/quokequack/Workinhoo/wiki/Situação-do-projeto) | O que já está implementado e o que está planejado |

### Especificação do sistema (AV2 de APSI)

| Página | Conteúdo |
|---|---|
| [Especificação do sistema](https://github.com/quokequack/Workinhoo/wiki/Especificação-do-sistema) | Itens da AV2 e como os artefatos se relacionam |
| [Documento de requisitos](https://github.com/quokequack/Workinhoo/wiki/Documento-de-requisitos) | Requisitos funcionais e não funcionais e regras de negócio |
| [Detalhamento dos Casos de Uso](https://github.com/quokequack/Workinhoo/wiki/Detalhamento-dos-Casos-de-Uso) | UC25, UC26, UC27 e UC29 do processo de orçamento |
| [Diagrama de Atividades](https://github.com/quokequack/Workinhoo/wiki/Diagrama-de-Atividades) | Processo de contratação de serviço |
| [Diagramas UML](https://github.com/quokequack/Workinhoo/wiki/Diagramas-UML) | Diagramas VCP, de sequência e de comunicação |
| [Arquitetura](https://github.com/quokequack/Workinhoo/wiki/Arquitetura) | Visão geral, pacotes, classes, padrão MVC e frameworks |

### Desenvolvimento

| Página | Conteúdo |
|---|---|
| [Como executar o projeto](https://github.com/quokequack/Workinhoo/wiki/Como-executar-o-projeto) | Preparação do ambiente local com Docker |
| [API REST e modelo de dados](https://github.com/quokequack/Workinhoo/wiki/API-REST-e-modelo-de-dados) | Endpoints da API e tabelas do banco de dados |
| [Modelo de localização](https://github.com/quokequack/Workinhoo/wiki/Modelo-de-localização) | Lógica de bairros, centroides e busca "perto de mim" |
| [Guia de Commits](https://github.com/quokequack/Workinhoo/wiki/Guia-de-Commits) | Padrão Conventional Commits adotado pela equipe |

## Tecnologias

| Camada | Tecnologias |
|---|---|
| Front-end | Vue.js 3, TypeScript, Vite, Pinia, Vue Router, Axios e Leaflet |
| API | Laravel 13 (PHP 8.4), Laravel Sanctum, Scramble e Pest |
| Banco de dados | PostgreSQL 16 |
| Infraestrutura | Docker (PHP-FPM, Nginx, PostgreSQL e Caddy) e GitHub Actions |
| Documentação | Docusaurus 3, Mermaid e diagrams.net, publicados no GitHub Pages |
