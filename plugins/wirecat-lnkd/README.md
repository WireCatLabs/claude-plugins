# WireCat for LinkedIn

Read your own LinkedIn messages, connections and profile, and publish your posts, through the lnkd command line tool.

This plugin holds one skill, `linkedin-cli`: instructions that teach Claude how to use the `lnkd` command. It holds no
code, no MCP server and no hooks. It sends nothing anywhere by itself.

## What you need

- [Claude Code](https://code.claude.com/docs), or another Claude app that can run commands on your own computer.
  In claude.ai chat the skill loads, but `lnkd` is not there to run.
- The `lnkd` command, installed with `npm install -g @wirecat/linkedin-cli`. The [installation
  guide](https://wirecat.dev/en/docs/lnkd/installation) covers the other ways to install it.

## Install

In your shell:

```sh
claude plugin marketplace add WireCatLabs/claude-plugins
claude plugin install wirecat-lnkd@wirecat
```

Or in a Claude Code session: `/plugin install wirecat-lnkd --marketplace WireCatLabs/claude-plugins`.

## What the skill makes Claude do

When you ask about LinkedIn, Claude runs `lnkd` commands on your computer, as you. `lnkd` keeps its data in a local
store on your computer and talks only to the services you connect it to, with the accounts you sign in with. See [the
lnkd documentation](https://wirecat.dev/en/docs/lnkd) and the [privacy policy](https://wirecat.dev/en/privacy).

## Where your data goes

The plugin itself sends nothing. When Claude runs the tool, the tool talks only to:

- **LinkedIn's API** (`api.linkedin.com`), with the token of the app you register: to read your own data, and to publish
  or delete a post only when you ask. It never sends a message or accepts an invitation.

What the tool downloads stays in its local store on your computer, until you delete it. Neither the plugin nor the tool
sends anything to WireCat. Only WireCat Desktop, a separate app, sends a bug report to WireCat, and only when you choose
"Report this".

## Where the skill comes from

The skill is a copy of `skills/linkedin-cli/` from the latest npm release of `@wirecat/linkedin-cli`
([source](https://github.com/WireCatLabs/linkedin-cli)). The plugin's `version` is that release. Report problems with
the skill in [that repository's issues](https://github.com/WireCatLabs/linkedin-cli/issues).

## License

Apache-2.0, the same as `@wirecat/linkedin-cli`.
