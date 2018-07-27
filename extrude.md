Essa instrução ([[extrude]] \[X\], \[Y\], \[Z\], \[R\]) irá solificar se e somente se o caminho estiver completamente fechado (não podendo ter nenhuma abertura no seu caminho. Ex: figuras geométricas) e não tiver cruzado com um outro caminho já feito. Satisfeitas essas duas condições, a solidificação ocorrerá em cada um dos eixos informados com valor diferente de zero nos parâmetros do comando, projetando-se por uma determinada quantidade de unidades (também informado como parâmetro)

Por exemplo, considere o caminho correspondente a um quadrado de lados de tamanho 3. Ao Utilizar a instrução `extrude 0, 0, 1, 5`, a solidificação aconteceu no eixo Z, projetando-se 5 unidades naquele sentido e preenchendo-se o interior do objeto. No caso, isso resultará em um cubo com 3 de altura, 3 de largura e 5 de profundidade.
	
```
moveto 0, 0, 0
move 3
yaw 90
move 3
yaw 90
move 3
yaw 90
move 3
extrude 0, 0, 1, 5
``` 

Veja outro exemplo, agora com um triângulo equilátero, de lados de tamanho 5 e que, ao ser solidificado, terá profundidade 2.

```
moveto 0, 0, 0
move 5
yaw 60
move 5
yaw 60
move 5
extrude 0, 0, 1, 2
```