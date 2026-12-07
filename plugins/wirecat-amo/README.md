# WireCat for amoCRM and Kommo

Read and change deals, contacts and companies in your amoCRM or Kommo account through the amo command line tool.

This plugin holds one skill, `amo-cli`: instructions that teach Claude how to use the `amo` command. It holds no code,
no MCP server and no hooks. It sends nothing anywhere by itself.

## What you need

- [Claude Code](https://code.claude.com/docs), or another Claude app that can run commands on your own computer.
  In claude.ai chat the skill loads, but `amo` is not there to run.
- The `amo` command, installed with `npm install -g @wirecat/amo-cli`. The [installation
  guide](https://wirecat.dev/en/docs/amo/installation) covers the other ways to install it.

## Install

In your shell:

```sh
claude plugin marketplace add WireCatLabs/claude-plugins
claude plugin install wirecat-amo@wirecat
```

Or in a Claude Code session: `/plugin install wirecat-amo --marketplace WireCatLabs/claude-plugins`.

## What the skill makes Claude do

When you ask about amoCRM and Kommo, Claude runs `amo` commands on your computer, as you. `amo` keeps its data in a
local store on your computer and talks only to the services you connect it to, with the accounts you sign in with. See
[the amo documentation](https://wirecat.dev/en/docs/amo) and the [privacy policy](https://wirecat.dev/en/privacy).

## Where your data goes

The plugin itself sends nothing. When Claude runs the tool, the tool talks only to:

- **Your amoCRM or Kommo account**, with the token you give it: to copy deals, contacts and companies, and to change
  them when you ask.
- **WireCat's sign-in server** (`connect.wirecat.dev`), only when you choose the one-click sign-in: amoCRM sends it the
  ID and secret key of the integration it makes for you, the tool collects them once, and the server forgets them. A
  sign-in with your own integration passes only the one-time sign-in code through a WireCat page in your browser
  (`wirecat.dev/webhooks/apps/amo-callback`). A token you paste uses neither.
- **An embedding service you choose**, only if you set one up for search by meaning (for example OpenAI). By default
  search runs on your computer.
- **Hugging Face**, only to download a model the first time a feature needs one. It sends none of your data there.

What the tool downloads stays in its local store on your computer, until you delete it. Apart from the sign-in step
above, neither the plugin nor the tool sends anything to WireCat. Only WireCat Desktop, a separate app, sends a bug
report to WireCat, and only when you choose "Report this".

## Where the skill comes from

The skill is a copy of `skills/amo-cli/` from the latest npm release of `@wirecat/amo-cli`
([source](https://github.com/WireCatLabs/amo-cli)). The plugin's `version` is that release. Report problems with the
skill in [that repository's issues](https://github.com/WireCatLabs/amo-cli/issues).

## License

Apache-2.0, the same as `@wirecat/amo-cli`.
