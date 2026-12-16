---
description: "Auto de arrematação, auto negativo, nota de venda ou outro documento de um lote, ou documentos de um processo, pelos modelos do painel, com aprovação."
argument-hint: "<alvo> [documento]"
disable-model-invocation: true
---

<!-- Gerado do comando pronto gerar_documento do app Brain. Uma versão nova do plugin substitui este arquivo; mudanças feitas aqui se perdem. -->

Rode o comando pronto **Gerar documento** (`gerar_documento`) do Brain com as ferramentas do servidor MCP `brain` (no Claude Code, `mcp__brain__*`): o app Brain neste computador ou o conector remoto da plataforma, o que estiver conectado. Se nenhuma ferramenta do `brain` aparecer, diga ao usuário para abrir o app Brain e conectar a plataforma, ou para adicionar o conector remoto, e pare.

O que veio depois do comando: $ARGUMENTS

Leia como:

- `{alvo}` (Lote ou processo), obrigatório: O lote (id ou número no leilão) ou o processo (id ou número CNJ).
- `{documento}` (Documento), opcional: Qual documento ou modelo; sem ele, os que servem são listados.

Se faltar um argumento obrigatório, pergunte antes de começar.

Este comando altera dados na plataforma. Com o app Brain, cada gravação pede a aprovação do usuário na janela do Brain. Pelo conector remoto, ele só funciona num cliente que mostra o formulário de confirmação do MCP (elicitação), e cada gravação é confirmada nesse formulário; sem ele, as ferramentas que gravam não aparecem: diga isso ao usuário e pare.

## Com o app Brain

Quando a ferramenta `brain_status` do servidor `brain` aparece, o Brain é o app neste computador:

Gere {documento} para {alvo}. Ache o lote com lot_search ou o processo com process_search. Num lote, leia lot_document_form: os tipos (auto de arrematação, auto negativo, nota de venda e outros), os modelos que servem, as praças, os Dados para geração gravados e os arrematantes; num processo, process_document_form: os modelos, os lotes, as praças e os destinatários. Para achar um modelo pelo nome ou pela categoria do painel, use document_template_search. Se eu não disse o modelo, mostre os que servem e pergunte. Mostre o que vai no documento antes de gerar; os Dados para geração mudam só o documento, nunca o lote. Antes de uma nota, diga se ela cria o próximo número da nota do leiloeiro, que não volta. Gere com lot_document_generate ou process_document_generate, e eu aprovo na janela do Brain; peça o PDF (pdf) se eu quiser o documento pronto para enviar. Depois traga o nome e o catalog_id de cada documento gerado e ofereça baixá-lo com document_download e guardá-lo no Drive com drive_save.

Sem o argumento `{documento}`, use "o documento que eu escolher" no lugar dele.

## Pelo conector remoto

Sem a ferramenta `brain_status`, o Brain é o conector remoto da plataforma:

Gere {documento} para {alvo}. Ache o lote com lot_search ou o processo com process_search. Num lote, leia lot_document_form: os tipos (auto de arrematação, auto negativo, e outros; a nota de venda fica no app Brain), os modelos que servem, as praças, os Dados para geração gravados e os arrematantes; num processo, process_document_form: os modelos, os lotes, as praças e os destinatários. Para achar um modelo pelo nome ou pela categoria do painel, use document_template_search. Se eu não disse o modelo, mostre os que servem e pergunte. Mostre o que vai no documento antes de gerar; os Dados para geração mudam só o documento, nunca o lote. Gere com lot_document_generate ou process_document_generate, e eu confirmo no formulário que aparece na conversa; peça o PDF (pdf) se eu quiser o documento pronto para enviar. Depois traga o nome e o catalog_id de cada documento gerado e ofereça baixá-lo com document_download.

Sem o argumento `{documento}`, use "o documento que eu escolher" no lugar dele.
