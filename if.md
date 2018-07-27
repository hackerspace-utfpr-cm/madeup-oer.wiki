A instrução `if [CONDIÇÃO] [COMANDOS] end` é uma instrução que permite a execução condicional de um conjunto de comandos. Caso a condição, definida pelo programador, seja satisfeito, o conjunto de comandos aninhados no if será executada.

Também exista a instrução `if [CONDIÇÃO] [COMANDOS_1] else [COMANDOS_2] end`. Ela funciona de forma similar, diferenciando-se por executar o segundo conjunto de comandos caso a condição não tenha sido satisfeita.

O trecho de código abaixo mostra um exemplo de uso do `if else`. Se a nossa variável `x` for maior que 10 (por exemplo, se x tiver o valor 11), então executará a instrução de mover 10 unidades na direção em que a seta aponta e depois irá rotacionar 90 graus para a direita. Caso a variável x for menor ou igual a 10 (por exemplo, se x tiver o valor 9), então executará a instrução de mover 3 unidades na direção em que a seta aponta e depois irá rotacionar 45 graus para a direita.

```
if x > 10
	move 10
	yaw 90
else
	move 3
	yaw 45
end
```