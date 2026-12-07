# WireCat for HubSpot

Read and change deals, contacts and companies in your HubSpot CRM through the hubspot command line tool.

This plugin holds one skill, `hubspot-cli`: instructions that teach Claude how to use the `hubspot` command. It holds no
code, no MCP server and no hooks. It sends nothing anywhere by itself.

## What you need

- [Claude Code](https://code.claude.com/docs), or another Claude app that can run commands on your own computer.
  In claude.ai chat the skill loads, but `hubspot` is not there to run.
- The `hubspot` command, installed with `npm install -g @wirecat/hubspot-cli`. The [installation
  guide](https://wirecat.dev/en/docs/hubspot/installation) covers the other ways to install it.

## Install

In your shell:

```sh
claude plugin marketplace add WireCatLabs/claude-plugins
claude plugin install wirecat-hubspot@wirecat
```

Or in a Claude Code session: `/plugin install wirecat-hubspot --marketplace WireCatLabs/claude-plugins`.

## What the skill makes Claude do

When you ask about HubSpot, Claude runs `hubspot` commands on your computer, as you. `hubspot` keeps its data in a local
store on your computer and talks only to the services you connect it to, with the accounts you sign in with. See [the
hubspot documentation](https://wirecat.dev/en/docs/hubspot) and the [privacy policy](https://wirecat.dev/en/privacy).

## Where your data goes

The plugin itself sends nothing. When Claude runs the tool, the tool talks only to:

- **HubSpot's API**, with the private app key you give it: to copy deals, contacts and companies, and to change them
  when you ask.
- **An embedding service you choose**, only if you set one up for search by meaning (for example OpenAI). By default
  search runs on your computer.
- **Hugging Face**, only to download a model the first time a feature needs one. It sends none of your data there.

What the tool downloads stays in its local store on your computer, until you delete it. Neither the plugin nor the tool
sends anything to WireCat. Only WireCat Desktop, a separate app, sends a bug report to WireCat, and only when you choose
"Report this".

## Where the skill comes from

The skill is a copy of `skills/hubspot-cli/` from the latest npm release of `@wirecat/hubspot-cli`
([source](https://github.com/WireCatLabs/hubspot-cli)). The plugin's `version` is that release. Report problems with the
skill in [that repository's issues](https://github.com/WireCatLabs/hubspot-cli/issues).

## License

Apache-2.0, the same as `@wirecat/hubspot-cli`.
