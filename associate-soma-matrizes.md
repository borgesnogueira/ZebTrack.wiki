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

A primeira etapa do código é transformar o data type do parâmetro bc2_avg_vector de cell para vector.

Após concluída essa etapa, calcula-se a distância euclidiana entre todos os pontos a serem avaliados e todos os centróides, executando o comando pdist2(). O resultado é armazenado em ```D_cores```. Da forma como o comando está sendo executado, o elemento i,j da matriz ```D_cores``` é a distância entre o ponto RGB _i_ e o centróide _j_.

Aloca-se na variável ```centroides_boundingbox``` uma matriz cujas colunas são as variáveis ```cx``` e ```cy```. Na variável ```pontos_anteriores_imagem``` a matriz composta por ```px_ant``` e ```py_ant```.

Após concluída essa etapa, calcula-se a distância euclidiana entre todos os pontos anteriores e todos os centróides das _boundigbox_, executando o comando pdist2(). O resultado é armazenado em ```D_imagem```. Da forma como o comando está sendo executado, o elemento i,j da matriz ```D_cores``` é a distância entre o centróide da _boundingbox i_ e o ponto anterior _j_.

Define-se uma matriz ```D``` como a soma de ```D_cores``` e ```D_imagem```. Aplica-se a função ```min(D,[],1)``` de forma a descobrir os menores valores entre as colunas. Por que assim? Lembre-se que queremos descobrir qual _boundingbox_ gera menos variação em relação ao _frame_ anterior (ou seja, maior proximidade na imagem e cor mais adequada). Para isso, precisamos identificar qual é o elemento para cada coluna. O resultado da aplicação da função de mínimo é registrado na variável I.

Ora, a variável I indica quais linhas de ```centroides_boundingbox``` são as melhores estimativas das posições atuais dos peixes. Guarda-se esses valores em ```centroides_escolhidos```.

A primeira coluna de ```centroides_escolhidos``` é armazenada em ```pxn``` e a segunda em ```pyn```.