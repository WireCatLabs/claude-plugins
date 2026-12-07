# WireCat for Yandex Disk

Search the Yandex Disk folders you choose and work with their files through the ydisk command line tool.

This plugin holds one skill, `yandex-disk-cli`: instructions that teach Claude how to use the `ydisk` command. It holds
no code, no MCP server and no hooks. It sends nothing anywhere by itself.

## What you need

- [Claude Code](https://code.claude.com/docs), or another Claude app that can run commands on your own computer.
  In claude.ai chat the skill loads, but `ydisk` is not there to run.
- The `ydisk` command, installed with `npm install -g @wirecat/yandex-disk-cli`. The [installation
  guide](https://wirecat.dev/en/docs/ydisk/installation) covers the other ways to install it.

## Install

In your shell:

```sh
claude plugin marketplace add WireCatLabs/claude-plugins
claude plugin install wirecat-ydisk@wirecat
```

Or in a Claude Code session: `/plugin install wirecat-ydisk --marketplace WireCatLabs/claude-plugins`.

## What the skill makes Claude do

When you ask about Yandex Disk, Claude runs `ydisk` commands on your computer, as you. `ydisk` keeps its data in a local
store on your computer and talks only to the services you connect it to, with the accounts you sign in with. See [the
ydisk documentation](https://wirecat.dev/en/docs/ydisk) and the [privacy policy](https://wirecat.dev/en/privacy).

## Where your data goes

The plugin itself sends nothing. When Claude runs the tool, the tool talks only to:

- **Yandex Disk's API**, with the OAuth token of the app you register: to download the folders you choose, and to upload
  or change files when you ask.
- **An embedding service you choose**, only if you set one up for search by meaning (for example OpenAI). By default
  search runs on your computer.
- **Hugging Face**, only to download a model the first time a feature needs one. It sends none of your data there.

What the tool downloads stays in its local store on your computer, until you delete it. Neither the plugin nor the tool
sends anything to WireCat. Only WireCat Desktop, a separate app, sends a bug report to WireCat, and only when you choose
"Report this".

## Where the skill comes from

The skill is a copy of `skills/yandex-disk-cli/` from the latest npm release of `@wirecat/yandex-disk-cli`
([source](https://github.com/WireCatLabs/yandex-disk-cli)). The plugin's `version` is that release. Report problems with
the skill in [that repository's issues](https://github.com/WireCatLabs/yandex-disk-cli/issues).

## License

Apache-2.0, the same as `@wirecat/yandex-disk-cli`.
