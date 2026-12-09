# 🧑‍💻 Arquitetura de um SGBD
<p align="justify">
Sistema de Gerenciamento de Banco de Dados é um software utilizado para gerenciar banco de dados.
</p>
---

## Modelos de dados
<p align="justify">
Os modelos de dados são utilizados na descrição e na construção lógica e física de banco de dados. Os tipos de dados que têm relação entre eles e suas restrições são conhecidos como estrutura ou nível:

<ul>
    <li>Alto nível: Denominado como modelo de dados conceituais ou modelo Entidade-Relacionamento, o seu principal conceito é uma projeção dos dados com uma maior proximidade possível da visão que os usuário obtêm dele</li>
    <li>Nível lógico: traduz o modelo conceitual para uma estrutura organizada seguindo o paradigma SGBD (tabelas, colunas, chaves e relacionamentos) mas sem entrar nos detalhes de armazenamento físico.</li>
    <li>Baixo Nível: Modelo de dados de caráter físico, pois fornece uma visão detalhada da maneira em como os dados são armazenados em disco ou em um local físico.</li>
</ul>
</p>

## Esquemas
<p align="justify">
Esquema é uma estrutura lógica que organiza e agrupa objetos do banco de dados, como tabelas, views, índices, procedimentos armazenados e funções. Uma maneira simples é pensar que:
<ul>
    <li>Banco de dados: um armário</li>
    <li>Schema: uma gaveta do armário</li>
    <li>Tabela: os documentos dentro da gaveta</li>
</ul>
Assim, um banco de dados pode conter vários schemas, organizando objetos relacionados

```text
Empresa (Banco de Dados)
│
├── vendas (Schema)
│   ├── clientes (Tabela)
│   ├── pedidos (Tabela)
│   └── produtos (Tabela)
│
├── rh (Schema)
│   ├── funcionarios (Tabela)
│   ├── salarios (Tabela)
│   └── departamentos (Tabela)
│
└── financeiro (Schema)
    ├── contas_pagar (Tabela)
    └── contas_receber (Tabela)
```
Esse processo de concepção de um esquema se chama modelagem de dados, e existem dois estilos mais utilizados para os esquemas de banco de dados:
<ul>
    <li><strong>Esquema de banco de dados lógico:</strong> Abrange restrições de caráter lógico aplicadas aos dados armazenados. Pode, entre outras definições, cobrir as restrições de integridade, exibição e tabelas.</li>
    <li><strong>Esquema de banco de dados físico:</strong> Contempla a forma de armazenagem física no sistema de armazenamento, incluindo os arquivos e índices.</li>
</ul>

## Instâncias
<p align="justify">
Em banco de dados temos instâncias em dois significados, a depender do contexto:
<ul>
<li>Instância do banco de dados (estado atual): representa um conjunto de dados armazenados no banco em determinado momento. Corresponde aos registros (linhas) presentes nas tabelas. Como os dados podem ser inseridos, alterados ou excluídos, esse estado muda frequentemente.</li>
<li>Instância do SGBD: refere-se ao conjunto de estruturas em memória e processos em execução responsáveis pelo gerenciamento do banco de dados. Inclui áreas de memória compartilhada e processos em segundo plano. Esses recursos são utilizados pelo servidor para executar operações e gerenciar o acesso aos dados.</li>
</ul>

A instância do SGBD pode existir independente dos arquivos físicos do banco de dados, dependendo do estágio de inicialização e funcionamento do sistema.

| Esquema (Schema) | Instância |
|------------------|-----------|
| Define a estrutura do banco. | Representa os dados armazenados. |
| Muda raramente. | Muda frequentemente. |
| Contém tabelas, colunas, tipos de dados, restrições etc. | Contém os registros (linhas) das tabelas. |
</p>

## Tipos de arquivos
<p align="justify">
Para a composição de banco de dados, é necessário que os arquivos sejam gerados no momento da elaboração do banco. Existindo basicamente três tipos de arquivos (mas é importante destacar que a organização física pode variar):
<ul>
    <li><strong>Primários:</strong> Contém informações responsáveis pela inicialização do banco de dados. Os dados de usuário e objetos podem estar contidos nesse arquivo. Os primários são de criação de usuário.</li>
    <li><strong>Secundário:</strong> São arquivos definidos pelo usuário e costumam armazenar seus dados.</li>
    <li><strong>Log de Transações:</strong> São arquivos que registram alterações e operações para recuperação e restauração do banco de dados.</li>
</ul>
</p>