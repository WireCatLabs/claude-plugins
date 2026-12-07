# WireCat for WordPress

Search your WordPress posts and pages and write drafts through the wordpress command line tool.

This plugin holds one skill, `wordpress-cli`: instructions that teach Claude how to use the `wordpress` command. It
holds no code, no MCP server and no hooks. It sends nothing anywhere by itself.

## What you need

- [Claude Code](https://code.claude.com/docs), or another Claude app that can run commands on your own computer.
  In claude.ai chat the skill loads, but `wordpress` is not there to run.
- The `wordpress` command, installed with `npm install -g @wirecat/wordpress-cli`. The [installation
  guide](https://wirecat.dev/en/docs/wordpress/installation) covers the other ways to install it.

## Install

In your shell:

```sh
claude plugin marketplace add WireCatLabs/claude-plugins
claude plugin install wirecat-wordpress@wirecat
```

Or in a Claude Code session: `/plugin install wirecat-wordpress --marketplace WireCatLabs/claude-plugins`.

## What the skill makes Claude do

When you ask about WordPress, Claude runs `wordpress` commands on your computer, as you. `wordpress` keeps its data in a
local store on your computer and talks only to the services you connect it to, with the accounts you sign in with. See
[the wordpress documentation](https://wirecat.dev/en/docs/wordpress) and the [privacy
policy](https://wirecat.dev/en/privacy).

## Where your data goes

The plugin itself sends nothing. When Claude runs the tool, the tool talks only to:

- **Your WordPress site**, with the application password you give it: to copy posts and pages, and to write a draft or
  change a post when you ask.

What the tool downloads stays in its local store on your computer, until you delete it. Neither the plugin nor the tool
sends anything to WireCat. Only WireCat Desktop, a separate app, sends a bug report to WireCat, and only when you choose
"Report this".

## Where the skill comes from

The skill is a copy of `skills/wordpress-cli/` from the latest npm release of `@wirecat/wordpress-cli`
([source](https://github.com/WireCatLabs/wordpress-cli)). The plugin's `version` is that release. Report problems with
the skill in [that repository's issues](https://github.com/WireCatLabs/wordpress-cli/issues).

## License

Apache-2.0, the same as `@wirecat/wordpress-cli`.
