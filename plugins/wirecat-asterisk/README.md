# WireCat for Asterisk

Search and transcribe your Asterisk PBX calls and their recordings through the pbx command line tool.

This plugin holds one skill, `asterisk-cli`: instructions that teach Claude how to use the `pbx` command. It holds no
code, no MCP server and no hooks. It sends nothing anywhere by itself.

## What you need

- [Claude Code](https://code.claude.com/docs), or another Claude app that can run commands on your own computer.
  In claude.ai chat the skill loads, but `pbx` is not there to run.
- The `pbx` command, installed with `npm install -g @wirecat/asterisk-cli`. The [installation
  guide](https://wirecat.dev/en/docs/pbx/installation) covers the other ways to install it.

## Install

In your shell:

```sh
claude plugin marketplace add WireCatLabs/claude-plugins
claude plugin install wirecat-asterisk@wirecat
```

Or in a Claude Code session: `/plugin install wirecat-asterisk --marketplace WireCatLabs/claude-plugins`.

## What the skill makes Claude do

When you ask about Asterisk PBX, Claude runs `pbx` commands on your computer, as you. `pbx` keeps its data in a local
store on your computer and talks only to the services you connect it to, with the accounts you sign in with. See [the
pbx documentation](https://wirecat.dev/en/docs/pbx) and the [privacy policy](https://wirecat.dev/en/privacy).

## Where your data goes

The plugin itself sends nothing. When Claude runs the tool, the tool talks only to:

- **Your Asterisk call records and recordings**: the `Master.csv` file or the MySQL or PostgreSQL database you point it
  at, and the folder of recordings. It only reads them.
- **A speech service you choose** (OpenAI or another OpenAI-compatible service), only if you set transcription to it. By
  default recordings are transcribed on your computer, and no recording leaves it.
- **An embedding service you choose**, only if you set one up for search by meaning (for example OpenAI). By default
  search runs on your computer.
- **Hugging Face**, only to download a model the first time a feature needs one. It sends none of your data there.

What the tool downloads stays in its local store on your computer, until you delete it. Neither the plugin nor the tool
sends anything to WireCat. Only WireCat Desktop, a separate app, sends a bug report to WireCat, and only when you choose
"Report this".

## Where the skill comes from

The skill is a copy of `skills/asterisk-cli/` from the latest npm release of `@wirecat/asterisk-cli`
([source](https://github.com/WireCatLabs/asterisk-cli)). The plugin's `version` is that release. Report problems with
the skill in [that repository's issues](https://github.com/WireCatLabs/asterisk-cli/issues).

## License

Apache-2.0, the same as `@wirecat/asterisk-cli`.
