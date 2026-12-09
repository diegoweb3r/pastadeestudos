## Capítulo 02 - Conceitos de computação e computadores
### 2.1 Origens da Computação
#### 2.1.1 A necessidade de calcular
<p align="justify">
A capacidade do ser humano em realizar cálculos surgiu com sua habilidade de se comunicar com mais precisão e foi evoluindo até surgir a escrita.
</p>

#### 2.1.2 O desenvolvimento de sistema de numeração
<p align="justify">
Ainda falando de evolução, os seres humanos ja comercializavam seus itens antes de aprender a escrever, mas com o surgimento da escrita, começaram a registrar esse comercio, e para representar quantidades envolvidas, criaram um sistema de numeração. Até hoje, utiliza-se o decimal, em razão dos cálculos utilizando os dedos. A falha desse sistema é a dificuldade de calcular números grandes. Outros métodos representativos foram criados, como os números romanos. Os romanos criaram também o ábaco, dispositivo para realizar cálculos numéricos. Existiram muitos modelos de representar números e maneiras de se realizar cálculos.
</p>

### 2.2 A evolução dos computadores
#### 2.2.1 Geração zero
<p align="justify">
Com o iluminismo e após o surgimento do cálculo, e das tentativas de definir uma linguagem matemática universal, surgiram os primeiros dispositivos mecânicos de cálculo. A primeira calculadora portátil se chamava Ossos de Napier e foi criada em 1612. Anos depois, foi criada a máquina analítica, tinha como principio básico a programação: a máquina seria alimentada com cartões perfurados contendo instruções e dados que seriam processados por ela e foi nessa máquina que Ada Lovelace ficou conhecida como a primeira programadora da história.
</p>

#### 2.2.2 Primeira geração - computadores a válvula e relé
<p align="justify">
Os primeiros computadores eletrônicos começam a surgir na década de 1930 utilizando relés, dispositivos estilo "liga-desliga".  Essas máquinas criadas na Alemanha com organização parecida com as dos computadores modernos so foram reconhecidas mundialmente após a segunda guerra mundial. Simultaneamente nos EUA, foi criado o ABC, máquina para resolver conjuntos de equações lineares da Física. Este computador foi criado com válvulas, que funcionam como relés, mas, mais rápidos.
</p>
<p align="justify">
Em 1945 John von Neumann propôs uma arquitetura que seria seguida por todas as gerações de computadores: o conceito de programa armazenado. O computador teria memoria tanto das instruções como dos dados utilizados. Essa arquitetura dividia o computador em unidade central de processamento, memória principal e dispositivos de entrada e saída.
</p>

#### 2.2.3 Segunda geração - Computadores Transistorizados
<p align="justify">
Com a invenção do transistor em 1947, foi possível revolucionar a construção de computadores, oferecendo mais confiabilidade e velocidade que válvulas. O primeiro computador a usar essa nova invenção foi o TX 0, construído pelo MIT mas o ápice foi o CDC 6000 conseguindo realizar até 10 instruções simultaneas.
</p>

#### 2.2.4 Terceira geração - Computadores com circuitos integrados
<p align="justify">
A evolução natura do transistor foi o circuíto integrado em 1958. A principal vantagem esta no pequeno espaço, robustez a interferências elétricas e baixo consumo.
</p>

#### 2.2.5 Quarta geração - Computadores com CHIPSVLSI
<p align="justify">
A quarta geração é marcada pelos microprocessadores: um dispositivo encapsulado em um chip que possui internamente uma unidade de controle, uma unidade lógico-aritmética e uma memória interna. O primeiro micro processador foi o Intel 4004 e logo o Intel 8008 foi desenvolvido e foi utilizado no micral, o primeiro micro computador do mundo. A popularização desse dispositivo permitiu a criação dos computadores como conhecemos hoje,.
</p>

### 2.3 A representação da informação em um computador  
#### 2.3.1 A eletrônica do computador
<p align="justify">
Os circuitos eletrônicos de um computador moderno operam com sinais binários. Funcionam assim pelo baixo custo de implementação. 
</p>

#### 2.3.2 Conceito de bits e seus múltiplos
<p align="justify">
A palavra bit ou binary digit, representa de forma lógica um estado de ligado ou desligado. Convenciona-se que um bit ligado é representado por 1 e o desligado é o 0. <br>
Embora a unidade fundamental de informação do computador seja o bit, na prática utilizamos seus múltiplos, como o byte. Um byte representa o mesmo que oito bits, e para programação é o menor dado que se pode manipular. Os múltiplos de byte tbm são usados para representar as quantidades manipuladas: KB, MB e GB. <br>
Os tipos de informação manipulados pelo computador durante a execução de um programa são os dados e as instruções que operam esses dados.Na memória são sempre representados por bit. Entre os tipo de dados mais conhecidos estão os caracteres, cadeia de caracteres, imagens, sons e números.
</p>

#### 2.3.3 Caracteres e cadeias de caracteres
<p align="justify">
Os caracteres são símbolos digitados pelo usuário durante a execução de seu programa que ainda podem ser constantes presentes no texto. Envolvem letras, números decimais, símbolos especiais de operação e símbolos de controle. <br>
Na programação, para diferencias um texto de uma variável, o texto deve estar entre "". E é importante diferencias que: 1 e "1" são diferentes.
</p>

#### 2.3.4 Imagens
<p align="justify">
As imagens no computador são versões digitalizadas de imagens reais ou sintetizadas por algum software gráfico. As imagens no computador são formada por pixels, que são a menor parte de uma imagem. Cada pixel é representada por três números binários com oito bits cada, e cada um desses bytes representam uma intensidade de vermelho, azul e verde.
</p>

#### 2.3.4 Sons
<p align="justify">
Da mesma forma que as imagens, sons são informações analógicas contínuas e isso torna difícil o armazenamento nos computadores. O sinal de som é capturador via mecanismos de entrada conectado a placa de som, esse sinal é amostrado, opu seja, coletado amostras. Na sequencia, cada amplitude amostrada é atribuído um valor binário correspondente.
</p>

### 2.4 A arquitetura de um computador
<p align="justify">
A arquitetura de um computador representa a maneira na qual seus componentes são organizados. A arquitetura Von Neumann surgiu em virtude de seu criador, que em 1946, definiu as unidades funcionais básicas para o projeto do computador IAS. As unidades funcionais são
<ul>
<li>UCP(Unidade Central de Processamento) ou CPU (Central processing unit): representada atualmente por um microprocessador e sua função é executar programas armazenados na memória principal. A memoria principal, ou, RAM, representa a memória volátil utilizada para armazenar instruções e dados de um programa.
<li>Caminho (bus): representa uma fiação e seu propósito é transmitir dados, que podem ser endereços de áreas de memória, dados de um programa armazenados na memória e sinais de controle.
<li>Dispositivos de entrada e saída: representa interfaces para o dispositivo de entrada e saída, como mouses e teclados.
</p>

### 2.5 Funcionamento da CPU na execução dos programas
<p align="justify">
A CPU é responsável pera execução dos programas e pelo controle dos outros componentes, como os periféricos de entrada e saída. A CPU é internamente composta pelas seguintes unidades funcionais:
<li>Unidade de controle (UC): responsável pela busca de instruções na memória principal
<li>Unidade lógico-aritmética (ULA): responsável pela execução das operações aritméticas e pela execução das instruções provindas da memória principal.
<li>Conjunto de registradores: representa uma pequena memória que serve para armazenar resultados temporários e algumas informações de controle. Os registradores possuem normalmente um tamanho fixo em bits e por estarem situados internamente á CPU, são muitos mais rápidos que a memória principal.
A organização interna da CPU é representada principalmente pelo seu caminho de dados. Esse caminho indica o fluxo de dados que ocorre internamente na CPU.
</p>

### 2.6 Projeto lógico na construção de programas
<p align="justify">
Um programa é, para o computador, um conjunto de instruções de máquina armazenada em memória. Muitas dessas instruções são construídas em linguagem de alto nível, mais parecidas com a dos seres humanos.<br>
O processo de construção de um programa é iniciado pela ideias que se tem a respeito do problema a ser resolvido. Depois é feita um planejamento e o projeto lógico. Após, deve-se traduzir o projeto lógico a uma linguagem de programação escolhida. Escrito o programa, ele é submetido ao compilador, que traduz a linguagem para as lidas pelas máquinas.<br>
O projeto lógico representa o programa em seu nível mais alto, os algoritmos que serão implementados são representados por gráfico, fluxogramas e independem de linguagem de programação.

</p>