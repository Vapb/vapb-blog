---
summary: "Introdução à normalização em bancos relacionais e às formas normais."
title: "Normalização em Bancos de Dados Relacionais"
author: "vapb"
description: "Uma introdução ao conceito de normalização em bancos de dados relacionais e suas formas normais."
date: 2025-12-20
lastmod: 2026-12-26
tags: ["sql"]
toc: true
aliases: ["/posts/normalization/"]
---

## Introdução

Todo desenvolvedor já viu uma tabela com 50 colunas em que metade dos dados se repete a cada linha, ou um `UPDATE` que precisa mudar o mesmo dado em 5 lugares diferentes.

**Normalização** é o processo de organizar as tabelas de um banco relacional para **reduzir a redundância e manter a integridade**, quebrando tabelas grandes em menores e relacionadas entre si. Essa organização acontece em etapas, as **formas normais (FN)**: cada uma pressupõe a anterior e elimina um novo tipo de problema.

Ela não é um fim em si: mais tabelas significam mais *joins*, e às vezes vale desnormalizar por *performance*.

A ideia deste post é servir de consulta rápida: **quais são as formas normais e como aplicar cada uma**. De quebra, é assunto que cai bastante em prova de concurso 😃

## Formas normais

Vamos partir de uma única tabela ruim, `itens_pedido`, com chave primária `(pedido_id, produto_id)`, e consertá-la passo a passo.

| pedido_id | produto_id | produto_nome | quantidade | cliente_id | cliente_nome | telefones |
|---|---|---|---|---|---|---|
| 1 | 10 | Teclado | 1 | 7 | Ana | 9999-1111, 9999-2222 |
| 1 | 20 | Mouse | 2 | 7 | Ana | 9999-1111, 9999-2222 |
| 2 | 10 | Teclado | 1 | 8 | Bruno | 9999-3333 |

### 1FN: um valor por campo

Uma tabela está na 1FN quando:

- tem uma **chave primária**;
- cada campo guarda **um único valor** (atômico);
- não há **grupos repetidos**, como `telefone1`, `telefone2`, `telefone3`.

O problema aqui é a coluna `telefones`. Para achar ou trocar um número, é preciso mexer no meio de um texto. A solução é levar os telefones para outra tabela, **um por linha**:

**`clientes_telefones`**

| cliente_id | telefone |
|---|---|
| 7 | 9999-1111 |
| 7 | 9999-2222 |
| 8 | 9999-3333 |

A coluna `telefones` sai de `itens_pedido`. O resto continua repetido (olha o `Teclado` e a `Ana`), e é isso que a 2FN começa a resolver.

### 2FN: depender da chave inteira

Uma tabela está na 2FN quando:

- está na **1FN**;
- todo atributo não-chave depende da **chave primária inteira**, e não só de uma parte dela.

A chave de `itens_pedido` é `(pedido_id, produto_id)`, mas nem tudo depende dos dois:

- `produto_nome` depende só de `produto_id`;
- `cliente_id` e `cliente_nome` dependem só de `pedido_id`;
- `quantidade` depende **dos dois**.

A solução é dar a cada dependência a sua própria tabela:

**`produtos`**

| produto_id | produto_nome |
|---|---|
| 10 | Teclado |
| 20 | Mouse |

**`pedidos`**

| pedido_id | cliente_id | cliente_nome |
|---|---|---|
| 1 | 7 | Ana |
| 2 | 8 | Bruno |

**`itens_pedido`**

| pedido_id | produto_id | quantidade |
|---|---|---|
| 1 | 10 | 1 |
| 1 | 20 | 2 |
| 2 | 10 | 1 |

> **Pegadinha de prova:** se a chave primária tem uma coluna só, a tabela em 1FN **já está na 2FN**.

Ainda sobra um problema em `pedidos`: se a Ana fizer outro pedido, o nome dela se repete. Isso é assunto da 3FN.

### 3FN: nada além da chave

Uma tabela está na 3FN quando:

- está na **2FN**;
- nenhum atributo não-chave depende de **outro atributo não-chave** (dependência transitiva).

Em `pedidos`, a chave é `pedido_id`, mas `cliente_nome` depende de `cliente_id`, que não é chave:

`pedido_id → cliente_id → cliente_nome`

A solução é levar o cliente para a própria tabela:

**`clientes`**

| cliente_id | cliente_nome |
|---|---|
| 7 | Ana |
| 8 | Bruno |

**`pedidos`**

| pedido_id | cliente_id |
|---|---|
| 1 | 7 |
| 2 | 8 |

No fim, aquela tabela única virou cinco:

- `clientes` (**cliente_id**, cliente_nome)
- `clientes_telefones` (**cliente_id, telefone**)
- `pedidos` (**pedido_id**, cliente_id)
- `produtos` (**produto_id**, produto_nome)
- `itens_pedido` (**pedido_id, produto_id**, quantidade)

As colunas em negrito formam a chave primária.

> **Para lembrar:** todo atributo não-chave depende **da chave** (1FN), **da chave inteira** (2FN) e **de nada além da chave** (3FN).

### BCNF: todo determinante é chave candidata

A BCNF (ou FNBC) é uma versão mais rígida da 3FN. **Determinante** é o atributo, ou conjunto de atributos, que determina outro. Na BCNF, todo determinante precisa ser uma **chave candidata** (ignorando as dependências triviais).

O nosso exemplo já atende, então vale outro. Cada professor dá **uma só disciplina**, e cada aluno tem **um professor por disciplina**:

| aluno | disciplina | professor |
|---|---|---|
| Ana | Banco de Dados | Carlos |
| Bruno | Banco de Dados | Carlos |
| Ana | Redes | Diana |

A chave primária é `(aluno, disciplina)`. Só que `professor → disciplina`, e `professor` sozinho não é chave candidata. A tabela está na 3FN, porque `disciplina` faz parte de uma chave, mas **não está na BCNF**.

A solução é separar em:

- `professores` (**professor**, disciplina)
- `alunos_professores` (**aluno, professor**)

> **Pegadinha de prova:** a decomposição para BCNF **nem sempre preserva todas as dependências**. Aqui, as tabelas já não impedem que um aluno tenha dois professores da mesma disciplina.

## Quando desnormalizar

Normalizar até a **3FN** costuma ser o objetivo, mas às vezes vale duplicar dados de propósito:

- ***Data warehouses* e OLAP:** modelos dimensionais, como o *star schema*, desnormalizam para simplificar e acelerar consultas analíticas.
- **Muita leitura:** em consultas executadas o tempo todo, duplicar um dado evita *joins* caros.
- **Valores calculados:** guardar totais e médias evita recalcular a cada consulta.

O preço é manter as cópias em sincronia.
