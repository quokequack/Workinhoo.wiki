# Modelo de localização — Lógica de negócio

## Visão geral

O modelo de localização do app conecta prestadores de serviço a usuários com base nos bairros que o prestador atende. O prestador informa, durante o cadastro, em quais bairros ele trabalha. Quando o usuário busca um serviço usando o botão "perto de mim", o app identifica em qual bairro o usuário está e retorna os prestadores que atendem aquele bairro.

## Como representamos os bairros

Cada bairro é representado por um ponto central (centroide) — uma coordenada de latitude e longitude que corresponde aproximadamente ao "meio" do bairro. Não utilizamos polígonos (contornos geográficos completos do bairro). Essa decisão foi tomada por três motivos:

Polígonos exigem dados geográficos precisos e atualizados para cada bairro de cada cidade onde operamos. Esses dados são difíceis de obter, inconsistentes entre fontes e precisam de manutenção quando limites municipais mudam. Para um marketplace de serviços, essa precisão não justifica o custo. Não precisamos saber que o usuário está exatamente a 3 metros dentro de Pajuçara e não em Ponta Verde — precisamos saber que ele está *naquela região* e conectá-lo com prestadores que trabalham ali. O centroide nos dá isso com muito menos complexidade.

## Hierarquia geográfica

A estrutura segue a divisão administrativa brasileira: estado, cidade e bairro. Cada nível é uma tabela própria no banco de dados, relacionada por chaves estrangeiras.

O estado existe como tabela separada, e não como texto dentro de cidade, para evitar inconsistências de digitação e permitir que o dropdown cascata (estado → cidade → bairros) funcione de forma limpa. O Brasil tem 27 estados fixos — normalizar essa informação é a escolha natural.

A cidade pertence a um estado. Cidades de estados diferentes podem ter o mesmo nome (por exemplo, "Itapetinga" existe em mais de um estado), então a unicidade é garantida pela combinação de estado + slug da cidade.

O bairro pertence a uma cidade. Cada bairro tem um nome, um slug para URLs e suas coordenadas centrais. Bairros podem ser ativados ou desativados — isso permite que, ao expandir para uma nova cidade, importemos todos os bairros de uma vez e ativemos apenas os que já verificamos.

## Cadastro do prestador

Durante o onboarding, o prestador passa por um fluxo de seleção geográfica em três passos:

Primeiro, ele seleciona o estado e a cidade onde atua. Essa informação é obrigatória e fica vinculada diretamente ao cadastro do prestador.

Em seguida, ele tem duas opções: marcar que atende a cidade toda, ou selecionar bairros específicos de uma lista.

Se ele marca "atende a cidade toda", nenhuma seleção de bairros é necessária. Essa informação é armazenada como uma flag no cadastro do prestador, e não como uma lista de todos os bairros da cidade. Isso é importante porque, se adicionarmos novos bairros à cidade no futuro, o prestador que atende a cidade toda automaticamente passa a ser encontrado nesses novos bairros — sem precisar atualizar o cadastro dele.

Se ele seleciona bairros específicos, cada bairro escolhido cria um vínculo entre o prestador e o bairro. Esse vínculo é o que a busca consulta depois.

Além dos bairros, o prestador também informa sua localização "base" — o endereço do seu estabelecimento ou residência, convertido em coordenadas. Essa informação não é usada para determinar se ele atende um bairro ou não (isso é feito pela seleção de bairros). Ela serve para ordenar os resultados: entre dois prestadores que atendem o mesmo bairro, o que tem a base mais perto do usuário aparece primeiro.

## Como funciona a busca "perto de mim"

Quando o usuário toca no botão "perto de mim", o app executa a busca em dois passos.

### Passo 1 — Descobrir o bairro do usuário

O celular envia as coordenadas GPS do usuário. O sistema calcula a distância entre esse ponto e o centroide de cada bairro ativo daquela cidade, usando a fórmula de Haversine (que calcula a distância real na superfície da Terra, não em linha reta no mapa). O bairro com o centroide mais próximo é considerado o bairro do usuário.

Esse passo é separado do segundo por três motivos. Primeiro, o resultado pode ser cacheado — as mesmas coordenadas sempre resolvem para o mesmo bairro, então buscas repetidas da mesma região não precisam refazer o cálculo. Segundo, facilita a depuração — se um usuário reportar resultados estranhos, podemos verificar para qual bairro ele foi resolvido. Terceiro, mantém cada consulta simples e testável isoladamente.

Uma limitação conhecida: um usuário na fronteira entre dois bairros será associado ao bairro cujo centroide está mais perto, que nem sempre corresponde ao bairro "real" onde ele está. Na prática, isso raramente causa problemas — o prestador a 500 metros no bairro "errado" provavelmente também atende o bairro vizinho.

### Passo 2 — Encontrar prestadores

Com o bairro do usuário identificado, o sistema busca prestadores que atendam aquele bairro. A busca retorna dois tipos de prestadores: os que marcaram "atende a cidade toda" e os que selecionaram aquele bairro específico na lista de bairros.

Os resultados são ordenados pela distância entre a localização base do prestador e a posição do usuário. Isso garante que, entre prestadores igualmente qualificados para atender o bairro, o mais próximo fisicamente apareça primeiro. Outros critérios de ordenação podem ser adicionados no futuro, como avaliação, número de reviews ou tempo de resposta.

## Limitações e evolução futura

O modelo baseado em centroides tem duas limitações conhecidas.

Bairros com formato irregular — por exemplo, um bairro longo e estreito que segue uma rodovia — podem ter o centroide distante de muitos dos seus moradores. Para bairros brasileiros, que tendem a ser relativamente compactos, isso funciona bem na maioria dos casos.

A resolução do GPS para bairro é aproximada, não exata. Em zonas limítrofes, o sistema pode associar o usuário ao bairro vizinho. Isso é um tradeoff aceitável pela simplicidade ganha.

Se qualquer uma dessas limitações se tornar uma reclamação real dos usuários, é possível adicionar polígonos ao modelo sem mudar o restante da estrutura — basta adicionar uma coluna de geometria na tabela de bairros e atualizar o primeiro passo da busca.