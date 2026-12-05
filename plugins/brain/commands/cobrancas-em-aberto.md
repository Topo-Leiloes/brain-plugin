---
description: "Cobranças vencidas ou pendentes, com pagador, itens e vencimento, das mais atrasadas para as mais novas."
argument-hint: "[leilao]"
disable-model-invocation: true
---

<!-- Gerado do comando pronto cobrancas_em_aberto do app Brain. Uma versão nova do plugin substitui este arquivo; mudanças feitas aqui se perdem. -->

Rode o comando pronto **Cobranças em aberto** (`cobrancas_em_aberto`) do Brain com as ferramentas do servidor MCP `brain` (no Claude Code, `mcp__brain__*`): o app Brain neste computador ou o conector remoto da plataforma, o que estiver conectado. Se nenhuma ferramenta do `brain` aparecer, diga ao usuário para abrir o app Brain e conectar a plataforma, ou para adicionar o conector remoto, e pare.

O que veio depois do comando: $ARGUMENTS

Leia como:

- `{leilao}` (Leilão), opcional: Número (#id) do leilão; sem ele, todos.

## Com {leilao}

Liste as cobranças em aberto: vencidas e pendentes, com pagador, lotes, itens (valor do lote, comissão, ICMS e taxas), vencimento e link, das mais atrasadas para as mais novas. Use charge_search com o leilão {leilao}. Acima de 200 linhas, gere a planilha com dataset_export. Dados do provedor de pagamento, links de pagamento e PIX não vêm: não os invente.

## Sem {leilao}

Liste as cobranças em aberto: vencidas e pendentes, com pagador, lotes, itens (valor do lote, comissão, ICMS e taxas), vencimento e link, das mais atrasadas para as mais novas. Sem um leilão, use a visão de cobranças em analytics_views e analytics_query para achar as em aberto por leilão, e depois charge_search em cada leilão. Acima de 200 linhas, gere a planilha com dataset_export. Dados do provedor de pagamento, links de pagamento e PIX não vêm: não os invente.
