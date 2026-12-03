# 🧑‍💻 CSS para métricas da Web

<p align="justify">
A maneira como se escreve os estilos e cria layouts pode ter grande impacto nas métricas da web. Este artigo aborda técnicas relacionadas a CSS para otimizar as WebVitals.
Essa otimização é dividida por diferentes aspectos de uma página: layout, imagens, fontes, animações e carregamento. 
</p>

### Layout
#### Inserir conteúdo no DOM
<p align="justify">
Inserir conteúdos em uma página depois que o conteúdo ao redor já foi carregado empurra todo o conteúdo pra baixo, gerando alterações no layout. Aviso de cookies e propagandas são exemplos.
</p>

##### Identificar
<p align="justify">
A auditoria "Evitar grandes mudanças do layout" do Lighthouse identifica elementos da página
</p>

##### Correção
<p align="justify">
Uma correção pode ser inclui-los no final da página usando posicionamento fixo ou absoluto.
</p>


### Imagem
#### Imagens e maior exibição de conteúdo (LCP)
<p align="justify">
As imagens são o elemento de maior exibição de conteúdo em uma página (LCP). O tempo que uma LCP é carregada determina a LCP. É importante salientar que o elemento LCP de uma página pode variar de carregamento para carregamento, dependendo do conteúdo visível ao usuário quando a página foi carregada.

![Diagrama destacando elementos da página](https://web.dev/static/articles/css-web-vitals/image/diagram-highlighting-pag-ec3a0c08181ee_856.png?hl=pt-br)

Nesse exemplo, os destacados são possíveis LCP. Para melhorar o LCP por exemplo, use CSS pro gradiente e não uma imagem.
</p>

#### Imagens e troca de layout
<p align="justify">
Os navegadores só podem determinar o tamanho de uma imagem depois que ela é carregada. Se acontecer da página ser carregada antes da imagem sem que o espaço para ela fosse reservado, haverá alteração no layout.
O ideal é utilizar em conjunto os atributos width e height na tag HTML, para reservar o espaço da imagem e CSS para controlar o tamanho da imagem.
</p>

##### Identificar
<p align="justify">
Para identificar imagens sem width e height explícitas, use a auditoria do Lighthouse "Os elementos de imagem têm largura e altura explícitas".
</p>

##### Correção
<p align="justify">
Defina os atributos width e height nessas imagens para evitar mudanças de layout.
</p>

### Fonte
<p align="justify">
As fontes podem atrasar a renderização e causar mudanças no layout. Por isso deve-se disponibilizar fontes rapidamente.
</p>

#### Renderização de texto atrasada
<p align="justify">
Por padrão, um navegador não renderiza imediatamente um elemento de texto se as fontes da Web não foram carregadas. Isso acontece para evitar um "flash de texto sem estilo". Em alguns navegadores existem um bloqueio para aguardar a fonte ser carregada, não exibindo o texto. Existem algumas propriedades para fazer o navegador mostrar o texto com outra fonte enquanto não é carregada.
</p>

#### Trocas de layout
<p align="justify">
A troca de fonte, embora seja excelente para mostrar o conteúdo rapidamente pode causar mudança de layout. Fontes diferentes possuem diferentes tamanhos.
</p>

##### Identificar
<p align="justify">
Verifique na aba Rede do DevTools e filtre por fonte. Para saber quanto tempo leva para a fonte ser solicitada veja na aba Tempo. Na aba Indicador veja a cadeia de solicitação, quanto menor melhor.
</p>

##### Correção
<p align="justify">
Fontes do GoogleFont por exemplo podem ser utilizadas usando @import ou a tag link nos metadados, usando o recurso preconnect a torna mais rápida.
</p>

### Animações
<p align="justify">
As animações afetam as WebVitals é quando alteram layout. Deve-se evitar as animações que acionam o layout e efeitos "semelhantes a animações" que movem elementos da página. As melhores práticas envolvem usar propriedades mais eficioentes como: transform, opacity e filter.
</p>

##### Identificar
<p align="justify">
A auditoria do Lighthouse "Evitar animações não compostas" pode ser útil para identificar animações com desempenho ruim.
</p>

##### Correção
<p align="justify">
Usar propriedades mais eficientes.
</p>

### CSS crítico
<p align="justify">
As folhas de estilo impedem a renderização. Isso significa que, quando o navegador encontra uma folha de estilo, ele interrompe o download de outros recursos até que a folha de estilo seja baixada e analisada. Isso pode atrasar o LCP. Para melhorar o desempenho, considere remover CSS não usado, inserir CSS essencial inline e adiar CSS não essencial.
</p>