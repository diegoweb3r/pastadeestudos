# 🧑‍💻 Tipos de dados
<p align="justify">
Um valor em JS é sempre um tipo de dado. Existem basicamente oito tipos de dados:

### Number
O número em JS representa tanto números inteiros como os floatings. Podemos usar varias operações com números: soma, divisão, multiplicação e subtração.
Além dos números comuns, temos os númericos especiais: NaN (Not a Number), Infinity e -Infinity. Importante entender que NaN é um erro. Dentro do JS podemos fazer qualquer operação, o programa não "morre" por conta de um erro, podendo gerar talvez um NaN, por exemplo: somar strings e dividir por ex.

### BigInt
Para número muito grandes, utilizamos o tipo de dado BigInt. O number acomoda somente números até (2^53-1).

### String
Uma string em JS precisa estar dentro de aspas duplas, simples ou crases. Aspas duplas e simples são strings simples, já a crase permite juntas varias strings e incluir com expressões utilizando variáveis por exemplo. String geralmente são letras, mas nao raro é visto números como strings.

### Boolean
Tipo booleano representa somente dois valores: "verdadeiro" ou "falso".

### Null
O tipo especial nulo não representa nenhum dos acima. Representa um espaço que existe mas vazio.

### Undefined
O tipo especial indefinido também é vazio. É uma variável sem valor, ou seja, ainda não atribuída.

### Objects and Symbols
O objeto é especial. Enquanto todos os outros são chamados primitivos por causa que seus valores só podem receber uma coisa, um objeto pode receber várias informações. Símbolos são usados para criar um identificador único para o objeto.

### Operador typeof
Retorna o tipo da variável. Ótimo para checagem.
</p>

