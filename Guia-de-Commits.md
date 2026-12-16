Para manter o repositório organizado e facilitar a geração automática de changelogs, adotamos o padrão [Conventional Commits](https://www.conventionalcommits.org/pt-br/v1.0.0/). Trata-se de um formato simples e padronizado.

### Formato

`tipo(escopo): descrição curta`

### Exemplos aplicados ao nosso projeto:

`feat: adiciona tela de busca de prestadores`<br/>
`fix: corrige validação do valor do orçamento`<br/>
`feat(cadastro): permite recortar a foto de perfil`<br/>
`fix(ui): corrige botão não responsivo em dispositivos móveis`<br/>
`docs: atualiza documento de requisitos`<br/>

### Tipos permitidos
- feat: Nova funcionalidade
  - Exemplo: feat: botão para solicitar orçamento
- fix: Correção de bug
  - Exemplo: fix: corrige filtro de bairros
- docs: Alterações na documentação
  - Exemplo: docs: adiciona diagrama de atividade
- style: Formatação visual (sem alteração lógica)
  - Exemplo: style: ajusta espaçamento dos cards
- refactor: Refatoração de código
  - Exemplo: refactor: separa lógica de geolocalização
- test: Adição ou modificação de testes
  - Exemplo: test: cobre aceite de orçamento já decidido
- chore: Tarefas de manutenção
  - Exemplo: chore: atualiza dependências

### Regras obrigatórias
- Iniciar sempre com um dos tipos listados acima
- Descrição em minúsculas, no presente e em português
- Um commit por mudança específica
- Referenciação de issues/PRs
  - No corpo do commit (segunda linha em diante):
  ```
  feat: adiciona filtro por especialidade
  Referência: #23
  ```
- Alterações que quebram a compatibilidade (breaking changes)
  ```
  feat!: remove campo obrigatório no cadastro
  ```
- Aplicação prática
  ```
  git commit -m "feat: adiciona e-mail de nova solicitação de orçamento"
  ```

***

O cumprimento destas diretrizes garante maior clareza e automação no projeto.

Qualquer dúvida, abra uma [discussão](https://github.com/quokequack/Workinhoo/discussions).