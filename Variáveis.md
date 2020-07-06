# ```extractnblobs```
|variaveis|função|
|:---:|:---:|
|boundingbox|vetor que vem de stats(i).BoundingBox com as coordenadas [x0 y0 w(width) h(height)] onde x0 e y0 são as coordenadas do canto superior esquerdo das bounding boxes dos blobs ([h w] seriam as dimensões da bounding box enquanto matriz!). É oriundo da função [regionprops](https://uk.mathworks.com/help/images/ref/regionprops.html).|