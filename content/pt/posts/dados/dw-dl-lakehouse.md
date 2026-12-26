---
summary: "Data warehouse, data lake e lakehouse: o que muda entre eles e por que o lakehouse surgiu."
title: "Data Warehouse, Data Lake e Lakehouse: a evolução"
author: "vapb"
description: "Data warehouse, data lake e lakehouse explicados pela história de um e-commerce: três arquiteturas importantes para engenharia de dados, o que cada uma resolve e onde falha."
date: 2026-10-13
lastmod: 2026-12-26
tags: ["data-engineering", "modelagem-de-dados", "databricks"]
toc: true
aliases: ["/posts/dw-dl-lakehouse/"]
---

## Introdução

Data warehouse (DW), data lake (DL) e lakehouse (LH) são três arquiteturas de dados muito importantes para quem trabalha com **engenharia de dados**. Elas não são produtos concorrentes, e sim **três respostas, em momentos diferentes, para a mesma pergunta**: *como guardar e analisar os dados de uma empresa?*

A ideia deste post é ensinar essas três arquiteturas por meio de uma história: a de um **e-commerce** que vai crescendo e esbarrando em problemas novos. Em cada etapa você vê o que a arquitetura resolve, seus prós e contras e quando usar. E já adianto: a mais nova nem sempre é a melhor escolha.

## Data warehouse (DW)

Nossa história começa no fim do mês: o gerente da loja quer saber **quanto vendeu por categoria**. Dá para consultar direto no banco da loja, mas é o mesmo banco que está registrando os pedidos: um relatório pesado ali pode deixar o checkout lento.

O **data warehouse** nasceu para isso, lá nos anos 80/90: um lugar separado, feito para **responder perguntas de negócio com SQL, de forma rápida e confiável**.

Na nossa loja, os pedidos, clientes e produtos saem do banco da aplicação, passam por um **ETL** (extrair, transformar, carregar) e só entram no DW já limpos e organizados em **fatos** (as vendas) e **dimensões** (produto, cliente, data). É o tal do **schema-on-write**: o modelo é definido *antes* de gravar.

O gerente agora tem o dashboard dele. Mas um dia o time de marketing chega querendo analisar **as fotos dos produtos e os cliques no site**, e aí o DW começa a apertar.

{{< columns >}}
**✅ Prós**

- **Rápido** para BI, relatórios e dashboards.
- **Confiável**, com transações ACID.
- **Organizado**: o dado chega limpo e modelado.

<--->

**⚠️ Contras**

- **Caro**, principalmente no DW tradicional.
- **Rígido**: mudar o modelo exige mexer no ETL.
- **Ruim para dado não estruturado** e limitado para machine learning.
{{< /columns >}}

{{< hint info >}}
**Quando usar:** quando a pergunta é conhecida e o dado é estruturado, como o faturamento do mês.
{{< /hint >}}

## Data lake (DL)

Lembra do time de marketing? Eles querem guardar **cliques, fotos de produtos e avaliações**. Nada disso cabe bem em linhas e colunas, e ninguém sabe ainda que perguntas vai fazer. Modelar tudo antes de gravar não faz sentido.

Foi esse tipo de cenário, com o volume de dados explodindo nos anos 2010, que abriu espaço para o **data lake**. O termo foi cunhado por **James Dixon** (ex-CTO da Pentaho), que o descreveu como um grande corpo d'água em estado mais natural, onde cada usuário pode "mergulhar" ou colher amostras. Os primeiros lakes foram construídos sobre **Hadoop** e consultados via **Hive**, e pouco depois o **Apache Spark** os tornou viáveis em escala.

Na nossa loja, tudo vai para um **object storage** (como o S3) do jeito que chegou, em **formatos abertos** como JSON e Parquet. A estrutura só é definida **na hora de ler**: é o **schema-on-read**. Em vez de ETL, vira **ELT**: carrega primeiro, transforma depois.

O time de dados agora consegue treinar um modelo de recomendação. Só que um dia o site muda o formato do evento de clique, ninguém avisa, e o pipeline **quebra** em silêncio.

{{< columns >}}
**✅ Prós**

- **Barato** e praticamente ilimitado.
- **Flexível**: aceita qualquer dado sem modelagem prévia.
- **Bom para ML**, que precisa do dado bruto.

<--->

**⚠️ Contras**

- **Sem transações**: escritas concorrentes podem corromper uma tabela.
- **Sem garantia de schema** nem governança embutida.
- **Fraco para BI** sem otimizações.
- **Risco de virar data swamp**, o "pântano de dados" que ninguém entende.
{{< /columns >}}

{{< hint info >}}
**Quando usar:** para guardar muito dado bruto a baixo custo, quando o uso ainda não está definido.
{{< /hint >}}

## Data silos e o limite das duas camadas

A nossa loja fez o que muita empresa fez: **ficou com os dois**.

```
Fontes ──► Data Lake (dado bruto, ML) ──ETL──► Data Warehouse (BI)
```

Agora o mesmo pedido existe em dois lugares, e cada time cuida da sua cópia. Um dia o financeiro passa a descontar as devoluções do faturamento no DW, mas ninguém muda o cálculo no lake. Resultado: **dois "faturamentos do mês"**, e uma reunião inteira para descobrir qual está certo.

É assim que nascem os **data silos**: dados isolados, que não conversam entre si. Junto vêm o **custo dobrado**, o **atraso** (o DW só vê o que o ETL já copiou) e a **governança duplicada**.

A pergunta passou a ser: *e se o próprio lake pudesse fazer o que o DW faz?*

## Lakehouse (LH)

O **lakehouse**, termo popularizado pelo **Databricks**, é a resposta a essa pergunta.

{{< hint info >}}
**Lakehouse = armazenamento barato e aberto do data lake + confiabilidade, governança e performance de um data warehouse.**
{{< /hint >}}

Na nossa loja, os arquivos continuam no object storage. A diferença é que por cima deles entra um **formato de tabela aberto** (**Delta Lake**, **Apache Iceberg** ou **Apache Hudi**). No Delta, um **transaction log** (`_delta_log`) registra quais arquivos entraram e saíram a cada operação, e a tabela passa a ser **o que o log diz que ela é**.

O financeiro e o time de dados leem a **mesma tabela** de pedidos. A regra das devoluções muda uma vez só.

{{< columns >}}
**✅ Prós**

- **Uma só cópia** para BI, ML e streaming.
- **Confiável**: transações ACID, `UPDATE`, `DELETE` e controle de schema.
- **Time travel**: dá para ver como a tabela estava antes.
- **Governança unificada**.

<--->

**⚠️ Contras**

- **Migrar custa caro**: reescrever pipelines, validar dados e treinar o time.
- **Tabelas pedem manutenção**: compactar arquivos pequenos e limpar versões antigas.
- **Exige disciplina**: sem dono e catálogo, o pântano volta.
{{< /columns >}}

{{< hint info >}}
**Quando usar:** quando BI e ML precisam trabalhar sobre o mesmo dado.
{{< /hint >}}

## Para finalizar

Essas são as três arquiteturas, e uma é a evolução da outra. Só que cada empresa tem o seu contexto. Sendo muito sincero: mesmo o **lakehouse** sendo uma solução melhor, com ACID, formato aberto e o melhor dos dois mundos, **nem sempre ele é a solução certa para a sua empresa**.

Migrar de um data lake ou de um data warehouse para um lakehouse **sempre custa caro**. Às vezes, ao entrar em uma empresa, o melhor é continuar com o fluxo que já existe. A dor da migração pode ser muito maior do que, por exemplo, seguir com o data warehouse e expandir os projetos dentro dele.