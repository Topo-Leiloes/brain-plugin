---
description: "Diário de Leilão, Livro de Conta Corrente e livro talão de um leiloeiro no período, os mesmos arquivos do painel, salvos numa pasta, com o talão por mês e o resumo das notas de venda."
argument-hint: "<leiloeiro> <inicio> <fim> [livros] [pasta]"
disable-model-invocation: true
---

<!-- Gerado do comando pronto livros_da_junta do app Brain. Uma versão nova do plugin substitui este arquivo; mudanças feitas aqui se perdem. -->

Rode o comando pronto **Livros da Junta** (`livros_da_junta`) do Brain com as ferramentas do servidor MCP `brain` (no Claude Code, `mcp__brain__*`): o app Brain neste computador ou o conector remoto da plataforma, o que estiver conectado. Se nenhuma ferramenta do `brain` aparecer, diga ao usuário para abrir o app Brain e conectar a plataforma, ou para adicionar o conector remoto, e pare.

O que veio depois do comando: $ARGUMENTS

Leia como:

- `{leiloeiro}` (Leiloeiro), obrigatório: Nome ou matrícula do leiloeiro na Junta Comercial; várias matrículas da mesma pessoa, separadas por vírgula, dão um só livro.
- `{inicio}` (Início), obrigatório: Primeiro dia do período (AAAA-MM-DD).
- `{fim}` (Fim), obrigatório: Último dia do período (AAAA-MM-DD), que entra no livro.
- `{livros}` (Livros), opcional: diario, conta_corrente e talao; sem ele, os três.
- `{pasta}` (Pasta), opcional: Pasta dentro da pasta de exportação deste computador, só no app; sem ela, Livros da Junta.

Se faltar um argumento obrigatório, pergunte antes de começar.

## Com o app Brain

Quando a ferramenta `brain_status` do servidor `brain` aparece, o Brain é o app neste computador:

Gere os livros da Junta Comercial do leiloeiro {leiloeiro} de {inicio} a {fim} (o último dia entra): {livros}. Ache o cadastro com auctioneer_search (q com o nome ou a matrícula) e confirme com auctioneer_get o nome, a matrícula e a junta; se vier mais de um cadastro, pergunte quais entram: matrículas da mesma pessoa vão juntas em auctioneer_ids (até 10), num só livro, como no painel. Peça cada livro com auctioneer_book (auctioneer_id ou auctioneer_ids, book, from {inicio} e to o dia seguinte a {fim}, folder {pasta} e, no talão, extract true, que extrai o ZIP com uma pasta por mês e o indice.xlsx). Um livro na_fila ou gerando ainda não ficou pronto: chame auctioneer_book de novo com o id, o mesmo folder e, no talão, extract, até ficar pronto; vazio é o talão sem nota no período, e falhou traz o motivo. As cópias das notas vêm só do talão, nunca de document_download nota a nota. Resuma as notas de venda com invoice_search (auctioneer_id ou auctioneer_ids e o mesmo período): quantas emitidas e quantas canceladas, com o motivo de cada cancelada, e a soma do valor de venda, por matrícula quando houver mais de uma (auction.auctioneer_id), porque cada matrícula numera as próprias notas; acima de 200 notas, use dataset_export (operation invoice_search). No fim, liste onde ficou cada arquivo (caminho) com o id do pedido e o do arquivo na lista de arquivos do painel, e os ids e os links (links.panel) das notas citadas. Avise que: o filtro é o cadastro do leiloeiro, não a UF do leilão, então uma matrícula pode trazer leilões de outros estados; o valor líquido é igual ao de venda, porque a plataforma não registra despesas do comitente; nota sem documento ou com o arquivo ausente vem listada no indice.xlsx do talão, sem a cópia. Não altere nada. Os arquivos ficam na pasta até o usuário apagar; ofereça salvá-los no Drive com drive_save.

Sem o argumento `{livros}`, use "diario, conta_corrente e talao" no lugar dele.
Sem o argumento `{pasta}`, use "Livros da Junta" no lugar dele.

## Pelo conector remoto

Sem a ferramenta `brain_status`, o Brain é o conector remoto da plataforma:

Gere os livros da Junta Comercial do leiloeiro {leiloeiro} de {inicio} a {fim} (o último dia entra): {livros}. Ache o cadastro com auctioneer_search (q com o nome ou a matrícula) e confirme com auctioneer_get o nome, a matrícula e a junta; se vier mais de um cadastro, pergunte quais entram: matrículas da mesma pessoa vão juntas em auctioneer_ids (até 10), num só livro, como no painel. Peça cada livro com auctioneer_book (auctioneer_id ou auctioneer_ids, book, from {inicio} e to o dia seguinte a {fim}); o talão vem em ZIP, com uma pasta por mês e o indice.xlsx. Um livro na_fila ou gerando ainda não ficou pronto: chame auctioneer_book de novo com o id até ficar pronto; vazio é o talão sem nota no período, e falhou traz o motivo. As cópias das notas vêm só do talão, nunca de document_download nota a nota. Resuma as notas de venda com invoice_search (auctioneer_id ou auctioneer_ids e o mesmo período): quantas emitidas e quantas canceladas, com o motivo de cada cancelada, e a soma do valor de venda, por matrícula quando houver mais de uma (auction.auctioneer_id), porque cada matrícula numera as próprias notas; acima de 200 notas, use dataset_export (operation invoice_search). No fim, liste o link de cada livro, que vale 1 hora, com o id do pedido e o do arquivo na lista de arquivos do painel, e os ids e os links (links.panel) das notas citadas. Avise que: o filtro é o cadastro do leiloeiro, não a UF do leilão, então uma matrícula pode trazer leilões de outros estados; o valor líquido é igual ao de venda, porque a plataforma não registra despesas do comitente; nota sem documento ou com o arquivo ausente vem listada no indice.xlsx do talão, sem a cópia. Não altere nada.

Sem o argumento `{livros}`, use "diario, conta_corrente e talao" no lugar dele.
Sem o argumento `{pasta}`, use "Livros da Junta" no lugar dele.
