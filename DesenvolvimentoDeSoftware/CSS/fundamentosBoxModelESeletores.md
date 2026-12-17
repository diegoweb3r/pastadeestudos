# 🧑‍💻 CSS — Fundamentos: Box Model e Seletores

## Modelo de Caixa
<p align="justify">
Todo elemento de HTML é tratado como uma caixa com 4 partes: 
<ul>
<li> Margin: Espaço externo entre a caixa e outros elementos </li>
<li> Border: Borda da caixa </li>
<li> Padding: Espaço entre o conteúdo e a borda</li>
<li> Content: Conteúdo do elemento </li>
</ul>

Exemplo: 
```
<p>I am a paragraph of text that has a few words in it.</p>

p {
  width: 100px;
  height: 50px;
  padding: 20px;
  border: 1px solid;
}
```
Esse conteúdo vai sair do elemento.
O modelo de caixa é essencial no CSS. 

### Conteúdo e dimensionamento
<p align="justify">
As caixas têm comportamento diferente com base no valor display, nas dimensões definidas e no conteúdo que contêm. O conteúdo afeta o tamanho da caixa por padrão. Pode ser controlado através do dimensionamento extrínseco ou intrínseco para permitir que o navegador tome decisões com base no tamanho do conteúdo.
O padrão dos navegadores é contabilizar o padding e borda como parte do conteúdo, aumentando seu tamanho. Para controlar melhor o tamanho, indica-se utilizar o box-sizing: border-box, passa a incluir no calculo o padding e borda.
</p>

## Seletores
<p align="justify">
Seletores são utilizados para selecionar partes especificas do HTML.

### Seletores simples
O grupo mais direto de seletores tem como alvo elementos HTML, classes e id.
<ul>
<li>Universal: [ * ] Seleciona todos os elementos</li>
<li>Tipo: [ elemento HTML ] Seleciona diretamente todos os elementos HTML correspondentes</li>
<li>Classe: [ .classe ] Seleciona todos os elementos que contenham a classe</li>
<li>ID: [ #id ] Seleciona o elemento que contenha o ID</li>
<li>Atributo: [ atributo=valor] Seleciona todos os atributos com o valor específico</li> 
</ul>

### Combinação de seletores
Existe a possibilidade ainda de combinar seletores:
<ul>
<li> ( ) Espaço: Descendente</li>
<li>(>):Filho direto</li>
<li>(+): Irmão adjacente</li>
<li>(~): Irmãos gerais</li>
</ul>

### Pseudo classes
Dentro do CSS existem as pseudo classes, que especificam um estado especial do elemento.
<ul>
<li> :hover : Quando o mouse esta sobre o elemento</li>
<li>:focus: Quando algum elemento está selecionado</li>
<li>:nth-child: Seleciona filhos específicos.</li>
</ul>

### Pseudo elementos
Cria-se elementos que não alteram o HTML. Perceba que a sintaxe é com ::.
<ul>
<li> ::before : Cria elemento debaixo do elemento selecionado</li>
<li>::after : Cria elemento acima do elemento selecionado</li>
</ul>

### Resumo seletores
#### CSS — Seletores, pseudo-classes e pseudo-elementos

##### 1. Seletores CSS

| Seletor | Categoria | Descrição | Exemplo |
|---|---|---|---|
| `*` | Universal | Seleciona todos os elementos. | `* { }` |
| `element` | Elemento | Seleciona elementos de uma tag. | `p { }` |
| `.classe` | Classe | Seleciona elementos por classe. | `.card { }` |
| `#id` | ID | Seleciona elemento pelo ID. | `#header { }` |
| `element, element` | Agrupamento | Seleciona vários elementos. | `h1, p { }` |
| `element element` | Descendente | Seleciona descendentes em qualquer nível. | `div p { }` |
| `element > element` | Filho direto | Seleciona apenas filhos diretos. | `div > p { }` |
| `element + element` | Irmão adjacente | Seleciona o próximo irmão imediato. | `h1 + p { }` |
| `element ~ element` | Irmão geral | Seleciona irmãos posteriores. | `h1 ~ p { }` |
| `[attribute]` | Atributo | Seleciona elementos que possuem o atributo. | `[disabled] { }` |
| `[attribute="value"]` | Atributo exato | Seleciona pelo valor exato. | `[type="email"] { }` |
| `[attribute^="value"]` | Começa com | Valor começa com determinado texto. | `[href^="https"] { }` |
| `[attribute$="value"]` | Termina com | Valor termina com determinado texto. | `[href$=".pdf"] { }` |
| `[attribute*="value"]` | Contém | Valor contém determinado texto. | `[class*="card"] { }` |
| `[attribute~="value"]` | Palavra exata | Contém uma palavra separada por espaços. | `[class~="card"] { }` |
| `[attribute\|="value"]` | Prefixo ou hífen | Valor igual ou iniciado pelo texto seguido de hífen. | `[lang\|="pt"] { }` |

#### 2. Pseudo-classes

##### Estados e interações

| Pseudo-classe | Descrição | Exemplo |
|---|---|---|
| `:hover` | Mouse sobre o elemento. | `button:hover { }` |
| `:active` | Elemento sendo ativado. | `button:active { }` |
| `:focus` | Elemento recebe foco. | `input:focus { }` |
| `:focus-visible` | Foco com indicação visual. | `button:focus-visible { }` |
| `:focus-within` | Elemento ou descendente recebe foco. | `form:focus-within { }` |
| `:visited` | Link já visitado. | `a:visited { }` |
| `:link` | Link não visitado. | `a:link { }` |
| `:target` | Elemento apontado por uma âncora da URL. | `section:target { }` |

#### Formulários

| Pseudo-classe | Descrição | Exemplo |
|---|---|---|
| `:checked` | Checkbox ou radio selecionado. | `input:checked { }` |
| `:disabled` | Elemento desabilitado. | `button:disabled { }` |
| `:enabled` | Elemento habilitado. | `input:enabled { }` |
| `:required` | Campo obrigatório. | `input:required { }` |
| `:optional` | Campo não obrigatório. | `input:optional { }` |
| `:valid` | Campo com valor válido. | `input:valid { }` |
| `:invalid` | Campo com valor inválido. | `input:invalid { }` |
| `:in-range` | Valor dentro do intervalo permitido. | `input:in-range { }` |
| `:out-of-range` | Valor fora do intervalo permitido. | `input:out-of-range { }` |
| `:read-only` | Campo somente para leitura. | `input:read-only { }` |
| `:read-write` | Campo editável. | `input:read-write { }` |
| `:placeholder-shown` | Placeholder está sendo exibido. | `input:placeholder-shown { }` |

#### Estrutura e posição

| Pseudo-classe | Descrição | Exemplo |
|---|---|---|
| `:first-child` | Primeiro filho do elemento pai. | `li:first-child { }` |
| `:last-child` | Último filho do elemento pai. | `li:last-child { }` |
| `:only-child` | Único filho do elemento pai. | `p:only-child { }` |
| `:nth-child(n)` | Seleciona filho pela posição. | `li:nth-child(2) { }` |
| `:nth-last-child(n)` | Posição contando do último filho. | `li:nth-last-child(2) { }` |
| `:first-of-type` | Primeiro elemento daquele tipo. | `p:first-of-type { }` |
| `:last-of-type` | Último elemento daquele tipo. | `p:last-of-type { }` |
| `:only-of-type` | Único elemento daquele tipo entre irmãos. | `p:only-of-type { }` |
| `:nth-of-type(n)` | Posição entre elementos do mesmo tipo. | `p:nth-of-type(2) { }` |
| `:nth-last-of-type(n)` | Posição entre elementos do mesmo tipo, do final. | `p:nth-last-of-type(2) { }` |
| `:empty` | Elemento sem filhos. | `div:empty { }` |
| `:root` | Raiz do documento HTML. | `:root { }` |

#### Lógica e agrupamento

| Pseudo-classe | Descrição | Exemplo |
|---|---|---|
| `:not()` | Exclui elementos que correspondem ao seletor. | `p:not(.destaque) { }` |
| `:is()` | Agrupa seletores com as mesmas regras. | `:is(h1, h2, h3) { }` |
| `:where()` | Agrupa seletores sem adicionar especificidade. | `:where(h1, h2, h3) { }` |
| `:has()` | Seleciona elemento com base em elementos relacionados ou descendentes. | `div:has(img) { }` |

### 3. Pseudo-elementos

| Pseudo-elemento | Descrição | Exemplo |
|---|---|---|
| `::before` | Insere conteúdo antes do conteúdo do elemento. | `p::before { content: "→"; }` |
| `::after` | Insere conteúdo depois do conteúdo do elemento. | `p::after { content: "✓"; }` |
| `::first-letter` | Estiliza a primeira letra. | `p::first-letter { }` |
| `::first-line` | Estiliza a primeira linha. | `p::first-line { }` |
| `::selection` | Estiliza o texto selecionado. | `p::selection { }` |
| `::placeholder` | Estiliza o texto de orientação dos campos. | `input::placeholder { }` |
| `::marker` | Estiliza os marcadores de listas. | `li::marker { }` |
| `::file-selector-button` | Estiliza o botão de seleção de arquivos. | `input::file-selector-button { }` |
| `::backdrop` | Estiliza o fundo atrás de elementos em tela cheia. | `dialog::backdrop { }` |
| `::details-content` | Representa o conteúdo expansível de `details`. | `details::details-content { }` |

#### 4. Expressões do nth-child()

| Expressão | Descrição | Exemplo |
|---|---|---|
| `:nth-child(1)` | Primeiro filho. | `li:nth-child(1)` |
| `:nth-child(2)` | Segundo filho. | `li:nth-child(2)` |
| `:nth-child(odd)` | Posições ímpares. | `li:nth-child(odd)` |
| `:nth-child(even)` | Posições pares. | `li:nth-child(even)` |
| `:nth-child(3n)` | A cada três elementos (3º, 6º, 9º...). | `li:nth-child(3n)` |
| `:nth-child(3n+1)` | 1º, 4º, 7º, 10º... | `li:nth-child(3n+1)` |
| `:nth-child(-n+3)` | Os três primeiros elementos. | `li:nth-child(-n+3)` |

#### 5. Diferenças fundamentais

| Recurso | O que seleciona? | Sintaxe |
|---|---|---|
| Seletor | Elementos HTML. | `p`, `.card`, `#menu` |
| Pseudo-classe | Estado, condição ou posição de um elemento. | `:hover`, `:first-child` |
| Pseudo-elemento | Parte específica de um elemento ou conteúdo gerado. | `::before`, `::first-letter` |

#### 6. Resumo para memorizar

| Símbolo | Significado | Exemplo |
|---|---|---|
| `*` | Todos os elementos. | `*` |
| `.` | Classe. | `.container` |
| `#` | ID. | `#header` |
| `:` | Pseudo-classe. | `:hover` |
| `::` | Pseudo-elemento. | `::before` |
| Espaço | Descendente. | `div p` |
| `>` | Filho direto. | `div > p` |
| `+` | Próximo irmão. | `h1 + p` |
| `~` | Irmãos posteriores. | `h1 ~ p` |
| `,` | Agrupamento. | `h1, h2` |

**Atenção:** pseudo-classes identificam estados ou condições de elementos; pseudo-elementos permitem estilizar partes específicas ou criar conteúdo visual.


## Cascata
A cascata é o algoritmo que o navegador usa para decidir qual estilo aplicar, quando duas ou mais disputam o mesmo elemento. O navegador avalia o conflito e aplica uma ordem:
| **Ordem** | **Critério** | **O que significa** |
|---|---|---|
| **1º** | **Origem e `!important`** | Estilos do navegador (*user-agent*) vs. estilos do autor (você). Uma declaração com `!important` tem prioridade sobre declarações normais. |
| **2º** | **Especificidade** | Seletores mais específicos vencem seletores mais genéricos (ex.: `.card` vence `div`). |
| **3º** | **Ordem no código** | Em caso de empate na especificidade e nos critérios anteriores, vence a regra declarada **por último** no arquivo CSS. |

## Especificidade
É a pontuação de um seletor, quanto mais especifico for o alvo, maior a pontuação, calculada como uma trinca:
| **Nível** | **Tipo de seletor** | **Exemplo** | **Peso** |
|---|---|---|---|
| **Estilo inline** | Atributo `style=""` no HTML | `<p style="color: red">` | Maior que os seletores abaixo |
| **A (ID)** | Seletores de ID | `#cabecalho` | `(1, 0, 0)` |
| **B (Classe)** | Classes, atributos e pseudo-classes | `.botao`, `[type="text"]`, `:hover` | `(0, 1, 0)` |
| **C (Elemento)** | Tags HTML e pseudo-elementos | `p`, `div`, `::before` | `(0, 0, 1)` |
| **Zero** | Seletor universal e combinadores | `*`, `>`, `+`, `~` | `(0, 0, 0)` |

## Herança
Existem propriedades que são herdadas do elemento pai: color, font-family, font-size, line-height e text-align.

## Propriedade display
Essa propriedade define como o elemento gera sua caixa no fluxo da página e como ele se comporta em relação aos vizinhos e ao Box Model.
| **Valor** | **Quebra linha?** | **Aceita width e height?** | **Como margin / padding funcionam?** | **Exemplos comuns** |
|---|---|---|---|---|
| **`block`** | Sim (ocupa toda a largura disponível por padrão) | Sim | Funcionam em todos os lados | `<div>`, `<p>`, `<h1>`, `<section>` |
| **`inline`** | Não (fica na mesma linha do texto) | **Não** | `left`/`right` funcionam; `top`/`bottom` não empurram outros elementos | `<span>`, `<a>`, `<strong>` |
| **`inline-block`** | Não (fica na mesma linha) | **Sim** | Funcionam em todos os lados | Botões, badges, ícones lado a lado |
| **`none`** | — | — | Remove o elemento do layout (não ocupa espaço) | Modais fechados, menus ocultos |

</p>