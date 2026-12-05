---
description: "Praças, lotes, lances, vendas, habilitações e cobranças de um leilão, com links, planilha e cópia no Drive."
argument-hint: "<leilao>"
disable-model-invocation: true
---

<!-- Gerado do comando pronto relatorio_leilao do app Brain. Uma versão nova do plugin substitui este arquivo; mudanças feitas aqui se perdem. -->

Rode o comando pronto **Relatório do leilão** (`relatorio_leilao`) do Brain com as ferramentas do servidor MCP `brain` (no Claude Code, `mcp__brain__*`): o app Brain neste computador ou o conector remoto da plataforma, o que estiver conectado. Se nenhuma ferramenta do `brain` aparecer, diga ao usuário para abrir o app Brain e conectar a plataforma, ou para adicionar o conector remoto, e pare.

O que veio depois do comando: $ARGUMENTS

Leia como:

- `{leilao}` (Leilão), obrigatório: Número (#id) ou nome do leilão.

Se faltar um argumento obrigatório, pergunte antes de começar.

## Com o app Brain

Quando a ferramenta `brain_status` do servidor `brain` aparece, o Brain é o app neste computador:

Monte o relatório do leilão {leilao}. Ache o leilão com auction_get pelo id (com um nome, use auction_search antes). Traga as praças com datas e situação, o comitente e o leiloeiro; os lotes com lot_search (auction_id): total, vendidos e sem lance; os lances por lote com bid_search; as vendas com arrematante e valor com sale_search; as habilitações por situação com qualification_search; e as cobranças por situação com charge_search, se a área abrir. Para totais use analytics_views e analytics_query. Cite o id e o link (links.panel) de cada registro. Acima de 200 linhas, gere a planilha com dataset_export e ofereça salvá-la no Drive com drive_save.

## Pelo conector remoto

Sem a ferramenta `brain_status`, o Brain é o conector remoto da plataforma:

Monte o relatório do leilão {leilao}. Ache o leilão com auction_get pelo id (com um nome, use auction_search antes). Traga as praças com datas e situação, o comitente e o leiloeiro; os lotes com lot_search (auction_id): total, vendidos e sem lance; os lances por lote com bid_search; as vendas com arrematante e valor com sale_search; as habilitações por situação com qualification_search; e as cobranças por situação com charge_search, se a área abrir. Para totais use analytics_views e analytics_query. Cite o id e o link (links.panel) de cada registro. Acima de 200 linhas, gere a planilha com dataset_export e entregue o link dela, que vale 1 hora.
