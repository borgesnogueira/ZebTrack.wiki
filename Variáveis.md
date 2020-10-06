# ```extractnblobs```
|variaveis|função|
|:---:|:---:|
|boundingbox|vetor que vem de stats(i).BoundingBox com as coordenadas [x0 y0 w(width) h(height)] onde x0 e y0 são as coordenadas do canto superior esquerdo das bounding boxes dos blobs ([h w] seriam as dimensões da bounding box enquanto matriz!). É oriundo da função [regionprops](https://uk.mathworks.com/help/images/ref/regionprops.html).|
|mascara|imagem binária que indica onde deve ser processado ou não. Áreas brancas são processadas e áreas em preto não são. É criada antes do _tracking_|