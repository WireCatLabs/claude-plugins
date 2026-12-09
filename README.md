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
| `wirecat-mail` | [Mail](https://wirecat.dev/en/docs/mail) | `mail` |
| `wirecat-slack` | [Slack](https://wirecat.dev/en/docs/slk) | `slk` |
| `wirecat-lnkd` | [LinkedIn](https://wirecat.dev/en/docs/lnkd) | `lnkd` |
| `wirecat-ydisk` | [Yandex Disk](https://wirecat.dev/en/docs/ydisk) | `ydisk` |
| `wirecat-notion` | [Notion](https://wirecat.dev/en/docs/notion) | `notion` |
| `wirecat-linear` | [Linear](https://wirecat.dev/en/docs/linear) | `linear` |
| `wirecat-gthb` | [GitHub](https://wirecat.dev/en/docs/gthb) | `gthb` |
| `wirecat-wordpress` | [WordPress](https://wirecat.dev/en/docs/wordpress) | `wordpress` |
| `wirecat-b24` | [Bitrix24](https://wirecat.dev/en/docs/b24) | `b24` |
| `wirecat-amo` | [amoCRM and Kommo](https://wirecat.dev/en/docs/amo) | `amo` |
| `wirecat-attio` | [Attio](https://wirecat.dev/en/docs/attio) | `attio` |
| `wirecat-hubspot` | [HubSpot](https://wirecat.dev/en/docs/hubspot) | `hubspot` |
| `wirecat-asterisk` | [Asterisk PBX](https://wirecat.dev/en/docs/pbx) | `pbx` |
| `wirecat-beeline` | [Beeline Cloud PBX](https://wirecat.dev/en/docs/beeline) | `beeline` |

## Other agents

The same skills reach other agents without this marketplace:

- **From the tool itself**, matching the installed version: `tg skill install` writes the skill for Claude Code
  (`~/.claude/skills`) and for Codex, Gemini CLI and OpenClaw (`~/.agents/skills`). `tg skill install --for hermes`
  adds it to [Hermes Agent](https://hermesagent.com/docs/user-guide/features/skills). Every tool above has the same
  `skill install` command.
- **From [ClawHub](https://clawhub.ai/wirecat)**, where each skill has the plugin's name (`wirecat` is `wirecat-memo`
  there): `openclaw skills install @wirecat/wirecat-tg`, or in Hermes
  `hermes skills install clawhub/@wirecat/wirecat-tg`.

## Where the skills come from

Each tool's repository owns its skills. `bin/sync-skills` copies the whole `skills/` folder from the latest npm
release of the package named in the plugin's `plugin.json` (`metadata.source.npm`; `metadata.source.skill` names the
skill the release must contain), and sets the plugin's `version` to that release when a skill changed. It leaves
out a skill whose frontmatter sets `metadata.internal: true`, the field [skills.sh](https://github.com/vercel-labs/skills/blob/main/docs/creating-skills.md)
reads too. Such a skill is meant for the tool's own runs, not for a chat: wcat's `mail-triage`, `morning-digest` and
`task-triage` are written for the runs that `wcat schedule agent` starts, and `wcat skill show` prints them there. The
[Sync skills](.github/workflows/sync.yml) workflow runs it daily, opens a pull request and merges it when `bin/validate` passes. Don't edit a `SKILL.md`
here; change it in the tool's repository and release.

`bin/validate` runs `claude plugin validate --strict` on the marketplace and, with `--profile directory`, on each
plugin. CI runs it on every push and pull request. On the sync pull request, which GitHub Actions opens, the Validate
workflow waits for a manual approval; the sync job runs `bin/validate` itself and posts the result as the
`validate (sync run)` status.

## License

Apache-2.0, the same as the tools.
