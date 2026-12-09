---
description: "Lotes de um loteamento criados ou completados a partir de planilha, documento ou página, com aprovação."
argument-hint: "<loteamento> [origem]"
disable-model-invocation: true
---

<!-- Gerado do comando pronto lotear do app Brain. Uma versão nova do plugin substitui este arquivo; mudanças feitas aqui se perdem. -->

Rode o comando pronto **Lotear** (`lotear`) do Brain com as ferramentas do servidor MCP `brain` (no Claude Code, `mcp__brain__*`): o app Brain neste computador ou o conector remoto da plataforma, o que estiver conectado. Se nenhuma ferramenta do `brain` aparecer, diga ao usuário para abrir o app Brain e conectar a plataforma, ou para adicionar o conector remoto, e pare.

O que veio depois do comando: $ARGUMENTS

Leia como:

- `{loteamento}` (Loteamento), obrigatório: Id do loteamento.
- `{origem}` (Origem), opcional: De onde tirar os lotes; sem ela, a página aberta no navegador.

Se faltar um argumento obrigatório, pergunte antes de começar.

Este comando altera dados na plataforma. Com o app Brain, cada gravação pede a aprovação do usuário na janela do Brain. Pelo conector remoto, ele só funciona num cliente que mostra o formulário de confirmação do MCP (elicitação), e cada gravação é confirmada nesse formulário; sem ele, as ferramentas que gravam não aparecem: diga isso ao usuário e pare.

## Com o app Brain

Quando a ferramenta `brain_status` do servidor `brain` aparece, o Brain é o app neste computador:

Monte os lotes do loteamento {loteamento} a partir de {origem}. Veja o loteamento com lotting_get (situação e o que falta) e o formulário de lote com lotting_lot_get. Leia a origem (browser_current_page, ou o arquivo). Salve em grupos de até 50 com lotting_lots_save: modo complementar para só preencher o que falta, atualizar para substituir. Eu aprovo a tabela na janela do Brain. Depois, mande as fotos de cada lote com lot_photos_upload e os documentos da página do lote ou do leilão no site (edital, laudo, matrícula) com site_documents_upload, pelos caminhos dos arquivos neste computador; não use o painel para isso.

Sem o argumento `{origem}`, use "a página aberta no navegador" no lugar dele.

## Pelo conector remoto

Sem a ferramenta `brain_status`, o Brain é o conector remoto da plataforma:

Monte os lotes do loteamento {loteamento} a partir de {origem}. Veja o loteamento com lotting_get (situação e o que falta) e o formulário de lote com lotting_lot_get. Salve em grupos de até 50 com lotting_lots_save: modo complementar para só preencher o que falta, atualizar para substituir. Eu confirmo no formulário que aparece na conversa e posso deixar lotes de fora. Fotos e documentos do site não vão por este conector: eu os envio pelo app Brain.

Sem o argumento `{origem}`, use "a planilha ou o documento que eu mandar nesta conversa" no lugar dele.
