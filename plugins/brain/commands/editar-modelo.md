---
description: "Baixa um modelo de documento do painel, edita o .docx mantendo as variáveis e troca o arquivo com aprovação, guardando o anterior para voltar."
argument-hint: "<modelo> [mudanca]"
disable-model-invocation: true
---

<!-- Gerado do comando pronto editar_modelo do app Brain. Uma versão nova do plugin substitui este arquivo; mudanças feitas aqui se perdem. -->

Rode o comando pronto **Editar modelo de documento** (`editar_modelo`) do Brain com as ferramentas do servidor MCP `brain` (no Claude Code, `mcp__brain__*`): o app Brain neste computador ou o conector remoto da plataforma, o que estiver conectado. Se nenhuma ferramenta do `brain` aparecer, diga ao usuário para abrir o app Brain e conectar a plataforma, ou para adicionar o conector remoto, e pare.

O que veio depois do comando: $ARGUMENTS

Leia como:

- `{modelo}` (Modelo), obrigatório: Nome ou id do modelo, ou a categoria do painel.
- `{mudanca}` (Mudança), opcional: O que mudar no texto do modelo.

Se faltar um argumento obrigatório, pergunte antes de começar.

## Com o app Brain

Quando a ferramenta `brain_status` do servidor `brain` aparece, o Brain é o app neste computador:

Edite o modelo de documento {modelo}: {mudanca}. Ache o modelo com document_template_search (pelo nome ou pela categoria do painel) e baixe-o com document_template_download, que traz o caminho do .docx, a revision e as variáveis. Edite uma cópia do arquivo (com a skill de docx, se houver) mudando só o que pedi: mantenha cada variável inteira, com o cifrão, as chaves e o mesmo nome, e use só as do modelo e as da tela Variáveis do painel (Modelos docs). Antes de trocar, me mostre o que mudou no texto. Troque com document_template_replace (o path do arquivo editado e a revision do download), e eu aprovo na janela do Brain vendo as variáveis que ficam, as que saem e as novas. Se a plataforma recusar o arquivo, corrija o que ela disse e tente de novo. Para desfazer, document_template_get mostra as versões guardadas e document_template_replace com version_id volta a uma delas.

Sem o argumento `{mudanca}`, use "a mudança que eu pedir" no lugar dele.

## Pelo conector remoto

Sem a ferramenta `brain_status`, o Brain é o conector remoto da plataforma:

Mostre o modelo de documento {modelo}: ache-o com document_template_search e leia document_template_get, com as variáveis que o arquivo usa, as que o gerador não preenche e as versões guardadas. Baixar, editar e trocar o arquivo do modelo ficam no app Brain, porque o conector remoto não recebe arquivos: diga isso e explique o que pedir no app.

Sem o argumento `{mudanca}`, use "a mudança que eu pedir" no lugar dele.
