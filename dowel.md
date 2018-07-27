Essa instrução irá gerar uma solidificação em torno do caminho marcado, com um raio definido pela váriavel [[.radius]] e número de lados definido pela váriavel [[nsides]]. Embora defina-se um raio, sugerindo uma solidificação circular ao redor do caminho, o que ocorre de fato é uma solidificação poligonal, em que cada lado do polígono inicia e termina no radio estabelecido pela circunferência de raio [[.radius]].

Por exemplo, se sua váriavel [[nsides]] estiver com o valor 4, a solidificação com o comando [[dowel]] solidificará o caminho com um objeto que tem 4 lados. Imaginando um corte ortogonal do sólido formado, temos um quadrado inscrito em um círculo. No caso, se o círculo possui radio [[.radius]], o lado do quadrado terá tamanho [[.radious]] * \sqrt{2}.

```
move 10
.radius = 10
nsides = 4
dowel
```

Observe também que, quanto maior o valor do [[nsides]], mais o polígono será semelhante a um círculo.

```
move 10
.radius = 10
nsides = 100
dowel
```