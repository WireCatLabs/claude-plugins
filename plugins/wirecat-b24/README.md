# WireCat for Bitrix24

Read and change deals, leads, contacts and companies in your Bitrix24 portal through the b24 command line tool.

This plugin holds one skill, `bitrix24-cli`: instructions that teach Claude how to use the `b24` command. It holds no
code, no MCP server and no hooks. It sends nothing anywhere by itself.

## What you need

- [Claude Code](https://code.claude.com/docs), or another Claude app that can run commands on your own computer.
  In claude.ai chat the skill loads, but `b24` is not there to run.
- The `b24` command, installed with `npm install -g @wirecat/bitrix24-cli`. The [installation
  guide](https://wirecat.dev/en/docs/b24/installation) covers the other ways to install it.

## Install

In your shell:

```sh
claude plugin marketplace add WireCatLabs/claude-plugins
claude plugin install wirecat-b24@wirecat
```

Or in a Claude Code session: `/plugin install wirecat-b24 --marketplace WireCatLabs/claude-plugins`.

## What the skill makes Claude do

When you ask about Bitrix24, Claude runs `b24` commands on your computer, as you. `b24` keeps its data in a local store
on your computer and talks only to the services you connect it to, with the accounts you sign in with. See [the b24
documentation](https://wirecat.dev/en/docs/b24) and the [privacy policy](https://wirecat.dev/en/privacy).

## Where your data goes

The plugin itself sends nothing. When Claude runs the tool, the tool talks only to:

- **Your Bitrix24 portal**, through the inbound webhook you make there: to copy the CRM and its calls, and to change
  records when you ask.
- **A WireCat page in your browser** (`wirecat.dev/webhooks/apps/b24-callback`), only when you sign in through a local
  application instead of a webhook: it passes the one-time sign-in code from Bitrix24 to the tool on your computer.
- **A speech service you choose** (OpenAI or another OpenAI-compatible service), only if you set transcription to it. By
  default recordings are transcribed on your computer, and no recording leaves it.
- **An embedding service you choose**, only if you set one up for search by meaning (for example OpenAI). By default
  search runs on your computer.
- **Hugging Face**, only to download a model the first time a feature needs one. It sends none of your data there.

What the tool downloads stays in its local store on your computer, until you delete it. Apart from the sign-in step
above, neither the plugin nor the tool sends anything to WireCat. Only WireCat Desktop, a separate app, sends a bug
report to WireCat, and only when you choose "Report this".

## Where the skill comes from

The skill is a copy of `skills/bitrix24-cli/` from the latest npm release of `@wirecat/bitrix24-cli`
([source](https://github.com/WireCatLabs/bitrix24-cli)). The plugin's `version` is that release. Report problems with
the skill in [that repository's issues](https://github.com/WireCatLabs/bitrix24-cli/issues).

## License

Apache-2.0, the same as `@wirecat/bitrix24-cli`.
