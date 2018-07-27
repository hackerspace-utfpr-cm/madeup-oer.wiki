A instrução `for [VARIÁVEL] in  [A]..[B] [COMANDOS] end` estabelece um laço de repetição em que o valor da variável indicada recebe o valor inicial A e é incrementada em 1 até que alcance o valor definido em B. A cada incremento, o conjunto de comandos é executado.

No trecho de código abaixo, nota-se que o parâmetro VAR recebe uma variável criada pelo programador (no caso do código acima, essa variável é x). Inicialmente x recebe o valor 0, porém, quando executamos a linha: for x in 1..10, o x vai receber o valor do primeiro parâmetro (no   caso do código acima, o valor 1). Após isso, ele irá executar as instruções entre o for e o end. Quando chegamos no end, voltamos na linha da instrução do for novamente. Quando novamente chegamos ao for, soma-se 1 a variável passando por parâmetro (x) e verifica se é maior que o segundo parâmetro (o 10), caso for maior, a execução do programa irá saltar para linha abaixo do end, caso for menor ou igual, irá executar novamente as instruções entre o for e o end.

```
x = 0
for x in 1..10
	move 10
	yaw 36
end
```

Existem variações do `for`, tais como `for VAR to A` e `for VAR through A`.