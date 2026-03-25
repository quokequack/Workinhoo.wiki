# Escopo do Projeto Workinhoo

O Workinhoo é um PWA de marketplace para conectar prestadores de serviços informais à comunidade local, focado em registro e promoção de profissionais como costureiras, pedreiros, pintores, eletricistas, tatuadores e reforço escolar.

Não há intermediação financeira: o sistema aproxima cliente e prestador, e a negociação final ocorre via WhatsApp.

---

## Usuários e Perfis

Existem dois tipos principais de usuários:

- **Contratadores:** usuários comuns que buscam serviços.
- **Prestadores:** profissionais que oferecem serviços.

---

## Cadastro e Login

### Formulário Básico (todos os usuários)

Na página inicial há um botão de cadastro que abre um formulário com os seguintes campos:

- Nome
- CPF
- Bio (descrição)
- Telefone para contato
- Email
- Endereço (rua, bairro, cidade, CEP, complemento)

Um radio button permite ao usuário indicar se vai prestar serviços. Ao selecionar essa opção, é exibido um **Passo 2** com campos adicionais:

- Serviços prestados
- Bairros atendidos
- Descrição dos serviços
- Telefone profissional (opcional)

Caso o usuário já cadastrado como comum queira prestar serviços futuramente, um botão no cabeçalho o levará ao formulário do Passo 2.

### Perfil do Prestador

No perfil do prestador são mantidos:

- Especialidades pré-definidas e categorias específicas por serviço (ex.: serviço "tatuagem" com categorias "flash", "blackwork" etc., cada uma com preço próprio)
- Bairros/localizações atendidas
- Link do WhatsApp
- Portfólio por serviço
- Serviços extras
- Preços (por hora/diária/quinzena/mês)
- Formas de pagamento aceitas (apenas informativas)

---

## Fluxo Pós-Login

### Usuário Comum (Contratador)
- Visualiza o **Top 10 prestadores por serviço**, baseado em avaliações dos clientes.
- Pode buscar prestadores por CEP, bairro ou localização atual.
- Com geolocalização habilitada, o sistema recomenda prestadores que atendem no bairro atual do cliente.
- Com geolocalização desabilitada, o sistema lista prestadores por bairro.

### Usuário Prestador
- É direcionado para o **próprio perfil** ao logar.
- Pode adicionar e gerenciar portfólio por serviço prestado.
- Pode configurar categorias específicas dentro de cada serviço, com preços independentes.

---

## Funcionalidades Principais

### Busca e Filtros
Contratadores filtram prestadores por CEP, bairro ou localização atual.

### Simulador de Orçamento
1. O cliente solicita um orçamento ao prestador.
2. O prestador responde com valores e condições.
3. Se o cliente aceitar, as informações da simulação são enviadas para o **WhatsApp do prestador** para fechamento fora do app.

### Recibo de Serviço
Quando o prestador marcar o serviço como **finalizado**, o sistema gera automaticamente um recibo para o cliente contendo os dados principais (partes envolvidas, serviço, valor acordado, data de conclusão).

### Sistema de Avaliações
- Após a finalização, ambos os lados avaliam mutuamente.
- O sistema mantém um registro de interações para solicitar feedback pós-serviço.
- As avaliações alimentam o ranking de Top 10 prestadores por serviço.

---

## Limitações do Sistema

- Sem processamento de pagamentos.
- Sem controle de fluxo de caixa ou status financeiro.
- Sem gestão formal de contratos.
- Sem rastreamento de jobs em andamento além do vínculo cliente–prestador.

---

## Stack Tecnológico

| Camada   | Tecnologias            |
|----------|------------------------|
| Backend  | PostgreSQL, Laravel, PHP |
| Frontend | Vue.js, TypeScript     |

O Workinhoo será desenvolvido como **Progressive Web App (PWA)**, permitindo instalação no dispositivo e uso responsivo em diferentes navegadores e sistemas operacionais.

---

## Premissas

- Escopo prioriza simplicidade e foco local (IFAL e comunidade alagoana).
- Interface acessível para públicos com baixo letramento digital.
- O app funciona como vitrine, ponte de contato e registro básico de interações — sem complexidade financeira ou operacional interna.