# Funções encontradas nesse arquivo:
1. ```associate_soma_matrizes```

# Introdução

O nosso objetivo é melhorar a associação _blob-peixe_, certo? Para tanto, podemos imaginar o seguinte cenário: dois peixes que se movem para posições próximas, e se encontram sob uma iluminação diferente. O processamento do ```extractnblobs``` gera  os blobs, e precisamos selecionar aqueles que melhor estimam as novas localizações do animal (```pxn```/```pyn```). 

Como é dito na documentação do [```blob_colours_2```](https://github.com/borgesnogueira/ZebTrack/wiki/Blob-Colours-2), o conceito de cor é introduzido como proposta de melhoria. Utiliza-se o [```calcula_centroids_cov_rgb```](https://github.com/borgesnogueira/ZebTrack/wiki/Calcula-Centroids-Cov-RGB) para se identificar cores médias de cada peixe, no espaço RGB.

Após aplicarmos ```blob_colours_2```, possuímos a listagem das cores identificadas para cada _blob_ (vamos chamar variável ```bc_2```).

> Ora, vamos supor que de um quadro a outro a iluminação não varia bruscamente (ou seja, não existem variações de intensidade capazes de mesclar as cores), e que cada peixe não está demasiado distante de suas posições anteriores. Assim sendo, podemos supor que a localização anterior do peixe (tomando apenas um como exemplo) está mais próxima do _blob_ correto (dentre todos) e que a coloração do _blob_ se encontra mais próxima, no espaço RGB, do centróide relacionado ao peixe correto. A implicação prática dessa consequência é que, se formos capazes de definir duas matrizes específicas (uma que computa a distância entre as posições anteriores dos peixes e os _blobs_ encontrados; e outra que computa a distância entre as cores estimadas dos blobs e os centróides RGB), a soma de ambas gera uma matriz que indica os _blobs_ que melhor estimam a nova posição dos peixes.

Ok, mas como definir tais matrizes? Note que existem, por definição, tantos centróides quanto animais. A quantidade de _blobs_ é uma característica do _frame_ em questão. Isso implica que é possível computar matrizes de distâncias que possuem as dimensões corretas, de forma a serem somadas.

# Como usar

O usuário define como ```input``` os seguintes valores:
* ```bc2_avg_vector```: a saída do ```blob_colours_2``` (as cores encontradas para cada blob). Um _datatype cell_ com formato _#blobs x 3_ ;
* ```centroids```: a saída de ```calcula_centroids_cov_rgb``` (centroides das nuvens de pontos no espaço RGB). Um _datatype mat_ com formato _nanimais x 3_;
* ```cx```/```cy```: centróides das _boundingbox_, na imagem (não confundir com os centróides do espaço RGB). Dois objetos com formato _nanimais x 2_ e _datatype mat_; 
* ```px_ant```/```py_ant```: as posições em que os peixes se encontravam, no quadro anterior. Dois objetos com formato _nanimais x 2_ e _datatype mat_. 

O código retorna as estimativas das posições: ```pxn```/```pyn```. Dois  objetos com formato _nanimais x 2_ e _datatype mat_.

# Como funciona

explicar como funciona internamente. Lembre-se de colocar exemplos e tals.