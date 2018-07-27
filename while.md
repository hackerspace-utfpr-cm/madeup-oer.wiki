A instrução `while [CONDIÇÃO] [COMANDOS] end` permite a repetição condicional de um conjunto de comandos. Ele funciona da seguinte forma: primeiro, é verificada a satisfação da condição especificada; caso satisfeito, a sequência de comandos aninhada é executada. Caso a condição não seja satisfeito, a instrução (e o laço de repetição) é encerrada.

Considere o exemplo a seguir. O trecho de código apresenta a estrutura de um while e funcionará da seguinte maneira: executará as instruções entre o while e o end enquanto o valor de x for menor do que 10. Nota-se que o valor de x foi usado como um contador, que começa em 0 e vai aumentando de 1 em 1 até chegar no valor de 10, logo, se formos usar alguma variável como contador(como no caso acima), sempre temos que fazer uma operação com ela, seja de soma, subtração, divisão ou multiplicação(no nosso caso foi a operação de soma, x = x+1), caso essa operação não seja executada, entraríamos num laço de repetição infinito, já que a condição que foi imposta nunca se altera e será sempre verdadeira.

```
x = 0
while x < 10
	move 1
	yaw 10
	x = x+1
end
```
