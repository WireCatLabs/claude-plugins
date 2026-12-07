# WireCat for Beeline Cloud PBX

Search and transcribe your company's Beeline Cloud PBX call recordings through the beeline command line tool.

This plugin holds one skill, `beeline-cli`: instructions that teach Claude how to use the `beeline` command. It holds no
code, no MCP server and no hooks. It sends nothing anywhere by itself.

## What you need

- [Claude Code](https://code.claude.com/docs), or another Claude app that can run commands on your own computer.
  In claude.ai chat the skill loads, but `beeline` is not there to run.
- The `beeline` command, installed with `npm install -g @wirecat/beeline-cli`. The [installation
  guide](https://wirecat.dev/en/docs/installation) covers the other ways to install it.

## Install

In your shell:

```sh
claude plugin marketplace add WireCatLabs/claude-plugins
claude plugin install wirecat-beeline@wirecat
```

Or in a Claude Code session: `/plugin install wirecat-beeline --marketplace WireCatLabs/claude-plugins`.

## What the skill makes Claude do

When you ask about Beeline Cloud PBX, Claude runs `beeline` commands on your computer, as you. `beeline` keeps its data
in a local store on your computer and talks only to the services you connect it to, with the accounts you sign in with.
See [the beeline documentation](https://wirecat.dev/en/docs/beeline) and the [privacy
policy](https://wirecat.dev/en/privacy).

## Where your data goes

The plugin itself sends nothing. When Claude runs the tool, the tool talks only to:

- **Beeline Cloud PBX's API**, with the token from your Cloud PBX account: to download call records and recordings.
- **A speech service you choose** (OpenAI or another OpenAI-compatible service), only if you set transcription to it.
  By default recordings are transcribed on your computer, and no recording leaves it.
- **Hugging Face**, only to download the speech model the first time. It sends none of your data there.

What the tool downloads stays in its local store on your computer, until you delete it. Neither the plugin nor the tool
sends anything to WireCat. Only WireCat Desktop, a separate app, sends a bug report to WireCat, and only when you choose
"Report this".

## Where the skill comes from

The skill is a copy of `skills/beeline-cli/` from the latest npm release of `@wirecat/beeline-cli`
([source](https://github.com/WireCatLabs/beeline-cli)). The plugin's `version` is that release. Report problems with the
skill in [that repository's issues](https://github.com/WireCatLabs/beeline-cli/issues).

## License

Apache-2.0, the same as `@wirecat/beeline-cli`.
