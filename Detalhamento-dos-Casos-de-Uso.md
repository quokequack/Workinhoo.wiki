# Detalhamento dos Casos de Uso

Documentação elaborada no contexto da AV2 da disciplina de Análise e Projeto de Sistemas de Informação (APSI), referente à [issue #77](https://github.com/quokequack/Workinhoo/issues/77).

## Objetivo

Detalhar os casos de uso relacionados ao processo de orçamento de serviços do Workinhoo, descrevendo os atores, fluxos principais, fluxos alternativos, fluxos de exceção, pré-condições, pós-condições e regras de negócio.

## Casos de uso documentados

| Identificador | Caso de uso | Ator primário |
| --- | --- | --- |
| UC25 | [Solicitar orçamento](#uc25-solicitar-orçamento) | Contratador |
| UC26 | [Responder orçamento](#uc26-responder-orçamento) | Prestador |
| UC27 | [Aceitar orçamento](#uc27-aceitar-orçamento) | Contratador |
| UC29 | [Recusar orçamento](#uc29-recusar-orçamento) | Contratador |

A UC28 (Enviar orçamento ao WhatsApp) é um caso de uso do Sistema, incluído pela UC27, e não foi detalhada nesta entrega.

As regras de negócio citadas nos casos de uso (RN05, RN06, RN12 a RN17, RN19 e RN21) e as restrições de escopo (RP06 e RP08) estão definidas no [documento de requisitos](https://github.com/quokequack/Workinhoo/wiki/Documento-de-requisitos).

## Realização dos casos de uso

Cada caso de uso principal foi realizado nos diagramas UML da especificação:

| Caso de uso | VCP | Sequência | Comunicação |
| --- | --- | --- | --- |
| UC25 | [VCP da UC25](https://github.com/quokequack/Workinhoo/wiki/Diagramas-UML#vcp-da-uc25-solicitar-orçamento) | [Sequência da UC25](https://github.com/quokequack/Workinhoo/wiki/Diagramas-UML#sequência-da-uc25-solicitar-orçamento) | [Comunicação da UC25](https://github.com/quokequack/Workinhoo/wiki/Diagramas-UML#comunicação-da-uc25-solicitar-orçamento) |
| UC26 | [VCP da UC26](https://github.com/quokequack/Workinhoo/wiki/Diagramas-UML#vcp-da-uc26-responder-orçamento) | [Sequência da UC26](https://github.com/quokequack/Workinhoo/wiki/Diagramas-UML#sequência-da-uc26-responder-orçamento) | [Comunicação da UC26](https://github.com/quokequack/Workinhoo/wiki/Diagramas-UML#comunicação-da-uc26-responder-orçamento) |
| UC27 | [VCP da UC27](https://github.com/quokequack/Workinhoo/wiki/Diagramas-UML#vcp-da-uc27-aceitar-orçamento) | [Sequência da UC27](https://github.com/quokequack/Workinhoo/wiki/Diagramas-UML#sequência-da-uc27-aceitar-orçamento) | [Comunicação da UC27](https://github.com/quokequack/Workinhoo/wiki/Diagramas-UML#comunicação-da-uc27-aceitar-orçamento) |
| UC29 | [VCP da UC29](https://github.com/quokequack/Workinhoo/wiki/Diagramas-UML#vcp-da-uc29-recusar-orçamento) | [Sequência da UC29](https://github.com/quokequack/Workinhoo/wiki/Diagramas-UML#sequência-da-uc29-recusar-orçamento) | [Comunicação da UC29](https://github.com/quokequack/Workinhoo/wiki/Diagramas-UML#comunicação-da-uc29-recusar-orçamento) |

## Escopo

Os casos de uso selecionados contemplam o processo de orçamento, desde a solicitação realizada pelo Contratador até o aceite ou a recusa da resposta fornecida pelo Prestador.

Os quatro casos de uso estão implementados na API e no front-end. A descrição foi conferida com o código em 16/12/2026. O Contratador também pode cancelar uma solicitação ainda sem decisão (RF33), o que encerra o processo antes do aceite ou da recusa.

## Observação

As regras de negócio dos casos de uso foram compatibilizadas com o documento de requisitos (issue #76).

---

## UC25: Solicitar orçamento

### Sumário

O Contratador utiliza o sistema para solicitar um orçamento a um Prestador de serviços.

### Atores

- Primário: Contratador.
- Secundário: Serviço de e-mail.

### Fluxo Principal

1. O Contratador seleciona um Prestador e solicita um orçamento.
2. O sistema solicita os dados do serviço desejado.
3. O Contratador informa o serviço, o local, a descrição e as faixas de horário desejadas e, se quiser, anexa até quatro fotos.
4. O Contratador confirma o envio da solicitação.
5. O sistema valida os dados informados.
6. O sistema registra a solicitação de orçamento.
7. O sistema notifica o Prestador por e-mail e na central de notificações.
8. O sistema informa ao Contratador que a solicitação foi enviada, e o caso de uso termina.

### Fluxos Alternativos

**Desistência da solicitação**

a) Antes da confirmação no passo 4, o Contratador desiste da solicitação.

b) O caso de uso termina sem registrar a solicitação.

### Fluxos de Exceção

**Dados inválidos ou incompletos**

a) No passo 5, caso os dados informados sejam inválidos ou incompletos, ou a especialidade não seja oferecida pelo Prestador (conforme a RN12), o sistema informa ao Contratador quais dados precisam ser corrigidos.

b) O caso de uso retorna ao passo 3.

**Prestador indisponível**

a) No passo 5, caso o Prestador tenha excluído a conta ou seja o próprio Contratador (conforme a RN21), o sistema informa que a solicitação não pode ser enviada.

b) O caso de uso termina sem registrar a solicitação.

### Pré-condições

- O Contratador está autenticado no sistema.
- O Prestador está cadastrado no sistema.

### Resultado (Pós-condições)

A solicitação de orçamento é registrada com o status "aguardando resposta" e permanece aguardando a resposta do Prestador.

### Regras de Negócio

- RN12: A solicitação de orçamento fica vinculada ao contratador que a fez, ao prestador escolhido e a uma especialidade que esse prestador oferece.
- RN21: O prestador não pode solicitar orçamento a si mesmo.

### Diagramas relacionados

- [VCP da UC25](https://github.com/quokequack/Workinhoo/wiki/Diagramas-UML#vcp-da-uc25-solicitar-orçamento)
- [Diagrama de sequência da UC25](https://github.com/quokequack/Workinhoo/wiki/Diagramas-UML#sequência-da-uc25-solicitar-orçamento)
- [Diagrama de comunicação da UC25](https://github.com/quokequack/Workinhoo/wiki/Diagramas-UML#comunicação-da-uc25-solicitar-orçamento)

---

## UC26: Responder orçamento

### Sumário

O Prestador utiliza o sistema para responder a uma solicitação de orçamento recebida de um Contratador.

### Atores

- Primário: Prestador.
- Secundário: Serviço de e-mail.

### Fluxo Principal

1. O Prestador acessa as solicitações de orçamento recebidas, na tela inicial ou na lista de solicitações.
2. O sistema apresenta as solicitações.
3. O Prestador seleciona uma solicitação.
4. O sistema apresenta os dados da solicitação selecionada.
5. O Prestador informa o valor do orçamento e as observações sobre o serviço.
6. O Prestador confirma o envio da resposta.
7. O sistema valida os dados informados (conforme a RN05 e a RN13).
8. O sistema registra a resposta do orçamento.
9. O sistema notifica o Contratador por e-mail e na central de notificações.
10. O sistema informa ao Prestador que a resposta foi enviada, e o caso de uso termina.

### Fluxos Alternativos

**Resposta sem observações**

a) No passo 5, o Prestador informa apenas o valor do orçamento.

b) O caso de uso prossegue a partir do passo 6.

**Desistência da resposta**

a) Antes da confirmação no passo 6, o Prestador desiste de responder à solicitação.

b) O caso de uso termina sem registrar a resposta.

### Fluxos de Exceção

**Valor inválido**

a) No passo 7, caso o valor não seja informado ou não seja maior que zero (conforme a RN05), o sistema informa ao Prestador que o valor deve ser numérico e maior que zero.

b) O caso de uso retorna ao passo 5.

**Solicitação indisponível**

a) No passo 7, caso o Contratador tenha cancelado a solicitação ou ela já tenha uma decisão registrada, o sistema informa ao Prestador que a solicitação não pode mais ser alterada.

b) O caso de uso termina sem registrar a resposta.

### Pré-condições

- O Prestador está autenticado no sistema.
- Existe uma solicitação de orçamento destinada ao Prestador e aguardando resposta.

### Resultado (Pós-condições)

A resposta do orçamento é registrada e permanece aguardando a decisão do Contratador.

### Regras de Negócio

- RN05: O valor de um orçamento é maior que zero.
- As observações do Prestador são opcionais.
- RN13: Só o prestador destinatário da solicitação pode respondê-la.

### Diagramas relacionados

- [VCP da UC26](https://github.com/quokequack/Workinhoo/wiki/Diagramas-UML#vcp-da-uc26-responder-orçamento)
- [Diagrama de sequência da UC26](https://github.com/quokequack/Workinhoo/wiki/Diagramas-UML#sequência-da-uc26-responder-orçamento)
- [Diagrama de comunicação da UC26](https://github.com/quokequack/Workinhoo/wiki/Diagramas-UML#comunicação-da-uc26-responder-orçamento)

---

## UC27: Aceitar orçamento

### Sumário

O Contratador utiliza o sistema para aceitar um orçamento respondido pelo Prestador e prosseguir com a negociação pelo WhatsApp.

### Atores

- Primário: Contratador.
- Secundário: WhatsApp.

### Fluxo Principal

1. O Contratador acessa seus orçamentos.
2. O sistema apresenta os orçamentos.
3. O Contratador seleciona um orçamento respondido.
4. O sistema apresenta os dados do orçamento, incluindo o valor e as observações informadas pelo Prestador, quando existentes.
5. O Contratador aceita o orçamento.
6. O sistema verifica se o orçamento está apto para aceite (conforme a RN14 e a RN15).
7. O sistema registra o aceite do orçamento, cria um acordo entre o Contratador e o Prestador (conforme a RN06 e a RN16) e notifica o Prestador.
8. O sistema libera o contato e executa o caso de uso UC28 (Enviar orçamento ao WhatsApp), conforme a RN19, e o caso de uso termina.

### Fluxos Alternativos

**Desistência do aceite**

a) No passo 5, o Contratador opta por não aceitar o orçamento naquele momento.

b) O caso de uso termina sem alterar o orçamento.

### Fluxos de Exceção

**Orçamento indisponível para aceite**

a) No passo 6, caso o orçamento não tenha sido respondido ou já possua uma decisão registrada (conforme a RN15), o sistema informa ao Contratador que o orçamento não pode ser aceito.

b) O caso de uso termina sem alterar o orçamento ou criar um acordo.

### Pré-condições

- O Contratador está autenticado no sistema.
- Existe um orçamento respondido pelo Prestador e aguardando a decisão do Contratador.

### Resultado (Pós-condições)

O orçamento é registrado como aceito, um acordo não finalizado é criado e o Contratador é encaminhado ao WhatsApp do Prestador com as informações do orçamento.

### Regras de Negócio

- RN06: Aceitar um orçamento e criar o acordo acontecem juntos.
- RN14: Só o contratador que fez a solicitação pode aceitar ou recusar o orçamento.
- RN15: Só um orçamento respondido e ainda sem decisão pode ser aceito ou recusado.
- RN16: Cada orçamento aceito origina um único acordo, criado como não finalizado.
- RN19: O contato pelo WhatsApp só é liberado depois que o orçamento é aceito.
- RP06 e RP08 (restrições de escopo): a negociação final ocorre fora do sistema, pelo WhatsApp, sem intermediação financeira da plataforma.

### Diagramas relacionados

- [VCP da UC27](https://github.com/quokequack/Workinhoo/wiki/Diagramas-UML#vcp-da-uc27-aceitar-orçamento)
- [Diagrama de sequência da UC27](https://github.com/quokequack/Workinhoo/wiki/Diagramas-UML#sequência-da-uc27-aceitar-orçamento)
- [Diagrama de comunicação da UC27](https://github.com/quokequack/Workinhoo/wiki/Diagramas-UML#comunicação-da-uc27-aceitar-orçamento)

---

## UC29: Recusar orçamento

### Sumário

O Contratador utiliza o sistema para recusar um orçamento respondido pelo Prestador.

### Atores

- Primário: Contratador.

### Fluxo Principal

1. O Contratador acessa seus orçamentos.
2. O sistema apresenta os orçamentos.
3. O Contratador seleciona um orçamento respondido.
4. O sistema apresenta os dados do orçamento, incluindo o valor e as observações informadas pelo Prestador, quando existentes.
5. O Contratador recusa o orçamento.
6. O sistema verifica se o orçamento está apto para recusa (conforme a RN14 e a RN15).
7. O sistema registra a recusa do orçamento, sem criar um acordo (conforme a RN17), e notifica o Prestador.
8. O sistema informa ao Contratador que o orçamento foi recusado, e o caso de uso termina.

### Fluxos Alternativos

**Desistência da recusa**

a) No passo 5, o Contratador opta por não recusar o orçamento naquele momento.

b) O caso de uso termina sem alterar o orçamento.

### Fluxos de Exceção

**Orçamento indisponível para recusa**

a) No passo 6, caso o orçamento não tenha sido respondido ou já possua uma decisão registrada (conforme a RN15), o sistema informa ao Contratador que o orçamento não pode ser recusado.

b) O caso de uso termina sem alterar o orçamento.

### Pré-condições

- O Contratador está autenticado no sistema.
- Existe um orçamento respondido pelo Prestador e aguardando a decisão do Contratador.

### Resultado (Pós-condições)

O orçamento é registrado como recusado, sem a criação de um acordo.

### Regras de Negócio

- RN14: Só o contratador que fez a solicitação pode aceitar ou recusar o orçamento.
- RN15: Só um orçamento respondido e ainda sem decisão pode ser aceito ou recusado.
- RN17: A recusa de um orçamento não gera acordo.

### Diagramas relacionados

- [VCP da UC29](https://github.com/quokequack/Workinhoo/wiki/Diagramas-UML#vcp-da-uc29-recusar-orçamento)
- [Diagrama de sequência da UC29](https://github.com/quokequack/Workinhoo/wiki/Diagramas-UML#sequência-da-uc29-recusar-orçamento)
- [Diagrama de comunicação da UC29](https://github.com/quokequack/Workinhoo/wiki/Diagramas-UML#comunicação-da-uc29-recusar-orçamento)

---

## Referências

- [Escopo do projeto](https://github.com/quokequack/Workinhoo/wiki/Escopo-do-projeto)
- [Diagrama de Casos de Uso (Discussion #20)](https://github.com/quokequack/Workinhoo/discussions/20)
- [User Stories e Jobs to be Done (Discussion #21)](https://github.com/quokequack/Workinhoo/discussions/21)
- [Diagrama de Atividades](https://github.com/quokequack/Workinhoo/wiki/Diagrama-de-Atividades)
- [Diagramas UML da especificação](https://github.com/quokequack/Workinhoo/wiki/Diagramas-UML)
- [Documento de requisitos](https://github.com/quokequack/Workinhoo/wiki/Documento-de-requisitos)
- [Issue #77: Detalhamento dos casos de uso](https://github.com/quokequack/Workinhoo/issues/77)

A fonte desta página está em [docs/casos-de-uso](https://github.com/quokequack/Workinhoo/tree/main/docs/casos-de-uso) e no [site oficial](https://isaquebraga.github.io/docs-workinhoo/docs/casos-de-uso).
