# WireCat for Slack

Read, search and send messages in your Slack workspace through the slk command line tool.

This plugin holds one skill, `slack-cli`: instructions that teach Claude how to use the `slk` command. It holds no code,
no MCP server and no hooks. It sends nothing anywhere by itself.

## What you need

- [Claude Code](https://code.claude.com/docs), or another Claude app that can run commands on your own computer.
  In claude.ai chat the skill loads, but `slk` is not there to run.
- The `slk` command, installed with `npm install -g @wirecat/slack-cli`. The [installation
  guide](https://wirecat.dev/en/docs/slk/installation) covers the other ways to install it.

## Install

In your shell:

```sh
claude plugin marketplace add WireCatLabs/claude-plugins
claude plugin install wirecat-slack@wirecat
```

Or in a Claude Code session: `/plugin install wirecat-slack --marketplace WireCatLabs/claude-plugins`.

## What the skill makes Claude do

When you ask about Slack, Claude runs `slk` commands on your computer, as you. `slk` keeps its data in a local store on
your computer and talks only to the services you connect it to, with the accounts you sign in with. See [the slk
documentation](https://wirecat.dev/en/docs/slk) and the [privacy policy](https://wirecat.dev/en/privacy).

## Where your data goes

The plugin itself sends nothing. When Claude runs the tool, the tool talks only to:

- **Slack's API**, with the user token of the app you create: to read your channels and messages, and to send, edit or
  react when you ask.

What the tool downloads stays in its local store on your computer, until you delete it. Neither the plugin nor the tool
sends anything to WireCat. Only WireCat Desktop, a separate app, sends a bug report to WireCat, and only when you choose
"Report this".

## Where the skill comes from

The skill is a copy of `skills/slack-cli/` from the latest npm release of `@wirecat/slack-cli`
([source](https://github.com/WireCatLabs/slack-cli)). The plugin's `version` is that release. Report problems with the
skill in [that repository's issues](https://github.com/WireCatLabs/slack-cli/issues).

## License

Apache-2.0, the same as `@wirecat/slack-cli`.
