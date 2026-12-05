---
description: "Editais, matrículas, avaliações e fotos de um processo, leilão ou lote, com download."
argument-hint: "<alvo>"
disable-model-invocation: true
---

<!-- Gerado do comando pronto documentos do app Brain. Uma versão nova do plugin substitui este arquivo; mudanças feitas aqui se perdem. -->

Rode o comando pronto **Documentos** (`documentos`) do Brain com as ferramentas do servidor MCP `brain` (no Claude Code, `mcp__brain__*`): o app Brain neste computador ou o conector remoto da plataforma, o que estiver conectado. Se nenhuma ferramenta do `brain` aparecer, diga ao usuário para abrir o app Brain e conectar a plataforma, ou para adicionar o conector remoto, e pare.

O que veio depois do comando: $ARGUMENTS

Leia como:

- `{alvo}` (Processo, leilão ou lote), obrigatório: Por exemplo: leilão #412, lote 12 do leilão 412 ou o número do processo.

Se faltar um argumento obrigatório, pergunte antes de começar.

## Com o app Brain

Quando a ferramenta `brain_status` do servidor `brain` aparece, o Brain é o app neste computador:

Liste os documentos de {alvo} (document_search com exatamente um entre process_id, auction_id ou lot_id): editais, matrículas, avaliações, fotos e documentos gerados, com nome, tipo, data e link. Se eu pedir um arquivo, baixe com document_download e diga onde ficou; para entregar a alguém, use drive_save.

## Pelo conector remoto

Sem a ferramenta `brain_status`, o Brain é o conector remoto da plataforma:

Liste os documentos de {alvo} (document_search com exatamente um entre process_id, auction_id ou lot_id): editais, matrículas, avaliações, fotos e documentos gerados, com nome, tipo, data e link. Se eu pedir um arquivo, gere o link dele com document_download, que vale 1 hora.
