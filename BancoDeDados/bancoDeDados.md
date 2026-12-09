# 🧑‍💻 Banco de Dados
<p align="justify">
Banco de dados é um sistema organizado para armazenar, gerenciar e recuperar informações de forma eficiente e segura. Essencial em praticamente todos os sistemas modernos.
</p>

---

## Sistema de gerenciamento (SGBD)
<p align="justify">
Para controlar um banco de dados, utilizamos um software que chamamos de Sistema de Gerenciamento de Banco de Dados, conhecido como SGBD, alguns exemplos:
<ul>
    <li>MySQL</li>
    <li>PostgreSQL</li>
    <li>MongoDB (noSQL)</li>
</ul>
</p>

## Tipos de Banco de Dados
<p align="justify">
Existem dois principais tipo de banco de dados:

### Banco de dados relacional (SQL)
É o modelo mais tradicional, onde os dados ficam organizados em tabelas e planilhas onde as <strong>linhas são os registros e as colunas os atributos</strong> sendo uma estrutura bem organizada e fácil de consultar.
| ID | Nome | Idade |
|-------------|-------------|--------------|
| 1         | Ana        | 20           |
| 2           | Bruno   | 22           |

#### Chave primária e chave estrangeira
A primary key é o conceito básico sobre a organização de um banco de dados. Toda tabela receberá uma única chave primária, sendo usada como identificador único sem aceitar valores repetidos. Existem algumas características a definir uma chave primária:
<ul>
<li>Não podem ser nulas</li>
<li>Somente uma chave primária por tabela</li>
<li>Geralmente, mas não regra, é dada automaticamente</li> 
<li>São as chaves para o relacionamento entre tabelas</li>
</ul>
Chaves estrangeiras, ou as foreign keys, diz respeito a um relacionamento entre tabelas: a chave estrangeira é uma referencia em uma tabela a uma chave primária de outra tabela. As características: 
<ul>
<li>Podem ser nulas</li>
<li>É um campo em uma tabela que faz referência a um campo que é chave primária em outra tabela</li>
<li>É possível ter nenhuma, uma ou mais em uma tabela.</li> 
</ul>

### Banco de dados não relacionais (NoSQL)
Não usa tabelas fixas. Os dados podem ser armazenados de maneira mais flexível, escalando melhor para grandes volumes, hoje em dia muito usado em apps modernos. Alguns formatos usados são os:
<ul>
    <li>JSON</li>
    <li>Chave Valor</li>
    <li>Grafos</li>
</ul>

~~~
JSON
{
    "nome": "Ana",
    "idade": 20,
    "notas": [8, 9, 10]
}
~~~
</p>

## O que é SQL
<p align="justify">
SQL ou Structured Query Language é a linguagem usada para interagir com banco de dados relacionais. As sintaxes que compõem o SQL possuem subdivisões:

### Data Manipulation Language (DML)
Comandos de alteração de dados da tabela, podendo ser a inserção ou exclusão de dados:

  * SELECT: buscar dados (também pode ser classificado como DQL)
    ~~~
    SELECT * FROM alunos
    --------------------
    SELECT nome, email
    FROM clientes
    WHERE cidade = 'São Paulo';
    ~~~
* INSERT: inserir dados
    ~~~
    INSERT INTO clientes (nome, cidade)
    VALUES ('Ana', 'Rio de Janeiro');
    ~~~
* UPDATE: atualizar dados existente
    ~~~
    UPDATE clientes 
    SET cidade = 'Belo Horizonte' 
    WHERE id = 1;
    ~~~
* DELETE: deletar dados existente
    ~~~
    DELETE FROM clientes 
    WHERE id = 1;
    ~~~
    
<strong>É importante tomar cuidado e usar WHERE para não comandar sobre todos os dados da tabela</strong>
</p>

### Data Definition Language (DDL)
<p align="justify">
Comandos utilizados para a definição da estrutura do banco de dados em si, como criar o banco de dados, acessos, alterações e etc.

* CREATE TABLE: cria tabela
  ~~~
  CREATE TABLE clientes (
    id INT PRIMARY KEY AUTO_INCREMENT,
    nome VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE,
    cidade VARCHAR(50),
    data_cadastro DATE);
    ~~~
* ALTER TABLE: altera tabela
    ~~~
    ALTER TABLE clientes 
    ADD telefone VARCHAR(20);
    ~~~
* DROP TABLE: exclui tabela
    ~~~
    DROP TABLE clientes;
    ~~~    
</p>

### Data Control Language (DCL)
<p align="justify">
Atua na restrição, permissão e bloqueios do banco de dados.

* GRANT: concede permissão a usuários
  ~~~
  GRANT SELECT, INSERT, UPDATE
    ON clientes
    to joao;
    ~~~
* REVOKE: remove permissões
    ~~~
    REVOKE SELECT, INSERT, UPDATE 
    ON clientes
    to joao;
    ~~~ 
    </p>

### Data Transaction Language (DTL)
<p align="justify">
Responsável por registrar e salvar alterações realizadas por usuários

* COMMIT: confirma definitivamente as alterações realizadas
  ~~~
  COMMIT;
    ~~~
* ROLLBACK: desfaz as alterações desde o ultimo commit
    ~~~
    ROLLBACK;
    ~~~ 
* SAVEPOINT: cria um ponto de restauração dentro da transação
    ~~~
    SAVEPOINT nome_do_ponto;
    ~~~ 
</p>


