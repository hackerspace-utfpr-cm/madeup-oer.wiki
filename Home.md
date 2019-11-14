A linguagem definida pelo MadeUp permite a criação de objetos 3D a partir do tracejamento de caminhos em um espaço de três dimensões e a execução de solidificações desses caminhos. O dispositivo que faz e traceja os caminhos está, inicialmente, localizado no centro desse espaço 3D e ele deve ser movimentado para a criação de caminhos. No MadeUp, esse dispositivo é representado por uma seta, inicialmente apontando para o norte do espaço.

Os comandos mais básicos da linguagem contemplam a movimentação e a orientação no espaço 3D em que o desenho está sendo realizado. Os comandos para movimentação são:
* [[move]]: movimenta o dispositivo de acordo com a orientação atual, tracejando um caminho.
* [[moveto]]: movimenta o dispositivo para um ponto específico do espaço 3D, mas sem tracejar um caminho.
* [[movex]]:

Para a orientação no espaço 3D, são necessários três comandos. Para exemplificar, considere sua cabeça.
* [[yaw]]: movimento de "guinada", no sentido "horizontal" (similar ao balançar a cabeça para dizer "não").
* [[pitch]]: movimento de "arfagem", no sentido "vertical" (similar ao balançar a cabeça para dizer "sim").
* [[roll]]: movimento de rotação (similar ao balançar a cabeça para dizer "talvez").

A criação de desenhos mais complexos geralmente requer o armazenamento temporário de valores e a repetição de instruções com determinados padrões. Para isso, podemos utilizar [[variáveis|variável]] e instruções de repetição. As instruções de repetição são:
* [[if]]: executa um conjunto de comandos condicionamente.
* [[repeat]], [[repeat around]], [[while]] e [[for]]: repetem um conjunto de comandos.

Quando deixamos o caminho ao movimentar com a seta, esse caminho é nada mais que uma linha usada como base para a solidificação. Caso não solidifiquemos o caminho, não teremos um objeto. As instruções de solidificação são:
* [[box]] ou [[boxes]]
* [[dowel]]
* [[echo]]
* [[extrude]]
* [[forget]]
* [[loft]]
* [[path]]
* [[polygon]]
* [[revolve]]
* [[surface]]
* [[sphere]] ou [[spheres]]
* [[transform]]
* [[tube]]

O comportamento das instruções para solidificação é definido pelos parâmetros específicos de cada instrução e pelo valor das variáveis globais do Madeup. Podemos alterar o valor dessas variáveis, similarmente à uma variável criada para uso específico no programa: 
* [[.radius]]
* [[.innerRadius]]
* [[.outerRadius]]
* [[.rgb]]
* [[nsides]]
* [[pi]]
* [[e]]

Outros comandos que podem ser úteis, principalmente em projetos mais avançados, são os realizados com vetores (arrays):
* [[construction]]
* [[operations]]
* [[magnitude]]
* [[dot]]
* [[cross]]
* [[normalize]]
* [[size]]

Diversas operações lógicas e matemáticas também são suportadas:
* Operações trigonométricas: [[sin]], [[cos]], [[tan]], [[asin]], [[acos]], [[atan]]
* Operações lógicas: [[not]], [[and]], [[or]]
* [[random]]
* [[log]]
* [[sign]]
* [[abs]]

Outros comandos suportados:
* [[center]]
* [[fracture]]
* [[where]]
* [[dilate]]
* [[rotate]]
* [[scale]]
* [[translate]]
* [[identity]]
* [[reframe]]
* [[push]]
* [[pop]]
* [[coalesce]]
* [[reverse]]
* [[print]]
* [[debug]]

Comandos e parâmetros que gostaríamos de ter:
* [[infill]]
* [[support structure]]