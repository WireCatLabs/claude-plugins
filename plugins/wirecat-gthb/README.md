# WireCat for GitHub

Search the issues, pull requests, reviews and releases of the GitHub repositories you choose through the gthb command
line tool.

This plugin holds one skill, `github-cli`: instructions that teach Claude how to use the `gthb` command. It holds no
code, no MCP server and no hooks. It sends nothing anywhere by itself.

## What you need

- [Claude Code](https://code.claude.com/docs), or another Claude app that can run commands on your own computer.
  In claude.ai chat the skill loads, but `gthb` is not there to run.
- The `gthb` command, installed with `npm install -g @wirecat/github-cli`. The [installation
  guide](https://wirecat.dev/en/docs/gthb/installation) covers the other ways to install it.

## Install

In your shell:

```sh
claude plugin marketplace add WireCatLabs/claude-plugins
claude plugin install wirecat-gthb@wirecat
```

Or in a Claude Code session: `/plugin install wirecat-gthb --marketplace WireCatLabs/claude-plugins`.

## What the skill makes Claude do

When you ask about GitHub, Claude runs `gthb` commands on your computer, as you. `gthb` keeps its data in a local store
on your computer and talks only to the services you connect it to, with the accounts you sign in with. See [the gthb
documentation](https://wirecat.dev/en/docs/gthb) and the [privacy policy](https://wirecat.dev/en/privacy).

## Where your data goes

The plugin itself sends nothing. When Claude runs the tool, the tool talks only to:

- **GitHub's API**, with the sign-in you give it, for the repositories you pick: to copy them, and to write an issue or
  a comment only when you turn writes on and ask.
- **An embedding service you choose**, only if you set one up for search by meaning (for example OpenAI). By default
  search runs on your computer.
- **Hugging Face**, only to download a model the first time a feature needs one. It sends none of your data there.

What the tool downloads stays in its local store on your computer, until you delete it. Neither the plugin nor the tool
sends anything to WireCat. Only WireCat Desktop, a separate app, sends a bug report to WireCat, and only when you choose
"Report this".

## Where the skill comes from

The skill is a copy of `skills/github-cli/` from the latest npm release of `@wirecat/github-cli`
([source](https://github.com/WireCatLabs/github-cli)). The plugin's `version` is that release. Report problems with the
skill in [that repository's issues](https://github.com/WireCatLabs/github-cli/issues).

## License

Apache-2.0, the same as `@wirecat/github-cli`.
