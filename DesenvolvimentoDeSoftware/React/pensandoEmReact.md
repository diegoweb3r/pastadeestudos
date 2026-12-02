# 🧑‍💻 Pensando em  React
<p align="justify">
React pode mudar a maneira de pensar. Primeiro divide-se as partes dos design em componentes, em seguida, descreve os estados visuais para cada um dos componentes e finalmente os conecta para que os dados fluam entre eles.
</p>

---

## Protótipo
<p align="justify">
Imagine que receberemos uma API JSON e um protótipo pronto. 
A API JSON retorna algo como:

```
[
  { category: "Fruits", price: "$1", stocked: true, name: "Apple" },
  { category: "Fruits", price: "$1", stocked: true, name: "Dragonfruit" },
  { category: "Fruits", price: "$2", stocked: false, name: "Passionfruit" },
  { category: "Vegetables", price: "$2", stocked: true, name: "Spinach" },
  { category: "Vegetables", price: "$4", stocked: false, name: "Pumpkin" },
  { category: "Vegetables", price: "$1", stocked: true, name: "Peas" }
] 
```

E o protótipo:

![Thinking in React](https://react.dev/images/docs/s_thinking-in-react_ui.png)


### Passo 01
Desenhar cada caixa ao redor de cada componente e nomeando-as. A depender da experiência pode-se pensar em dividir projeto em componentes em diferentes maneiras:
<ul>
<li>Programação: utilize as mesmas técnicas para decidir se cria nova função ou objeto. Uma dessas técnicas é a separação de responsabilidades, ou seja, cada componente deve se preocupar com apenas uma coisa.</li>
<li>CSS: considere para que você criaria seletores de classe.</li>
<li>Design: considere como você organizaria as camadas no design</li>
</ul>

JSONs bem estruturados se mapeia naturalmente à estrutura de componentes da sua interface de usuário. Isso ocorre porque a interface e os modelos de dados geralmente compartilham da mesma arquitetura de informação.
No exemplo, vamos dividir em 5 partes:

![Thinking in React - UI Outline](https://react.dev/images/docs/s_thinking-in-react_ui_outline.png)

<ul>
  <li><code>FilterableProductTable</code> (cinza): contém o aplicativo completo.</li>
  <li><code>SearchBar</code> (azul): recebe a entrada do usuário.</li>
  <li><code>ProductTable</code> (lavanda): exibe e filtra a lista de acordo com a entrada do usuário.</li>
  <li><code>ProductCategoryRow</code> (verde): exibe um título para cada categoria.</li>
  <li><code>ProductRow</code> (amarelo): exibe uma linha para cada produto.</li>
</ul>

Depois de identificar os componentes, vamos organizar com hierarquia:
<ul>
  <li><code>FilterableProductTable</code>
    <ul>
      <li><code>SearchBar</code></li>
      <li><code>ProductTable</code>
        <ul>
          <li><code>ProductCategoryRow</code></li>
          <li><code>ProductRow</code></li>
        </ul>
      </li>
    </ul>
  </li>
</ul>



### Passo 02
<p align="justify">
Ja tendo a separação dos componentes e a hierarquia a maneira mais fácil é criar uma versão que renderize a interface a partir do modelo de dados sem adicionar interatividade. Montar o modelo estático primeiro e depois a interatividade.
Para criar a versão estática precisamos criar os componentes que reutilizem outros componentes e passem seus dados usando props. As props são uma forma de passar dados entre componente pai e filho. O ideal é construir de cima para baixo começando pelo componente mais alto da hierarquia.
Ao criar os componentes, tem-se uma biblioteca de componentes reutilizáveis.

```
function ProductCategoryRow({ category }) {
  return (
    <tr>
      <th colSpan="2">
        {category}
      </th>
    </tr>
  );
}

function ProductRow({ product }) {
  const name = product.stocked ? product.name :
    <span style={{ color: 'red' }}>
      {product.name}
    </span>;

  return (
    <tr>
      <td>{name}</td>
      <td>{product.price}</td>
    </tr>
  );
}

function ProductTable({ products }) {
  const rows = [];
  let lastCategory = null;

  products.forEach((product) => {
    if (product.category !== lastCategory) {
      rows.push(
        <ProductCategoryRow
          category={product.category}
          key={product.category} />
      );
    }
    rows.push(
      <ProductRow
        product={product}
        key={product.name} />
    );
    lastCategory = product.category;
  });

  return (
    <table>
      <thead>
        <tr>
          <th>Name</th>
          <th>Price</th>
        </tr>
      </thead>
      <tbody>{rows}</tbody>
    </table>
  );
}

function SearchBar() {
  return (
    <form>
      <input type="text" placeholder="Search..." />
      <label>
        <input type="checkbox" />
        {' '}
        Only show products in stock
      </label>
    </form>
  );
}

function FilterableProductTable({ products }) {
  return (
    <div>
      <SearchBar />
      <ProductTable products={products} />
    </div>
  );
}

const PRODUCTS = [
  {category: "Fruits", price: "$1", stocked: true, name: "Apple"},
  {category: "Fruits", price: "$1", stocked: true, name: "Dragonfruit"},
  {category: "Fruits", price: "$2", stocked: false, name: "Passionfruit"},
  {category: "Vegetables", price: "$2", stocked: true, name: "Spinach"},
  {category: "Vegetables", price: "$4", stocked: false, name: "Pumpkin"},
  {category: "Vegetables", price: "$1", stocked: true, name: "Peas"}
];

export default function App() {
  return <FilterableProductTable products={PRODUCTS} />;
}
```

### Passo 03
Para tornar a interface interativa, devemos usar o estado. Considere o estado como um conjunto mínimo de dados variáveis que seu aplicativo precisa armazenar. O princípio mais importante para estrutura-lo é manter DRY (don't repeat yourself).
https://react.dev/learn/thinking-in-react
</p>