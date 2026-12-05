---
description: "Trilha do auditório e alterações do painel no período do pregão, com lances apagados e mudanças de valor ou data."
argument-hint: "<leilao> [periodo]"
disable-model-invocation: true
---

<!-- Gerado do comando pronto auditoria_leilao do app Brain. Uma versão nova do plugin substitui este arquivo; mudanças feitas aqui se perdem. -->

Rode o comando pronto **Auditoria do leilão** (`auditoria_leilao`) do Brain com as ferramentas do servidor MCP `brain` (no Claude Code, `mcp__brain__*`): o app Brain neste computador ou o conector remoto da plataforma, o que estiver conectado. Se nenhuma ferramenta do `brain` aparecer, diga ao usuário para abrir o app Brain e conectar a plataforma, ou para adicionar o conector remoto, e pare.

O que veio depois do comando: $ARGUMENTS

Leia como:

- `{leilao}` (Leilão), obrigatório: Número (#id) do leilão.
- `{periodo}` (Período), opcional: Período a auditar; sem ele, o do pregão.

Se faltar um argumento obrigatório, pergunte antes de começar.

## Pedido

Faça a auditoria do leilão {leilao} no período {periodo}. Traga a trilha do auditório (auditorium_event_search, kind event, com auction_id e o período em epoch ms) e as alterações do painel no leilão e nos lotes (change_search). Aponte lances apagados (bid_search com include_deleted), mudanças de valor ou de data durante o pregão e acessos fora do comum. Cite o id, o horário e o link de cada fato. A trilha pede a responsabilidade Auditoria: se ela faltar, diga.

Sem o argumento `{periodo}`, use "do pregão" no lugar dele.
