---
description: "Cadastro, pendências, habilitações, lances, arrematações e mensagens recebidas de um cliente."
argument-hint: "<cliente>"
disable-model-invocation: true
---

<!-- Gerado do comando pronto dossie_cliente do app Brain. Uma versão nova do plugin substitui este arquivo; mudanças feitas aqui se perdem. -->

Rode o comando pronto **Dossiê do cliente** (`dossie_cliente`) do Brain com as ferramentas do servidor MCP `brain` (no Claude Code, `mcp__brain__*`): o app Brain neste computador ou o conector remoto da plataforma, o que estiver conectado. Se nenhuma ferramenta do `brain` aparecer, diga ao usuário para abrir o app Brain e conectar a plataforma, ou para adicionar o conector remoto, e pare.

O que veio depois do comando: $ARGUMENTS

Leia como:

- `{cliente}` (Cliente), obrigatório: CPF, CNPJ, e-mail, telefone, nome ou id.

Se faltar um argumento obrigatório, pergunte antes de começar.

## Pedido

Monte o dossiê do cliente {cliente}. Ache-o com user_search (documento, e-mail ou telefone só inteiros; ou o nome) e user_get com documents. Traga o cadastro, a situação, as verificações, os documentos enviados com a verificação, as pendências abertas e as contagens de habilitações, lances e arrematações; as habilitações (qualification_search com user_id), os lances dos últimos 31 dias (bid_search com user_id) e as mensagens recebidas (message_search com user_id). Pede a responsabilidade Cadastros; asteriscos vêm dos departamentos do usuário: diga isso em vez de adivinhar.
