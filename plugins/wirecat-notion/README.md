# WireCat for Notion

Read and change the Notion pages and databases you share with it through the notion command line tool.

This plugin holds one skill, `notion-cli`: instructions that teach Claude how to use the `notion` command. It holds no
code, no MCP server and no hooks. It sends nothing anywhere by itself.

## What you need

- [Claude Code](https://code.claude.com/docs), or another Claude app that can run commands on your own computer.
  In claude.ai chat the skill loads, but `notion` is not there to run.
- The `notion` command, installed with `npm install -g @wirecat/notion-cli`. The [installation
  guide](https://wirecat.dev/en/docs/notion/installation) covers the other ways to install it.

## Install

In your shell:

```sh
claude plugin marketplace add WireCatLabs/claude-plugins
claude plugin install wirecat-notion@wirecat
```

Or in a Claude Code session: `/plugin install wirecat-notion --marketplace WireCatLabs/claude-plugins`.

## What the skill makes Claude do

When you ask about Notion, Claude runs `notion` commands on your computer, as you. `notion` keeps its data in a local
store on your computer and talks only to the services you connect it to, with the accounts you sign in with. See [the
notion documentation](https://wirecat.dev/en/docs/notion) and the [privacy policy](https://wirecat.dev/en/privacy).

## Where your data goes

The plugin itself sends nothing. When Claude runs the tool, the tool talks only to:

- **Notion's API**, with the token you give it, for the pages and databases you share with it: to read them, and to
  change them when you ask.

What the tool downloads stays in its local store on your computer, until you delete it. Neither the plugin nor the tool
sends anything to WireCat. Only WireCat Desktop, a separate app, sends a bug report to WireCat, and only when you choose
"Report this".

## Where the skill comes from

The skill is a copy of `skills/notion-cli/` from the latest npm release of `@wirecat/notion-cli`
([source](https://github.com/WireCatLabs/notion-cli)). The plugin's `version` is that release. Report problems with the
skill in [that repository's issues](https://github.com/WireCatLabs/notion-cli/issues).

## License

Apache-2.0, the same as `@wirecat/notion-cli`.
