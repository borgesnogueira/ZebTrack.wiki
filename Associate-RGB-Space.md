# Funções encontradas nesse arquivo:
1. ```associate_rgb_space```

# Introdução

Dar uma ideia do que levou a construir esse código (histórico). Base teórica e tals


# Como usar

Após se executar ```calcula_centroids_cov_rgb.m``` e estimar-se os centróides das nuvens de pontos, coleta-se a variável resultante ```centroids```. Dado que queremos determinar, para cada _frame_, a qual centroide cada cor média de _blob_ "pertence", após executarmos ```blob_colours_2.m```, coleta-se a variável resultante ```avg_vector```.

Passa-se as variáveis para o código em questão:
```matlab
points_index = associate_rgb_space(avg_vector,centroids)
```
e ele retorna um _datatype vector_. Para cada ponto em ```avg_vector``` (cada linha é uma amostra - ponto -, e cada coluna se refere a um canal - RGB) é atribuído um _label_, referente ao centróide mais próximo.

Por exemplo, suponha dois centróides:
```matlab
centroids =
72.8047 22.3412 30.9006
23.3055 25.0995 57.2719
```
e três pontos a serem verificados:
```matlab
cell2mat(avg_vector) = 
22 28.5 58.05
52 24.0 25
0  0    0
```
Ao executarmos o algoritmo, teremos o seguinte resultado:
```matlab
points_index=
2
1
2
```
Isso implica a seguinte associação:

_[22 28.5 58.05] está mais próximo do centróide [23.3055 25.0995 57.2719]_

_[52 24.0 25] está mais próximo do centróide [72.8047 22.3412 30.9006]_

_[0 0 0] está mais próximo do centróide [23.3055 25.0995 57.2719]_ 


# Como funciona

A primeira etapa do código é transformar o _data type_ do parâmetro ```bc2_avg_vector``` de ```cell``` para ```vector```. 

Após concluída essa etapa, calcula-se a distância euclidiana entre todos os pontos a serem avaliados e todos os centróides, executando o comando ```pdist2()```. O resultado é armazenado em _D_. Da forma como o comando está sendo executado, o _elemento i,j_ da matriz D é a distância entre o ponto i e o centróide j. 

Note que, por atribuirmos o _label_ do centróide mais próximo a cada um dos pontos, queremos determinar qual coluna possui menor valor pra cada linha. Para tanto, inverte-se a matriz D e executa-se ```min(D)```. Os índices dos menores valores é atribuído a I.

Por fim, atribui-se a variável de retorno ```points_index``` a inversa de I.

# Referências:
* [Como achar as distâncias entre pontos - Fórum MATLAB](https://www.mathworks.com/matlabcentral/answers/336634-how-to-find-euclidean-distance-between-one-vector-and-many-other-vectors)
* [Comando MATLAB para calcular as distâncias entre pontos](https://www.mathworks.com/help/stats/pdist2.html)
* [Comando MATLAB para calcular os menores elementos de uma matriz](https://www.mathworks.com/help/matlab/ref/min.html)