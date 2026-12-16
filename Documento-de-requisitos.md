# Documento de Requisitos

Resumo do documento de requisitos do Workinhoo, elaborado na [issue #76](https://github.com/quokequack/Workinhoo/issues/76) para a AV2 de Análise e Projeto de Sistemas de Informação. O documento completo, com a referência de cada requisito no código e os critérios de validação, está em:

- [docs/requisitos](https://github.com/quokequack/Workinhoo/tree/main/docs/requisitos) (repositório)
- [Documento de requisitos](https://isaquebraga.github.io/docs-workinhoo/docs/requisitos) (site oficial)

## Como ler este documento

| Tipo | Sigla | O que descreve |
|---|---|---|
| Funcional | RF | O que o sistema deve fazer, do ponto de vista do ator que o utiliza |
| Não funcional de produto | RNF, RP | Usabilidade, desempenho, segurança, confiabilidade e portabilidade, sempre com uma métrica ou forma de verificação |
| Não funcional organizacional | RNF, RP | Linguagem, frameworks, ambiente de execução e processo de desenvolvimento |
| Não funcional externo | RNF | Fatores externos ao sistema, como leis e normas |
| Restrição de escopo | RP | Limite do produto definido no escopo do projeto |
| Regra de negócio | RN | Regra do domínio que vale para vários requisitos e casos de uso |

A divisão dos requisitos não funcionais segue Sommerville (2011), como no material da disciplina.

| Prioridade | Critério |
|---|---|
| Alta | Indispensável ao fluxo central: cadastro, busca, orçamento e acordo |
| Média | Importante, mas o fluxo central funciona sem ela |
| Baixa | Desejável, sem impacto no fluxo central |

| Situação | Significado |
|---|---|
| Implementado | Existe no código e funciona de ponta a ponta no que se aplica |
| Parcial | Existe em uma camada (API ou front) ou de forma incompleta |
| Planejado | Previsto no escopo, sem código |
| A verificar | Meta de requisito não funcional ainda não medida |
| Vigente | Restrição de escopo que vale por definição |

## Visão geral

São **32 requisitos funcionais**: 9 implementados, 13 parciais e 10 planejados. Os requisitos funcionais estão ligados aos casos de uso do catálogo da equipe ([Discussion #20](https://github.com/quokequack/Workinhoo/discussions/20)).

## Requisitos funcionais

### Conta e acesso

| ID | Requisito | Ator | Prioridade | Situação |
|---|---|---|---|---|
| RF01 | Cadastrar-se informando nome, e-mail, telefone, senha e foto de perfil. | Visitante | Alta | Implementado |
| RF02 | Cadastrar-se também como prestador (passo 2): descrição, Instagram (opcional), cidade, especialidades, bairros atendidos ou cidade toda e localização-base (opcional). | Visitante | Alta | Implementado |
| RF03 | Passar a prestar serviços depois do cadastro, por um botão no cabeçalho que leva ao passo 2. | Contratador | Média | Planejado |
| RF04 | Entrar com e-mail e senha e manter a sessão. | Visitante | Alta | Implementado |
| RF05 | Sair da conta. | Contratador, Prestador | Alta | Implementado |
| RF06 | Recuperar a senha por código enviado ao e-mail. | Visitante | Alta | Implementado |
| RF07 | Confirmar o e-mail por código. | Visitante | Média | Parcial |

### Localização

| ID | Requisito | Ator | Prioridade | Situação |
|---|---|---|---|---|
| RF08 | Escolher cidade e bairros em listas encadeadas, a partir de uma base de localidades importada do IBGE. | Visitante, Prestador | Alta | Implementado |

### Perfil e portfólio do prestador

| ID | Requisito | Ator | Prioridade | Situação |
|---|---|---|---|---|
| RF09 | Consultar o perfil público do prestador: sobre, especialidades, área atendida, portfólio e avaliações. | Contratador | Alta | Parcial |
| RF10 | Listar e visualizar os itens do portfólio de um prestador. | Contratador | Média | Parcial |
| RF11 | Gerenciar o próprio portfólio: adicionar item (descrição e foto ou vídeo), editar a descrição, trocar ou remover a mídia e excluir o item. | Prestador | Média | Parcial |
| RF12 | Editar os dados do próprio perfil: descrição, Instagram, especialidades, bairros e localização-base. | Prestador | Média | Planejado |
| RF13 | Definir categorias dentro de cada especialidade, cada uma com preço próprio (ex.: tatuagem com flash e blackwork). | Prestador | Baixa | Planejado |
| RF14 | Informar preços de referência (hora, diária, quinzena, mês), serviços extras e formas de pagamento aceitas, apenas como informação. | Prestador | Baixa | Planejado |
| RF15 | Ser direcionado ao próprio perfil após o login. | Prestador | Média | Parcial |

### Busca e descoberta

| ID | Requisito | Ator | Prioridade | Situação |
|---|---|---|---|---|
| RF16 | Navegar por categorias de serviço (especialidades). | Contratador | Média | Parcial |
| RF17 | Buscar prestadores por serviço e por CEP, bairro ou cidade. | Contratador | Alta | Planejado |
| RF18 | Buscar prestadores "perto de mim": identificar o bairro do usuário pelo GPS (centroide mais próximo, fórmula de Haversine) e listar quem atende o bairro ou a cidade toda, ordenados pela distância da localização-base. | Contratador | Alta | Planejado |
| RF19 | Exibir o Top 10 de prestadores por serviço, com base nas avaliações. | Contratador | Média | Planejado |

### Orçamento e contratação

| ID | Requisito | Ator | Prioridade | Situação |
|---|---|---|---|---|
| RF20 | Solicitar orçamento a um prestador, informando a especialidade, a descrição do trabalho, o local e a faixa de horário. | Contratador | Alta | Parcial |
| RF21 | Notificar o prestador por e-mail quando receber uma solicitação. | Sistema | Alta | Implementado |
| RF22 | Responder à solicitação com valor (maior que zero) e observação opcional. | Prestador | Alta | Parcial |
| RF23 | Notificar o contratador por e-mail quando houver resposta. | Sistema | Alta | Implementado |
| RF24 | Aceitar ou recusar o orçamento recebido. | Contratador | Alta | Parcial |
| RF25 | Registrar um acordo entre as partes quando o orçamento é aceito. | Sistema | Alta | Implementado |
| RF26 | Encaminhar o contratador ao WhatsApp do prestador com o resumo do orçamento aceito. | Sistema | Alta | Parcial |
| RF27 | Acompanhar as próprias solicitações e acordos com o status de cada um. | Contratador, Prestador | Média | Parcial |
| RF28 | Marcar o serviço como finalizado. | Prestador | Alta | Parcial |
| RF29 | Gerar automaticamente o recibo ao finalizar, com partes envolvidas, serviço, valor acordado e data de conclusão, e disponibilizá-lo ao contratador. | Sistema | Média | Parcial |

### Avaliações

| ID | Requisito | Ator | Prioridade | Situação |
|---|---|---|---|---|
| RF30 | Avaliar mutuamente contratador e prestador após a finalização do serviço, com nota e comentário. | Contratador, Prestador | Média | Planejado |
| RF31 | Exibir as avaliações e a nota média no perfil do prestador. | Contratador | Média | Planejado |
| RF32 | Registrar as interações e lembrar as partes de avaliar após o serviço. | Sistema | Baixa | Planejado |

## Requisitos não funcionais

### Requisitos de produto

| ID | Categoria | Requisito e métrica | Situação |
|---|---|---|---|
| RNF01 | Usabilidade | Os fluxos de cadastro, busca e solicitação de orçamento são concluídos sem ajuda por ao menos 80% dos participantes, em até 3 minutos cada, em teste com público de baixo letramento digital. | A verificar |
| RNF02 | Acessibilidade | Interface em português (pt-BR), com textos simples e contraste mínimo de 4,5:1 em textos comuns (WCAG 2.1 AA). | A verificar |
| RNF03 | Responsividade | Todas as telas funcionam de 360 px de largura até desktop, sem rolagem horizontal. | A verificar |
| RNF04 | Portabilidade | Funciona nas duas últimas versões estáveis de Chrome, Edge, Firefox e Safari, em Android e iOS. | A verificar |
| RNF05 | Desempenho | 95% das respostas da API em até 1 segundo, exceto envio de arquivos, com 50 usuários simultâneos. | A verificar |
| RNF06 | Desempenho | Maior elemento da página inicial (LCP) em até 2,5 segundos em conexão 4G simulada. | A verificar |
| RNF07 | Desempenho | A busca "perto de mim" responde em até 2 segundos. | Planejado |
| RNF08 | Segurança | Autenticação por sessão com cookie HTTP-only e proteção CSRF (Laravel Sanctum). Senhas e códigos de verificação armazenados apenas com hash. | Implementado |
| RNF09 | Segurança | Todo endpoint que altera dados ou expõe dados de usuários exige autenticação, e as ações sobre um recurso só podem ser feitas por quem participa dele. | Parcial |
| RNF10 | Segurança | Códigos de verificação e de recuperação de senha expiram em 15 minutos. | Implementado |
| RNF11 | Segurança | Envio de arquivos aceita só os tipos e tamanhos previstos (foto de perfil: jpeg, jpg e png; portfólio: jpg, jpeg, png, webp e mp4, até 10 MB). | Implementado |
| RNF13 | Disponibilidade | 99% de disponibilidade mensal em produção. | A verificar |
| RNF14 | Confiabilidade | Operações compostas (cadastro de usuário e prestador; aceite e criação do acordo) executam em transação: ou concluem por inteiro ou não alteram nada. | Implementado |
| RNF15 | Desempenho | Envio de e-mails em fila, sem bloquear a resposta da requisição. | Implementado |
| RNF18 | Interoperabilidade | Contato com o prestador por link `wa.me`, sem API paga do WhatsApp. | Implementado |
| RP01 | Portabilidade | O produto é um PWA: instalável no dispositivo e responsivo em diferentes navegadores e sistemas. | Planejado |

### Requisitos organizacionais

| ID | Categoria | Requisito e métrica | Situação |
|---|---|---|---|
| RNF16 | Desenvolvimento | O back-end só recebe código que passa em Pint, PHPStan (nível 5) e testes Pest no CI. O front deve passar em ESLint, oxlint e `vue-tsc`. | Parcial |
| RNF17 | Desenvolvimento | A API tem documentação gerada a partir do código (Scramble). | Implementado |
| RP02 | Desenvolvimento | O back-end usa Laravel (PHP) e PostgreSQL. | Implementado |
| RP03 | Desenvolvimento | O front-end usa Vue 3 e TypeScript (Vite, Pinia e Vue Router). | Implementado |
| RP04 | Desenvolvimento | A arquitetura é uma SPA que consome uma API REST em JSON. Os repositórios `workinhoo-api` e `workinhoo-front` são submódulos do repositório principal. | Implementado |
| RP05 | Ambiental | O produto roda em contêineres Docker (PHP-FPM, Nginx e PostgreSQL 16 na API; Caddy no front), com as migrações executadas na inicialização da API. | Implementado |

### Requisitos externos

| ID | Categoria | Requisito e métrica | Situação |
|---|---|---|---|
| RNF12 | Legal (privacidade) | Dados pessoais tratados conforme a LGPD (Lei nº 13.709/2018): coletar só o necessário, informar a finalidade e permitir a exclusão da conta. | Planejado |

## Restrições de escopo

| ID | Restrição | Situação |
|---|---|---|
| RP06 | Não há intermediação financeira: sem processamento de pagamentos, controle de fluxo de caixa ou gestão formal de contratos. | Vigente |
| RP07 | Não há rastreamento de serviços em andamento além do vínculo entre contratador e prestador (o acordo). | Vigente |
| RP08 | A comunicação e a negociação final ocorrem fora do sistema, pelo WhatsApp. Não há chat interno. | Vigente |
| RP09 | O foco inicial é a comunidade de Alagoas. | Implementado |

## Regras de negócio

As regras RN12 a RN17 vêm dos [casos de uso detalhados](https://github.com/quokequack/Workinhoo/wiki/Detalhamento-dos-Casos-de-Uso).

| ID | Regra | Situação |
|---|---|---|
| RN01 | O e-mail é único por usuário. | Implementado |
| RN02 | O prestador informa cidade e ao menos uma especialidade, e atende a cidade toda ou ao menos um bairro. | Implementado |
| RN03 | Quem atende a cidade toda é guardado com um indicador (`atende_cidade_toda`), e não com a lista de bairros, para ser encontrado também nos bairros que forem criados depois. | Parcial (cadastro pronto; busca planejada) |
| RN04 | Cada bairro é representado por um ponto central (latitude e longitude), sem polígonos, e pode ser ativado ou desativado. | Implementado |
| RN05 | O valor de um orçamento é maior que zero. | Implementado |
| RN06 | Aceitar um orçamento e criar o acordo acontecem juntos. | Implementado |
| RN07 | Só o prestador dono do portfólio pode editar ou excluir seus itens. | Implementado |
| RN08 | O telefone do prestador é convertido ao formato internacional (+55) para montar o link do WhatsApp. | Implementado |
| RN09 | O recibo só é gerado depois que o prestador marca o serviço como finalizado. | Planejado |
| RN10 | A avaliação ocorre depois da finalização, é feita pelas duas partes e alimenta o ranking Top 10 por serviço. | Planejado |
| RN11 | Entre prestadores que atendem o mesmo bairro, a busca ordena pela distância entre a localização-base e o usuário. Avaliação e tempo de resposta podem entrar como critérios futuros. | Planejado |
| RN12 | A solicitação de orçamento fica vinculada ao contratador que a fez, ao prestador escolhido e a uma especialidade que esse prestador oferece. | Parcial (a API exige prestador e especialidade, mas não confere se a especialidade é do prestador, e o solicitante ainda é fixo) |
| RN13 | Só o prestador destinatário da solicitação pode respondê-la. | Planejado |
| RN14 | Só o contratador que fez a solicitação pode aceitar ou recusar o orçamento. | Planejado |
| RN15 | Só um orçamento respondido e ainda sem decisão pode ser aceito ou recusado. | Planejado |
| RN16 | Cada orçamento aceito origina um único acordo, criado como não finalizado. | Parcial (o acordo nasce não finalizado, mas a API não impede um segundo acordo para o mesmo orçamento) |
| RN17 | A recusa de um orçamento não gera acordo. | Implementado |

## Referências

OLIVEIRA, Augusto Cesar Melo de. **Engenharia de Requisitos**. Maceió: IFAL, 2026. Material da disciplina Análise e Projeto de Sistemas de Informação.

SOMMERVILLE, Ian. **Engenharia de software**. 9. ed. São Paulo: Pearson Prentice Hall, 2011.

VALENTE, Marco Tulio. **Engenharia de software moderna**. [S. l.]: Independente, 2020. Cap. 3: Requisitos.
