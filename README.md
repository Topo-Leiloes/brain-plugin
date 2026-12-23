# Plugins da Topo para o Claude Code

Marketplace do plugin `brain`: os comandos prontos do Brain com nome curto, como `/brain:conferir-leilao 412` e `/brain:relatorio-leilao 412`, e a skill `brain`, que ensina o Claude a usar as plataformas de leilão da Topo.

O repositório é público porque só traz o texto dos comandos e a skill: nenhum domínio, token ou servidor. Instalar não pede conta no GitHub.

## Antes de instalar

O plugin não traz o servidor MCP. As ferramentas vêm de um destes, com o nome `brain`:

- **App Brain** neste computador: em Ajustes › Agentes de IA, conecte o Claude Code.
- **Conector remoto** da plataforma, sem o app: `claude mcp add --transport http brain https://<domínio da plataforma>/mcp` e entre com o login da plataforma pelo `/mcp`. O passo a passo fica no painel, em APIs › Conector remoto.

Sem nenhum dos dois, o comando avisa e para.

## Instalar

No Claude Code:

```text
/plugin marketplace add Topo-Leiloes/brain-plugin
/plugin install brain@topo-leiloes
```

Pelo terminal:

```bash
claude plugin marketplace add Topo-Leiloes/brain-plugin
```

```bash
claude plugin install brain@topo-leiloes
```

Os comandos aparecem como `/brain:<nome>`. Os que alteram dados (`/brain:cadastrar-processo` e `/brain:lotear`) pedem a sua aprovação na janela do Brain ou, pelo conector remoto, no formulário de confirmação da conversa.

## Numa organização

O administrador deixa o marketplace e o plugin habilitados para todos nas configurações gerenciadas do Claude Code (no claude.ai, em Organização › Claude Code › Managed settings, ou no `managed-settings.json`):

```json
{
  "extraKnownMarketplaces": {
    "topo-leiloes": {
      "source": { "source": "github", "repo": "Topo-Leiloes/brain-plugin" },
      "autoUpdate": true
    }
  },
  "env": { "FORCE_AUTOUPDATE_PLUGINS": "1" },
  "enabledPlugins": { "brain@topo-leiloes": true }
}
```

`FORCE_AUTOUPDATE_PLUGINS` mantém a atualização do plugin mesmo onde a atualização automática do Claude Code está desligada.

## Conteúdo

A pasta `plugins/brain` é gerada pelo repositório do Brain a cada versão (`wails3 task plugin`), a partir dos comandos prontos e da skill do app. Não edite à mão: a próxima geração substitui.
