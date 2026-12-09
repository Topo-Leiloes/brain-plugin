---
description: "Cadastro de um lote conferido contra o edital do leilão: anexos, valores por praça, incremento, comissão, impostos e texto, com quem cadastrou cada ponto."
argument-hint: "<lote>"
disable-model-invocation: true
---

<!-- Gerado do comando pronto conferir_lote do app Brain. Uma versão nova do plugin substitui este arquivo; mudanças feitas aqui se perdem. -->

Rode o comando pronto **Conferir lote** (`conferir_lote`) do Brain com as ferramentas do servidor MCP `brain` (no Claude Code, `mcp__brain__*`): o app Brain neste computador ou o conector remoto da plataforma, o que estiver conectado. Se nenhuma ferramenta do `brain` aparecer, diga ao usuário para abrir o app Brain e conectar a plataforma, ou para adicionar o conector remoto, e pare.

O que veio depois do comando: $ARGUMENTS

Leia como:

- `{lote}` (Lote), obrigatório: Id do lote, ou o leilão e o número do lote.

Se faltar um argumento obrigatório, pergunte antes de começar.

## Com o app Brain

Quando a ferramenta `brain_status` do servidor `brain` aparece, o Brain é o app neste computador:

Confira o cadastro do lote {lote} contra o edital do leilão dele. Com o leilão e o número, ache o lote com lot_search (auction_id e number). Abra o lote com lot_get e lot_form (lot_id, os valores atuais com rótulos), o leilão com auction_get (praças, leiloeiro, comitente) e o processo com process_get. Busque os documentos com document_search pelo lot_id e pelo auction_id do leilão. Leia o edital: document_get traz o texto de um edital sem arquivo; um edital em arquivo, baixe com document_download e leia o arquivo. Se não conseguir lê-lo, diga e confira o resto. Confira: (1) edital contra cadastro: datas e horários de cada praça, avaliação e lance mínimo de cada praça com o percentual que o edital manda, leiloeiro e registro (matrícula e junta), comitente, número do processo, vara e partes, comissão, taxas, ICMS e outros impostos, incremento, entrada e parcelas, ônus e débitos, prazo e regras de habilitação, venda condicional e a descrição do bem; (2) anexos: fotos, edital no leilão, matrícula, avaliação ou laudo; (3) coerência: lote, leilão e processo descrevem o mesmo bem (matrícula, endereço, área), praças em ordem e no futuro, valores coerentes entre as praças, praça sem data de liberação de lances, lote inativo ou marcado como teste; (4) campos vazios que não são obrigatórios mas costumam ser preenchidos, como o termo de aceite; (5) texto: ortografia, gramática, digitação e números divergentes no título e na descrição. Para cada problema, traga quem cadastrou ou alterou aquele campo e quando, com change_search (entity auction, lot ou process e entity_id); isso pede a responsabilidade Auditoria: sem ela, diga e siga sem os nomes. Responda primeiro com o que confere e depois com os problemas em três níveis: Erro (diverge do edital ou de outro registro), Faltando (anexo ou campo vazio que costuma ser preenchido) e Verificar (pode ser intencional), cada um com o valor do cadastro, o do edital, o id e o link (links.panel) para ajustar. Não altere nada; no fim, ofereça corrigir os erros (os campos com auction_update e lots_update; a situação, oculto e destaque com auction_status_update e lots_status_update; as fotos e os documentos do site que faltam, com lot_photos_upload e site_documents_upload, se eu der os arquivos), com a minha aprovação na janela do Brain.

## Pelo conector remoto

Sem a ferramenta `brain_status`, o Brain é o conector remoto da plataforma:

Confira o cadastro do lote {lote} contra o edital do leilão dele. Com o leilão e o número, ache o lote com lot_search (auction_id e number). Abra o lote com lot_get e lot_form (lot_id, os valores atuais com rótulos), o leilão com auction_get (praças, leiloeiro, comitente) e o processo com process_get. Busque os documentos com document_search pelo lot_id e pelo auction_id do leilão. Leia o edital: document_get traz o texto de um edital sem arquivo; um edital em arquivo, document_download devolve um link de 1 hora para ele: leia o arquivo por esse link se puder. Se não conseguir lê-lo, diga e confira o resto. Confira: (1) edital contra cadastro: datas e horários de cada praça, avaliação e lance mínimo de cada praça com o percentual que o edital manda, leiloeiro e registro (matrícula e junta), comitente, número do processo, vara e partes, comissão, taxas, ICMS e outros impostos, incremento, entrada e parcelas, ônus e débitos, prazo e regras de habilitação, venda condicional e a descrição do bem; (2) anexos: fotos, edital no leilão, matrícula, avaliação ou laudo; (3) coerência: lote, leilão e processo descrevem o mesmo bem (matrícula, endereço, área), praças em ordem e no futuro, valores coerentes entre as praças, praça sem data de liberação de lances, lote inativo ou marcado como teste; (4) campos vazios que não são obrigatórios mas costumam ser preenchidos, como o termo de aceite; (5) texto: ortografia, gramática, digitação e números divergentes no título e na descrição. Para cada problema, traga quem cadastrou ou alterou aquele campo e quando, com change_search (entity auction, lot ou process e entity_id); isso pede a responsabilidade Auditoria: sem ela, diga e siga sem os nomes. Responda primeiro com o que confere e depois com os problemas em três níveis: Erro (diverge do edital ou de outro registro), Faltando (anexo ou campo vazio que costuma ser preenchido) e Verificar (pode ser intencional), cada um com o valor do cadastro, o do edital, o id e o link (links.panel) para ajustar. Não altere nada; no fim, ofereça corrigir os erros, com a minha confirmação no formulário que aparece na conversa. Se as ferramentas de alterar não estiverem disponíveis neste cliente, diga o que corrigir e onde, pelos links do painel.
