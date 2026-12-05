---
description: "Tudo o que aconteceu com um lote, em ordem: lances (com os apagados), auditório, alterações e habilitações."
argument-hint: "<lote>"
disable-model-invocation: true
---

<!-- Gerado do comando pronto linha_do_tempo_lote do app Brain. Uma versão nova do plugin substitui este arquivo; mudanças feitas aqui se perdem. -->

Rode o comando pronto **Linha do tempo do lote** (`linha_do_tempo_lote`) do Brain com as ferramentas do servidor MCP `brain` (no Claude Code, `mcp__brain__*`): o app Brain neste computador ou o conector remoto da plataforma, o que estiver conectado. Se nenhuma ferramenta do `brain` aparecer, diga ao usuário para abrir o app Brain e conectar a plataforma, ou para adicionar o conector remoto, e pare.

O que veio depois do comando: $ARGUMENTS

Leia como:

- `{lote}` (Lote), obrigatório: Id do lote, ou o leilão e o número do lote.

Se faltar um argumento obrigatório, pergunte antes de começar.

## Pedido

Monte a linha do tempo do lote {lote}, em ordem de horário. Com o leilão e o número, ache o lote com lot_search (auction_id e number). Junte os lances, inclusive os apagados (bid_search com lot_id e include_deleted), os eventos do auditório (auditorium_event_search com lot_id), as alterações do painel (change_search com entity lot e entity_id) e as habilitações do leilão de quem deu lance (qualification_search). Mostre cada evento com data e hora, quem, o quê e o link. Diga o que não veio por falta de responsabilidade (Auditoria, Cadastros).
