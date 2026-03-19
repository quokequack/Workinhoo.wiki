Para manter o repositório organizado e facilitar a geração automática de changelogs, adotaremos o padrão Conventional Commits. Trata-se de um formato simples e padronizado.

### Formato

`tipo(escopo): descrição curta`

### Exemplos aplicados ao nosso projeto:

`feat: adiciona tela de busca de horários`<br/>
`fix: corrige cálculo de tarifa intermunicipal`<br/>
`feat(cadastro): permite upload de comprovante`<br/>
`fix(ui): corrige botão não responsivo em dispositivos móveis`<br/>
`docs: atualiza README com instruções de deploy`<br/>

### Tipos permitidos
- feat: Nova funcionalidade
  - Exemplo: feat: botão para compartilhar rota
- fix: Correção de bug
  - Exemplo: fix: corrige filtro de cidades
- docs: Alterações na documentação
  - Exemplo: docs: adiciona guia de uso offline
- style: Formatação visual (sem alteração lógica)
  - Exemplo: style: ajusta espaçamento dos cards
- refactor: Refatoração de código
  - Exemplo: refactor: separa lógica de geolocalização
- test: Adição ou modificação de testes
  - Exemplo: test: cobre casos de falha de GPS
- chore: Tarefas de manutenção
  - Exemplo: chore: atualiza dependências

### Regras obrigatórias
- Iniciar sempre com um dos tipos listados acima
- Descrição em minúsculas
- Um commit por mudança específica
- Referenciação de issues/PRs
  - No corpo do commit (segunda linha em diante):
  ```
  feat: adiciona filtro por transportadora
  Referência: #23
  ```
- Alterações quebrantes (breaking changes)
  ```
  feat!: remove campo obrigatório no cadastro
  ```
- Aplicação prática
  ```
  git commit -m "feat: adiciona notificação push para atrasos"
  ```

***

O cumprimento destas diretrizes garantirá maior clareza e automação no projeto.

Qualquer dúvida, favor abrir uma discussão.