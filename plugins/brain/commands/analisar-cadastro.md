---
description: "Ficha e documentos de um cliente conferidos entre si: o que falta, o que diverge e o que verificar, com as correções e a situação oferecidas para aprovação."
argument-hint: "<cliente>"
disable-model-invocation: true
---

<!-- Gerado do comando pronto analisar_cadastro do app Brain. Uma versão nova do plugin substitui este arquivo; mudanças feitas aqui se perdem. -->

Rode o comando pronto **Analisar cadastro** (`analisar_cadastro`) do Brain com as ferramentas do servidor MCP `brain` (no Claude Code, `mcp__brain__*`): o app Brain neste computador ou o conector remoto da plataforma, o que estiver conectado. Se nenhuma ferramenta do `brain` aparecer, diga ao usuário para abrir o app Brain e conectar a plataforma, ou para adicionar o conector remoto, e pare.

O que veio depois do comando: $ARGUMENTS

Leia como:

- `{cliente}` (Cliente), obrigatório: CPF, CNPJ, e-mail, telefone, nome ou id.

Se faltar um argumento obrigatório, pergunte antes de começar.

## Com o app Brain

Quando a ferramenta `brain_status` do servidor `brain` aparece, o Brain é o app neste computador:

Analise o cadastro do cliente {cliente}. Ache-o com user_search (documento, e-mail ou telefone só inteiros; ou o nome) e leia a ficha com user_form: a situação, os campos que o painel pede e estão vazios (required), os documentos obrigatórios que faltam (requirements) e o que impede liberar (release_blocked). Veja cada documento enviado com user_document_view e confira com a ficha: nome, CPF, RG, filiação, data de nascimento, endereço e a data do comprovante; compare a foto da prova de vida (photo) com a do documento. Responda com o que confere e depois Faltando, Divergente e Verificar, cada item com o documento ou o campo e o link do painel (links.panel de user_get). Não altere nada sem o meu pedido: ofereça marcar como verificados os documentos conferidos (user_documents_update), corrigir a ficha (user_update) e registrar a pendência com a orientação ou liberar (user_status_update), cada um com a minha aprovação; avise o cliente só se eu pedir. Pede a responsabilidade Cadastros e a liberação de dados completos de usuários.

## Pelo conector remoto

Sem a ferramenta `brain_status`, o Brain é o conector remoto da plataforma:

Analise o cadastro do cliente {cliente}. Ache-o com user_search (documento, e-mail ou telefone só inteiros; ou o nome) e leia a ficha com user_form: a situação, os campos que o painel pede e estão vazios (required), os documentos obrigatórios que faltam (requirements) e o que impede liberar (release_blocked). Os arquivos dos documentos não vêm por este conector: analise a ficha e diga que a conferência dos documentos se faz no app Brain. Responda com o que confere e depois Faltando, Divergente e Verificar, cada item com o documento ou o campo e o link do painel (links.panel de user_get). Não altere nada sem o meu pedido: ofereça corrigir a ficha e registrar a pendência com a orientação, cada um com a minha confirmação no formulário que aparece na conversa; liberar e verificar documentos ficam no app Brain; avise o cliente só se eu pedir. Pede a responsabilidade Cadastros e a liberação de dados completos de usuários.
