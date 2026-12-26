---
summary: "Por que decidi parar de deixar a IA escrever meus posts e o que estou mudando aqui."
title: "Refatorando o blog"
author: "vapb"
description: "Por que decidi parar de deixar a IA escrever meus posts e o que estou mudando aqui."
date: 2026-12-26
tags: ["random"]
tipo: "experiencia"
draft: false
---

## Por que refatorar?

> ***Se eu escrevo e não leio depois, qual o sentido deste blog?***

Depois de muito pensar, decidi **retomar as rédeas**: dar uma repassada em todo o conteúdo já escrito, fazer um *refactor* dos posts e dar um veredito sobre o que **fica**, o que vai ser **alterado** e o que vai ser **removido**.

## Por que o blog existe

Quando comecei com a ideia de fazer um blog, muito veio a partir de alguns textos de **provas de conceito** que fiz na minha última empresa, em que estudei algumas ferramentas, testei em um ambiente dev e dei um veredito. Pensei em como a experiência foi legal e em como deveria fazer um blog para refletir esses testes.

Minha ideia é ter notas que me ajudam no trabalho e que estão de fácil acesso: entro em qualquer PC do mundo, acesso meu GitHub Pages e pronto. Quero que elas sejam úteis para o **Victor do futuro**, e melhores que uma resposta gerada por uma *LLM*. Tipo:

- um exemplo prático de por que X é melhor que Y;
- uma anotação útil sobre um curso, ou um exercício de fixação para provas e certificações;
- exemplos legais que vão me ajudar em uma reunião;
- coisas aleatórias que gosto de mostrar para as pessoas, para facilitar a vida delas ou para *get my message across*.

## Onde desandou

Quando iniciei meu blog, surgiram as *LLMs*, e, infelizmente, com o passar do tempo, elas acabaram participando cada vez mais do processo criativo, saindo da posição de corretor gramatical para a de escritor principal. Eu virei o escritor de prompt: **saí do volante e me tornei o passageiro**.

Minhas anotações perderam o charme original das primeiras e se tornaram esse ***AI slop*** que vemos no LinkedIn e em outros blogs: conteúdo sem vida, de que o próprio escritor se esqueceu e que ninguém tem vontade de ler.

Por exemplo: quando reli meu post com a visão geral de RDS e Aurora, pensei que estava em uma **propaganda**. Tinha "3× mais performance" e "99,99%" sem nenhuma fonte, e 21 blocos escondendo o conteúdo. Eu realmente havia esquecido que o tinha escrito, ou melhor, que tinha participado da criação dele.

Então voltou aquela pergunta na minha cabeça: *por que salvar isso? Um prompt no Gemini ou no Claude não me responderia a mesma coisa?* **Existe valor nesse post?**

## As novas regras

Sendo assim, bolei uma série de regras pelas quais vou passar meus posts até refatorar este blog por completo. Vejo isso até como uma **meta para 2027** :D

{{< hint info >}}
1. **Esse post me ajudaria no futuro?** Ele precisa ter validade: eu vou reler ou mandar para alguém ler. Penso em um prazo de um ano: se não me vejo usando até lá, ele sai.
2. **Uma LLM faria igual?** Se um prompt simples entrega o mesmo com facilidade, o post não precisa existir. Tem que ter algo meu: um erro, um caso real, uma opinião, um jeito de mostrar, algo interessante ou novo.
3. **O escritor principal sou eu.** A IA pode formatar, corrigir e ajudar a escrever, mas um post nunca é 100% dela.

**Exceção à regra 2:** resumos de estudo para provas e certificações, ou de um livro ou conteúdo que estou estudando. Gosto de escrever para fixar, então eles podem ser repetitivos e pouco originais. São anotações de estudo que quero acessar rápido pela internet, no meu blog. A IA pode ajudar a resumir.
{{< /hint >}}

## O que muda

Em 2027 vou passar por todos os meus posts e decidir o que fazer com cada um: **remover**, **reescrever/adaptar**, **fundir** com outros ou **manter**.

Abaixo está a lista com todos os meus posts. Minha ideia é fazer várias iterações sobre eles até chegar a uma solução boa o suficiente.

| Área | Post | Veredito | Status | Atualizado em |
|---|---|---|---|---|
| AWS | `aws-first-steps` | Manter | Decidido | — |
| AWS | `ec2-pricing` + `ec2-right-sizing` | Fundir em um só | Em análise | — |
| AWS | `rds-availability-rd` | Fundir no novo post de RDS | A fazer | — |
| AWS | `rds-performance` | Remover, depois de aproveitar no post de RDS | A fazer | — |
| AWS | `aurora-features` | Versão 2.0 | A fazer | — |
| AWS | ~~`rds-aurora-overview`~~ | Remover | Removido | 2026-11-15 |
| PostgreSQL | `autovacuum-dms-postgresql-incidente` | A decidir | Pendente | — |
| PostgreSQL | `pg-architecture` | A decidir | Pendente | — |
| PostgreSQL | `pg-performace` | A decidir | Pendente | — |
| PostgreSQL | `pg-bloat` | A decidir | Pendente | — |
| PostgreSQL | `pg-extensions` | A decidir | Pendente | — |
| PostgreSQL | `rds-replication` | A decidir | Pendente | — |
| PostgreSQL | `rds-upgrades` | A decidir | Pendente | — |
| Google Cloud | `gcp-bigquery-fundamentos` | A decidir | Pendente | — |
| Google Cloud | `gcp-lakehouse-parte-1` | A decidir | Pendente | — |
| Google Cloud | `gcp-lakehouse-parte-2` | A decidir | Pendente | — |
| Google Cloud | `gcp-lakehouse-parte-3` | A decidir | Pendente | — |
| Google Cloud | `gcp-datamigration` | A decidir | Pendente | — |
| Google Cloud | `gcp-datamigration-postgresql` | A decidir | Pendente | — |
| Dados | `normalization` | A decidir | Pendente | — |
| Dados | `sql-cheatsheet` | A decidir | Pendente | — |
| Dados | `dw-dl-lakehouse` | Reescrever e resumir | Atualizado | 2026-12-26 |
| Dados | `junk-dimension` | A decidir | Pendente | — |
| Dados | `slowly-changing-dimensions` | A decidir | Pendente | — |
| Databricks | `databricks` | A decidir | Pendente | — |
| Databricks | `databricks-objetos-de-dados` | A decidir | Pendente | — |
| Databricks | `databricks-lakeflowconnect` | A decidir | Pendente | — |
| Databricks | `databricks-qualidade-de-dados` | A decidir | Pendente | — |
| Databricks | `databricks-boas-praticas` | A decidir | Pendente | — |
| Databricks | `databricks-spark-cheatsheet` | A decidir | Pendente | — |
| Databricks | `databricks-notebooks-cheatsheet` | A decidir | Pendente | — |
| Data Quality | `data-quality-fundamentals-cap1` | A decidir | Pendente | — |
| Data Quality | `data-quality-fundamentals-cap2` | A decidir | Pendente | — |
| Data Quality | `data-quality-fundamentals-cap3` | A decidir | Pendente | — |
| Data Visualization | `d3js-learning` | A decidir | Pendente | — |
| Misc | `teams-webhook` | A decidir | Pendente | — |
