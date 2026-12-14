# 🧑‍💻 Consultas avançadas SQL

## Contexto e modelo base 1:N?
<p align="justify">
Em banco de dados relacionais, tabelas evitam duplicação separando entidades em estruturas próprias e conectando-as por chaves: primárias, que são únicas em cada linha da tabela e estrangeiras, que é a coluna de uma tabela filha que referencia a primária de uma tabela pai e estabelece vinculo entre elas. Essa relação entre tabelas pode ser um pra muitos (1:N), ou seja, uma tabela pai pode ter vários registros na tabela filha. 

```sql
CREATE TABLE usuarios (
  id INTEGER PRIMARY KEY,
  nome TEXT NOT NULL,
  cidade TEXT NOT NULL
);

CREATE TABLE registros_vacina (
  id INTEGER PRIMARY KEY,
  usuario_id INTEGER NOT NULL,
  vacina TEXT NOT NULL,
  dose TEXT NOT NULL,
  data_aplicacao DATE NOT NULL,
  FOREIGN KEY (usuario_id) REFERENCES usuarios(id)
);
```

## Integridade referencial na prática
Garante que toda chave estrangeira aponte para registros válidos na tabela pai, impedindo dados órfãos. 

## Aliases em consultas com múltiplas tabelas
Quando duas tabelas têm colunas com mesmo nome pode haver erros de ambiguidade. Aliases dão nomes curtos a tabela na consulta e qualificam cada coluna com clareza.

```sql
-- Exemplo com alias de tabela (u, r) e de coluna
SELECT
  u.id AS usuario_id,
  u.nome AS usuario_nome,
  r.vacina,
  r.data_aplicacao
FROM usuarios AS u
JOIN registros_vacina AS r
  ON r.usuario_id = u.id;
```
## INNER JOIN (interseção)
O INNER JOIN retorna apenas as linhas que a condição do ON é verdadeira nas duas tabelas. Se um usuário ainda nao tem vacina registrada ele não aparece no resultado. 

```sql
-- Lista apenas usuários que possuem ao menos um registro de vacina
SELECT
  u.nome,
  u.cidade,
  r.vacina,
  r.dose,
  r.data_aplicacao
FROM usuarios AS u
INNER JOIN registros_vacina AS r
  ON r.usuario_id = u.id;
```

## LEFT JOIN (Preservando a tabela da esquerda)
O LEFT JOIN retorna todas as linhas da tabela a esquerda, mesmo quando não há correspondências na tabela da direita. Quando não há retornos, as colunas da direita vêm preenchidas com NULL.

```sql
-- Lista TODOS os usuários, mesmo sem vacinas registradas
SELECT
  u.nome,
  u.cidade,
  r.vacina,
  r.data_aplicacao
FROM usuarios AS u
LEFT JOIN registros_vacina AS r
  ON r.usuario_id = u.id;
```

### Encontrando quem não tem correspondência
Combinar LEFT JOIN com WHERE ... IS NULL isola os registros da tabela da esquerda que não tem par na direita.

```sql
-- Usuários sem nenhum registro de vacina
SELECT
  u.nome,
  u.cidade
FROM usuarios AS u
LEFT JOIN registros_vacina AS r
  ON r.usuario_id = u.id
WHERE r.id IS NULL;
```
Atenção ao WHERE em LEFT JOIN: se você filtrar WHERE r.vacina = 'COVID-19' após um LEFT JOIN, as linhas com r.vacina igual a NULL são descartadas no filtro — o que na prática anula o efeito de preservar os não correspondentes e aproxima o resultado de um INNER JOIN.

## Comparativo INNER JOIN X LEFT JOIN
| Característica | INNER JOIN | LEFT JOIN |
|---|---|---|
| **O que retorna** | Apenas pares correspondentes entre as tabelas. | Todas as linhas da tabela esquerda + pares correspondentes da direita. |
| **Sem correspondência na direita** | A linha fica fora do resultado. | A linha da esquerda aparece com `NULL` nas colunas da direita. |
| **Uso comum** | Cruzamento estrito de dados existentes em ambas as tabelas. | Relatórios completos da base principal ou busca por ausência (`IS NULL`). |

## Combinando JOIN, WHERE, ORDER BY, LIMIT
Na consulta em SQL a ordem das cláusulas seguem o fluxo:
<uL>
<li> SELECT (colunas projetadas)</li>
<li> FROM (tabela inicial)</li>
<li> JOIN ON (junção e critério de ligação)</li>
<li> WHERE (filtro de linhas)</li>
<li> ORDER BY (ordenação)</li>
<li> LIMIT (quantidade máxima de linhas retornadas)</li>

```sql
-- Exemplo estrutural: filtra por cidade, ordena pela data mais recente e limita a 3 linhas
SELECT
  u.nome,
  r.vacina,
  r.dose,
  r.data_aplicacao
FROM usuarios AS u
INNER JOIN registros_vacina AS r
  ON r.usuario_id = u.id
WHERE u.cidade = 'Rio de Janeiro'
ORDER BY r.data_aplicacao DESC
LIMIT 3;
```

</p>
