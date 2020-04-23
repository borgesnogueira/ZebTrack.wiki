# Introdução:
A página atual tem por objetivo explicar conceitos gerais, os quais não se resumem a apenas um arquivo. Tais conceitos podem influenciar o funcionamento de várias partes do código, daí sua importância.


# HSV
O espaço de cores [HSV](https://www.lifewire.com/what-is-hsv-in-design-1078068) é utilizado pois a informação de cor fica contida em um escalar, ao invés de um vetor. Uma dica de como funciona pode ser visto abaixo:

![HSV_cone](https://www.researchgate.net/profile/Ravindran_G/publication/321126312/figure/fig1/AS:561582682722304@1510903153364/llustration-of-the-HSV-Color-Space-B-Color-Feature-Extraction-Color-feature-is-extracted.png)

## Descontinuidade no sistema HSV
Como visto logo acima, o sistema HSV separa as cores em tom (_hue_ , ou seja, se é vermelho, roxo, laranja, etc.); saturação (_saturation_ , se a cor é mais esbranquiçada ou mais _forte_) e valor (_value_, se a cor é mais escura ou não). Vamos focar no tom, pois é com ele que vamos trabalhar. Para a [interpretação do MATLAB](https://www.mathworks.com/help/matlab/ref/rgb2hsv.html#d120e1079720), ele varia de 0 a 1, percorrendo o círculo de cores. Tais extremidades (0 e 1) representam o vermelho, e chamamos esse ponto de descontinuidade. Ou seja, um local em que a mesma cor possui valores distintos. 

Vamos supor que estamos iterando na região em que acredita-se que existe um peixe (isto é, num determinado blob), e que sua cor está próxima da cor vermelha. Por simplicidade, suponha que existam apenas 2 pixels. Ora, se o tom do primeiro for 0.1 e o tom do segundo for de 0.99 (note que ambos vermelhos, pela forma de representação do MATLAB), a sua média será de 0.545. Para o sistema isso é uma cor próxima do verde! Assim, é necessário uma forma de "driblar" esse problema. Para tanto, move-se a descontinuidade.

**_explicar como funciona o movimento da descontinuidade_**

## Por que limitar o _Value_ ?

Note que o valor numérico de _Value_ (o qual varia de 0 a 1) indica o quanto a cor fica acinzentada. A variação de _Value_ mostra se um azul é claro ou escuro, por exemplo.

Assim sendo, se o _Value_ for muito próximo de 0, os tons se tornam indistintos. Isso pode ser observado na figura acima. Logo, torna se importante explicitar-se um limite mínimo de _value_ de forma que os tons sejam diferenciáveis.