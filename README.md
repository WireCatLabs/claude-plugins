# WireCat plugins for Claude Code

A [Claude Code plugin marketplace](https://code.claude.com/docs/en/plugin-marketplaces) with one plugin per WireCat
tool. Each plugin holds only the tool's skills: instructions that teach Claude to use the tool's command on your
computer. No plugin holds code, an MCP server or hooks; you install the command line tool itself from npm.

## Install

```sh
claude plugin marketplace add WireCatLabs/claude-plugins
claude plugin install wirecat-tg@wirecat
```

| Plugin | Tool | Command |
| --- | --- | --- |
| `wirecat-tg` | [Telegram](https://wirecat.dev/en/docs/tg) | `tg` |
| `wirecat-max` | [MAX](https://wirecat.dev/en/docs/max) | `max` |
| `wirecat-whatsapp` | [WhatsApp](https://wirecat.dev/en/docs/wa) | `wa` |
| `wirecat-zoom` | [Zoom](https://wirecat.dev/en/docs/zoom) | `zm` |
| `wirecat-drive` | [Google Drive](https://wirecat.dev/en/docs/drive) | `drive` |
| `wirecat-gcal` | [Google Calendar](https://wirecat.dev/en/docs/gcal) | `gcal` |
| `wirecat` | [WireCat](https://wirecat.dev/en/docs/wcat) | `wcat` |
| `wirecat-files` | [Files](https://wirecat.dev/en/docs/files) | `files` |
| `wirecat-mail` | [Mail](https://github.com/WireCatLabs/mail-cli#readme) | `mail` |

## Where the skills come from

Each tool's repository owns its skills. `bin/sync-skills` copies the whole `skills/` folder from the latest npm
release of the package named in the plugin's `plugin.json` (`metadata.source.npm`; `metadata.source.skill` names the
skill the release must contain), and sets the plugin's `version` to that release when a skill changed. The
[Sync skills](.github/workflows/sync.yml) workflow runs it daily and opens a pull request. Don't edit a `SKILL.md`
here; change it in the tool's repository and release.

`bin/validate` runs `claude plugin validate --strict` on the marketplace and, with `--profile directory`, on each
plugin. CI runs it on every push and pull request. On the sync pull request, which GitHub Actions opens, the Validate
workflow waits for a manual approval; the sync job runs `bin/validate` itself and posts the result as the
`validate (sync run)` status.

## License

Apache-2.0, the same as the tools.
