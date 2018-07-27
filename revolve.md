A instrução [[revolve]] \[X\], \[Y\], \[Z\], \[ANGLE]\] irá solidificar fazendo uma rotação de seu caminho. O eixo que será rotacionado é aquele definido com valor diferente de zero nos parâmetros do comando. O quanto será rotacionado é definido pelo parâmetro `ANGLE`. Considere o exemplo a seguir, que gera uma esfera oca:

```
moveto 0,0,0
repeat 180
	yaw 1
	move 0.3
end
nsides = 100
revolve 1, 0, 0, 360
```
	
Nesse exemplo, primeiramente movemos nossa seta para o centro do plano. Após isso, com o auxílio do [[repeat]], criamos um caminho em formato de meio círculo, ou seja, somente 180 graus (por isso o `repeat 180`). Posteriormente utilizamos o [[revolve]] para girar em torno do eixo X em 360 graus, configurando o parâmetro referente ao eixo X com valor diferente de zero, mantendo os demais eixos com zero e configurando o ângulo para 360.