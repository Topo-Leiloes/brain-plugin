---
description: "Totais de vendas por comitente, categoria e praça, mês a mês, calculados na plataforma."
argument-hint: "[periodo]"
disable-model-invocation: true
---

<!-- Gerado do comando pronto vendas_do_periodo do app Brain. Uma versão nova do plugin substitui este arquivo; mudanças feitas aqui se perdem. -->

Rode o comando pronto **Vendas do período** (`vendas_do_periodo`) do Brain com as ferramentas do servidor MCP `brain` (no Claude Code, `mcp__brain__*`): o app Brain neste computador ou o conector remoto da plataforma, o que estiver conectado. Se nenhuma ferramenta do `brain` aparecer, diga ao usuário para abrir o app Brain e conectar a plataforma, ou para adicionar o conector remoto, e pare.

O que veio depois do comando: $ARGUMENTS

Leia como:

- `{periodo}` (Período), opcional: Período das vendas; sem ele, este mês.

## Pedido

Mostre as vendas do período {periodo}: totais por comitente, por categoria e por praça, e a evolução mês a mês. Use analytics_views para achar a visão de vendas e analytics_query para agregar na plataforma. Traga também os 10 maiores lotes vendidos, com link. Ofereça a planilha (dataset_export, operation analytics_query).

Sem o argumento `{periodo}`, use "deste mês" no lugar dele.
