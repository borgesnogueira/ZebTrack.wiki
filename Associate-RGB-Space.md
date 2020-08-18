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

O que o usuário coloca como ```input``` e o que recebe como ```output```.

# Como funciona

explicar como funciona internamente. Lembre-se de colocar exemplos e tals.