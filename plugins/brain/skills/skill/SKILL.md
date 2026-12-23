---
description: "Roda uma skill da equipe, ou um comando pronto, pelo nome, com o que vier depois dele."
argument-hint: "<nome> [argumentos]"
disable-model-invocation: true
---

<!-- Gerado do comando pronto skill do app Brain. Uma versão nova do plugin substitui este arquivo; mudanças feitas aqui se perdem. -->

Rode o comando pronto **Rodar uma skill** (`skill`) do Brain com as ferramentas do servidor MCP `brain` (no Claude Code, `mcp__brain__*`): o app Brain neste computador ou o conector remoto da plataforma, o que estiver conectado. Se nenhuma ferramenta do `brain` aparecer, diga ao usuário para abrir o app Brain e conectar a plataforma, ou para adicionar o conector remoto, e pare.

O que veio depois do comando: $ARGUMENTS

Leia como:

- `{nome}` (Skill), obrigatório: Nome ou #id da skill, ou o nome de um comando pronto.
- `{argumentos}` (Argumentos), opcional: O que a skill pede, como o número do leilão.

Se faltar um argumento obrigatório, pergunte antes de começar.

## Pedido

Rode a skill {nome} do Brain com o que veio depois do nome: {argumentos}. Chame skill_get com name igual ao nome da skill e input igual a esse texto, e siga o pedido (request) que ela devolver. Se ela não existir, liste as skills com skill_search e pergunte qual era.

Sem o argumento `{argumentos}`, use "nada" no lugar dele.
