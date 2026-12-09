---
description: "Prazos das licitações nos próximos 7 dias, por dia e tipo, com órgão, UF, responsável e link, e os vencidos."
argument-hint: "[periodo]"
disable-model-invocation: true
---

<!-- Gerado do comando pronto prazos_da_semana do app Brain. Uma versão nova do plugin substitui este arquivo; mudanças feitas aqui se perdem. -->

Rode o comando pronto **Prazos de licitações da semana** (`prazos_da_semana`) do Brain com as ferramentas do servidor MCP `brain` (no Claude Code, `mcp__brain__*`): o app Brain neste computador ou o conector remoto da plataforma, o que estiver conectado. Se nenhuma ferramenta do `brain` aparecer, diga ao usuário para abrir o app Brain e conectar a plataforma, ou para adicionar o conector remoto, e pare.

O que veio depois do comando: $ARGUMENTS

Leia como:

- `{periodo}` (Período), opcional: Período dos prazos (de AAAA-MM-DD a AAAA-MM-DD, até 92 dias); sem ele, os próximos 7 dias.

## Com {periodo}

Mostre os prazos de licitações da semana: chame tender_deadlines com from e to do período {periodo}. Agrupe por dia e, dentro do dia, por tipo de prazo, com o órgão, a UF, a hora quando houver, a etapa, o responsável e o id e o links.brain de cada licitação, e marque as datas que a plataforma calculou (calculated), que pedem conferir os feriados municipais. Depois destaque os prazos já vencidos com tender_search (deadline overdue): órgão, UF, próximo prazo, responsável, id e links.brain. Sem a responsabilidade Licitações, diga isso.

## Sem {periodo}

Mostre os prazos de licitações da semana: chame tender_deadlines sem from e to, que traz os próximos 7 dias, o mesmo período da Visão geral da página Licitações. Agrupe por dia e, dentro do dia, por tipo de prazo, com o órgão, a UF, a hora quando houver, a etapa, o responsável e o id e o links.brain de cada licitação, e marque as datas que a plataforma calculou (calculated), que pedem conferir os feriados municipais. Depois destaque os prazos já vencidos com tender_search (deadline overdue): órgão, UF, próximo prazo, responsável, id e links.brain. Sem a responsabilidade Licitações, diga isso.
