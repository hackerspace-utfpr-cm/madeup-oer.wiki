A instrução `repeat [X] [COMANDOS] end` repete a sequência de comandos aninhado no bloco X vezes. Por exemplo, o 
trecho de código abaixo funciona da seguinte maneira: executará as instruções entre o `repeat` e o `end` 4 vezes, ou seja, irá mover 3, girar 90 graus para a direita 4 vezes em consecutivo.

```
repeat 4
	move 3
	yaw 90
end
```

O trecho de código abaixo é equivalente ao de cima:

```	
move 3	
yaw 90
move 3
yaw 90
move 3
yaw 90
move 3
yaw 90
```
	
Comparando os dois códigos, observamos que o `repeat` ajuda a evitar a escrita de código repetido, poupando linhas de código e tornando o código mais simples de entender.