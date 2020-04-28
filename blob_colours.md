# Funções encontradas nesse arquivo
1. blob_colours
2. transformada_HSV

# Introdução

Até antes da existência do reconhecimento via proximidade de cor, o Zebtrack reconhecia os peixes ao localizar os blobs e associá-los com os indivíduos mais próximos. De forma a refinar essa associação, utilizava-se uma "previsão" da posição dos peixes no próximo momento. Isso é passível de falha, pois os animais podem se movimentar de forma a confundir o software.

Um desses movimentos é quando os peixes se deslocam em retas concorrentes. No ponto de encontro das retas eles não prosseguem, mas se desviam. Isso faz com que o software troque as labels relativas a cada animal.

Assim se torna necessário uma forma de diferenciar os indivíduos. Dentre algumas possibilidades, utilizaremos um [critério de cor](https://github.com/borgesnogueira/ZebTrack/wiki/Crit%C3%A9rio-de-cor:-m%C3%A9dias-e-vari%C3%A2ncias). 

Quando foi criado, o propóstito do ```blob_colours``` era ser uma função auxiliar do ```calculaMediaVarianciaHSV``` (inclusive muitas coisas são repetidas entre as duas funções). Mas acabou se tornando redundante, pois a função ```calculaMediaVarianciaHSV```possui os mesmo cálculos que ```blob_colours```. Assim, ```blob_colours``` se tornou útil para **_falta colocar para que é utilizado_**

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

No momento de percorrer a _Bounding Box_, iremos adequar a variável responsável por guardar essa informação (```boundingbox```). Ora, trata-se de posições e dimensões (das boxes) em uma perspectiva discreta (pixels na tela). Entretanto, o processo que as geram retornam valores em ponto flutuante. Assim, temos que arredondar. Logo depois é necessário passar por uma operação max, min . Isto faz com que o iterador ```m = round(boundingbox(animal_k,coordenada == 2))``` comece em 1.

Dado a necessidade de se tratar a descontinuidado do _Hue_ , é necessário se realizar uma amostragem para se verificar o quadrante em que as cores recaem. Após uma dada transformada (se for necessária), soma-se o valor à média. O cerne do cômputo dos _labels_ se encontra nesse trecho. Em outras palavras: testar o quadrante (somando número arbitrário); aplicação da transformada; somar o valor à média, se não tratar-se de um valor ```NaN```.
**_Ainda não entendi o que ocorre entre as linhas 51 e 134_**

##

Logo após o mencionado cálculo, tira-se o valor médio da cor encontrada: mediaFrameIndividual = mediaFrameIndividual/sizeOfBlob; e atribui esse valor a ```cor_atual(k)``` de forma que na posição ```k``` está atribuído o valor médio da cor calculada no k-ésimo blob. Por fim, prepara-se a variável auxiliar pra recomeçar o processo: ```mediaFrameIndividual = 0;```.

## Transformada Inversa 

Devido à Transformada HSV, alguns valores podem se tornar negativos. Daí, dado que o valor numérico da tonalidade não pode ser negativo (lembre-se que o hue varia de 0 a 1), basta aplicar a transformada inversa: soma-se o valor atual (negativo) a 1.

**_atenção, o condicional precisa mudar de ```if cor_atual(k)>=0.25 && cor_atual(k)<=0.75 && cor_atual(k)<0``` para ```if cor_atual(k)>=0.25 && cor_atual(k)<=0.75 || cor_atual(k)<0```_**