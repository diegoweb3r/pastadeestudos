## Capítulo 03 - Algoritmo e suas representações
### 3.1 Revisão do conceito de algoritmo
<p align="justify">
Algoritmo é o processo de cálculo, ou resolução de um grupo de problemas, semelhantes em que se estipulam regras para obtenção do resultado. Resumindo muito: caminho para a solução de um problema
</p>

### 3.2 Aplicabilidade dos algoritmos
<p align="justify">
Existe algoritmo para todas as tarefas, independente de ela ser relacionada a um programa de computador. Em nosso cotidiano executamos toda e qualquer tarefa utilizando algoritmos. Alguns sabemos como fazer de forma natural, outros precisamos estudar para aprender.
</p>

#### 3.2.1 Exemplo não computacional de um algoritmo
<p align="justify">
Um exemplo concreto de um algoritmo que esta fora do ambiente computacional é a receita de preparar um sorvete de chocolate. A receita especifica passos que resolvem o problema da produção do sorvete:
<ul>
<li> 1. Ponha o chocolate numa tigela</li>
<li> 2. Coloque a tigela no microondas durante um minuto em potência média.</li>
<li> 3. Tire o chocolate do microondas e mexa até esfriar</li>
<li> 4. Bata no liquidificador com leite condensado e leite</li>
<li> 5. Despeje numa forma de gelo e espere congelar</li>
</ul>

</p>

#### 3.2.2 Exemplo computacional de um algoritmo
<p align="justify">
Outro exemplo concreto, mas no domínio  da matemática é o algoritmo de Eucliades (definido entre 400 a 300 AC) para determinar o máximo diviso comum entre dois números inteiros.
<ul>
<li> 1. Pedir para o usuário fornecer valores inteiros para x e y</li>
<li> 2. Enquanto y diferente de 0</li>
<li> 3. r < o resto da divisão entre x e y</li>
<li> 4. x < y </li>
<li> 5. y < r</li>
<li> 6. Fim enquanto</li>
<li> 7. Exibir para o usuário a resposta que esta em x</li>
</ul>
</p>

#### 3.3 Propriedades de um algoritmo 
<p align="justify">
Todo algoritmo possui uma série de propriedades:
<ul>
<li> Valores de entrada: Todo algoritmo deve possuir zero, uma ou mais entrada de dados.</li>
<li> Valores de saída: Todo algoritmo possuí uma ou mais saídas que simbolizam o resultado.</li>
<li> Finitude: Toda tarefa possuí, inicio, meio e fim</li>
<li> Passos elementares: Deve ser explicitado por operações elementares, sem que haja diferença de interpretação e que qualquer máquina possa executar.</li>
<li> Correção: Um algoritmo deve ser correto e deve permitir que sua execução, chegue a saída com resultado coerente com a entrada.</li>
</ul>
</p>

### 3.4 Representação de um algoritmo
<p align="justify">
Para ser útil, um algoritmo deve ser entendido da mesma forma por todos que o utilizarem. 
Existem diversas formas para formalizar e representar um algoritmo, alguns exemplos:
<ul>
<li> Fluxograma</li>
<li> Narrado</li>
<li> Pseudocódigo</li>
<li> Diagrama de Chapin</li>
</ul>
</p>

### 3.5 Diagrama de Blocos - Fluxogramas
<p align="justify">
Existem alguns tipos de representação de diagrama de blocos, explicaremos aqui o fluxograma: Diagrama de representação de um algoritmo.
Um fluxograma possui um grande apelo visual e aplicação no entendimento de processos industriais. Deve possuir um sintaxe e uma semântica bem definida. A sintaxe correta significa que precisa de uma forma correta para empregar seus elementos. Já a semântica indica como interpreta-lo. Então para criar um fluxograma que represente um algoritmo, deve-se construir cada passo usando um simbolo apropriado na norma.

#### 3.5.1 Fluxograma mínimo
O menor fluxograma não executa nada, é informativo. Todo fluxograma começa com inicio e termina com fim. O simbolo pra esses casos é o retângulo arredondado. Esses símbolos não representam nenhuma operação mas são essenciais para determinar início e fim. Os elementos do fluxograma são conectados por setas que indicam o caminho a ser seguido.

#### 3.5.2 Fluxograma com decisões sequenciais
Um fluxograma contendo apenas comandos sequencias é aquele que, a partir do símbolo de inicio, permite a execução das instruções contidas nos símbolos subsequentes. 
As variáveis existentes na fórmula anterior deverão também estar presentes na solução apresentada pelo fluxograma. Mas aqui, as variáveis tem significado diferente: representam simbolicamente espaços na memoria que serão atribuído valores. A forma para receber as variáveis é o trapézio. Outro símbolo muito utilizado é o retângulo que recebe um processo executado sem questionamento. Símbolos para exibir é o paralelograma.

#### 3.5.3 Fluxograma com comandos de decisão
Existe também uma forma específica para para decisões do algoritmo: losango. Desse simbolo partem duas setas indicando o caminho a depender do valor da expressão. O resultado dessa expressão é um valor lógico, considerando dois possíveis: verdadeiro ou falso. A convenção diz que verdadeiro no lado direito e falso no lado esquerdo.

#### 3.5.3 Fluxograma com comandos de repetição
A repetição é dada pelo caminho fechada que são do simbolo de decisão e que volta para ele. A linha de retorno deve ser desenhada imediatamente antes do símbolo de decisão.


| Símbolo | Nome | Utilidade |
| :---: | :--- | :--- |
| Oval / Elipse | Terminador | Indica o início ou o fim de um algoritmo ou processo. |
| Retângulo | Processo | Representa uma ação, operação ou instrução executada pelo algoritmo, como cálculos e atribuições. |
| Linha com seta | Linha de fluxo | Indica a direção e a sequência de execução das etapas do algoritmo. |
| Trapézio | Entrada manual | Representa a entrada de dados realizada manualmente pelo usuário, como digitar um nome ou número. |
| Paralelogramo | Exibição | Representa a saída de dados, ou seja, a apresentação de informações ao usuário. |
| Losango | Decisão | Representa uma condição que determina caminhos diferentes no fluxo, geralmente com respostas como Sim/Não ou Verdadeiro/Falso. |

</p>   
 
### 3.7 Outras representações de algoritmos
#### 3.7.1 Diagramas de Nassi-Schneidermann
<p align="justify">
São diagramas que representam o algoritmo por uma grande caixa, cujo interior é subdividido de forma conveniente a permitir o fácil entendimento do algoritmo.

![Imagem](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRUeRp2zVfmGSB6wVkcpU_sU-t0Dot6fsqjA0zgGmigHqhZSFgPSVAGWJSy&s=10)
</p>

### 3.8 Convenções para tipos de dados
<p align="justify">
Um algoritmo não indica o tipo do valor que opera. Números como 4 e 67 podem ser utilizados como inteiros ou reais, já 45,78 e 55,09 são reais. Existem caracteres, cadeia de caracteres, caracteres simples e valores lógicos. E por isso deve-se convencionar o formato desses tipos de dados.
</p>

#### 3.8.1 Números
<p align="justify">
Os números manipulados em um algoritmo pode ser inteiro ou real. Os inteiros são escritos sem separador decimal já os reais separa-se  com ponto. Números muito grande podem ser escritos em notação científica. 
</p>

#### 3.8.2 Caracteres e cadeias de caracteres
<p align="justify">
Representam uma única letra ou símbolo de texto. Os caracteres em um algoritmo são representados e limitando-os com apóstrofes. Inclui-se caracteres especiais: !@#$#$ e espaços. Em algumas linguagens existe limitação para o número de caracteres em uma cadeia, convenciona-se o limite de  255.
</p>

#### 3.8.3 Valores lógicos
<p align="justify">
Os valores lógico ou booleanos são os que representam apresentam apenas dois estados: verdadeiro ou falso. Convenciona-se o uso dos termos em ingles.
</p>


### 3.9 Convenções para os nomes de variáveis
<p align="justify">
As variáveis utilizadas devem ser escritas de modo claro, inteligível. Em por isso convenciona-se algumas regras:
<ul>
<li>Nomes com até 63 caracteres de comprimento</li>
<li>Devem ser iniciados por caractere alfabético (letra) ou _</li>
<li>Podem conter números desde que iniciados por letra</li>
<li>Além de letra, números e o _ não é aceitou nenhum outro símbolo</li>
<li>Letras fora do alfabeto ocidental não são aceitas</li>
<li>Não fará diferenciação entre maiúsculas e minúsculas</li>
</ul>
</p>

### 3.10 Convenções para as expressões
#### 3.10.1 Operação de atribuição
<p align="justify">
Atribuição é a operação que permite armazenar um valor em uma variável. Para essa operação, utiliza-se a seta a esquerda, sendo o nome da variável o escrito a esquerda e o valor a ser atribuído, escrito a direita.
</p>

#### 3.10.2 Operação aritméticas
<p align="justify">
São definidas as quatro operações aritméticas: adição, subtração, multiplicação e divisão. Dependendo dos operadores e do tipo do resultado a divisão pode ser feita de formas diferentes: divisão real, inteira ou resto da divisão inteira. Essas são consideradas operações binárias pois demandas dois operandos.
</p>

#### 3.10.3 Operação relacionais
<p align="justify">
As operações relacionais permitem efetuar comparações entre duas variáveis. Essas operações são utilizadas em estruturas condicionais e em repetitivas e todo resultado so pode ser true ou false. 
</p>

#### 3.10.4 Operação lógicas
<p align="justify">
São operações efetuadas com os valores booleanos resultando em valores booleanos. Cada operador lógico tem sua tabela verdade com not, and e or. Not significa a negação, ou seja, a inversão, já o and realiza teste simultâneo, e o or basta que uma das duas seja true. 
</p>

#### 3.10.5 Expressões
<p align="justify">
Toda expressão possuem um ou mais operandos e uma expressão com diversos operandos deve ser avaliada de acordo com a procedência dos operandos envolvidos. A ordem é: Troca de sinal > *, /, mod, div na ordem que aparecem > + e -.
Na matemática as expressões podem ser agrupada com chaves, colchetes e parênteses, mas na programação serão aceitos somente os parenteses. No caso dos operadores lógicos a ordem é not, and e or.
</p>

### 3.11 Sub-rotinas predefinidas
<p align="justify">
Pode ser necessário a utilização de operações matemáticas conhecidas como seno e logaritmo. Em princípio todas as operações necessárias poderiam ser definidas via novos algoritmos. Entretanto, a maior parte das linguagens de programação apresentam um sub conjunto de rotinas que abordam problemas básicos de matemática e cadeia de caracteres.
</p>

#### 3.11.1 Funções matemáticas 
<p align="justify">
Na tabela a seguir apresentamos funções predefinidas. Os argumentos dessas funções podem ser números reais ou inteiros e o tipo de resultado é apresentado na tabela:

| Função | Utilidade | Tipo de resultado |
|---|---|---|
| `in(x)` | Calcula o logaritmo natural de x (base e). | Número decimal |
| `exp(x)` | Calcula e elevado a x (eˣ). | Número decimal |
| `int(x)` | Retorna a parte inteira de x, descartando a parte decimal. | Inteiro |
| `frac(x)` | Retorna a parte fracionária de x. | Número decimal |
| `trunc(x)` | Remove a parte decimal, aproximando em direção a zero. | Inteiro |
| `round(x)` | Arredonda x para o inteiro mais próximo. | Inteiro |
| `sqr(x)` | Calcula o quadrado de x (x²). | Número |
| `sin(x)` | Calcula o seno de x. | Número decimal |
| `cos(x)` | Calcula o cosseno de x. | Número decimal |
| `arctan(x)` | Calcula o arco-tangente de x. | Ângulo (radianos) |
| `abs(x)` | Retorna o valor absoluto (módulo) de x. | Número não negativo |
</p>

#### 3.11.2 Funções e procedimentos para as cadeias de caracteres
<p align="justify">
As cadeias de caracteres também podem ser manipuladas. Convencionam-se as operações de cadeias de caracteres segundo a tabela:

| Operação | Significado | Exemplo |
|---|---|---|
| `length(x)` | Retorna a quantidade de caracteres de uma string. | `length("Olá")` → `3` |
| `concat(s1, s2)` | Junta duas strings em uma única string. | `concat("Bom", " dia")` → `"Bom dia"` |
| `copy(s, ini, num)` | Copia uma quantidade de caracteres de uma string, começando na posição indicada. | `copy("Computador", 1, 4)` → `"Comp"` |
| `insert(s1, s2, ini)` | Insere uma string (`s1`) dentro de outra (`s2`), na posição indicada. | `insert("Olá", " mundo", 1)` → `"Olá mundo"` |
| `pos(s1, s2)` | Retorna a posição em que uma string (`s1`) aparece dentro de outra (`s2`). | `pos("ola", "Olá, tudo bem?")` → `0` |
</p>