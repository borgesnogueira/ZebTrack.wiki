# Funções encontradas nesse arquivo
1. blob_colours
2. transformada_HSV

# Introdução

# Como usar

O usuário define o ```frame``` a ser analizado, além de passar algumas saídas da função ```extractnblobs``` (são essas ```cs```, ```cy```, ```radius```, ```boundingbox```, ```ndetect``` - a qual é a quantidade de blobs detectados, aparentemente- e ```wframe_log```). As variáveis ```l``` e ```c```indicam as dimensões da tela (largura e comprimento). Por fim, a variável ```Intensidade``` indica limiares para _Value_. Caso deseje saber mais, a página [Observações Gerais](https://github.com/borgesnogueira/ZebTrack/wiki/Observa%C3%A7%C3%B5es-Gerais) trata-se do porquê limitar o _Value_. 

A função retorna as médias das cores encontradas para cada _blob_ no frame inserido.


# Como funciona

## Alocamento e inicialização de algumas variáveis

O início do código se dá com o alocamento de algumas variáveis: ```cor_atual```, que irá receber as cores médias dos _blobs_ e ```mediaFrameIndividual```, a qual é auxiliar no processo de cálcula dessa média.

O frame, então representado no espaço de cores RGB, é convertido para o espaço HSV.

## Loop: para cada blob

O primeiro passo é alocar-se as variáveis para serem usadas no tratamento da descontinuidade das cores no sistema HSV. São elas: ```amostrando```, ```conta_amostrando```, ```quad14```, ```quad23```, ```quad_usado``` e ```sizeOfBlob```.

### Percorrendo a _bounding box_

##

Logo após o mencionado cálculo, tira-se o valor médio da cor encontrada: mediaFrameIndividual = mediaFrameIndividual/sizeOfBlob; e atribui esse valor a ```cor_atual(k)``` de forma que na posição ```k``` está atribuído o valor médio da cor calculada no k-ésimo blob. Por fim, prepara-se a variável auxiliar pra recomeçar o processo: ```mediaFrameIndividual = 0;```.
