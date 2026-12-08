# Submission steps for the owner

Status 2026-12-08: all steps done. Connector AANCER Builder approved as a community connector and published (https://claude.ai/directory/connectors/aancer-builder). Repository https://github.com/Aancerai/claude-plugin is public. Plugin bundle submitted on 2026-12-08, waiting for review; pair it with the connector after approval.

## Before you start

- Plan: Pro, Max, Ultra, Team or Enterprise (free accounts cannot submit). On Team or Enterprise an Owner submits, or grants the Directory permission through a custom role. Submit from the organisation that should own the listing long term: the first organisation to submit a repository folder holds it.
- Portal: https://claude.ai/directory/manage

## Steps

1. Submit the MCP server as a connector. Portal > Submit new > MCP connector > URL https://aancer.ai/mcp. Anthropic scans it and lists it as a Community connector by default. Do this first, so it can be paired with the plugin.
2. Create a public GitHub repository (suggestion: Aancerai/claude-plugin; owner decides org and name) and push this folder. It must be public before the listing goes live. Add a git tag or use the default branch; the directory follows the branch or tag you choose and scans each new commit.
3. Submit the plugin. Portal > Submit new > Plugin bundle > enter the repository (plugin folder is the repository root). Select Validate, fix every Blocks finding, push, Re-validate, then Submit for review. After review, pair the plugin with the connector from step 1 (same organisation).
4. For each new version raise `version` in `.claude-plugin/plugin.json` and merge to the tracked branch.

## Pre-submission checklist: our status

| Item | Status |
|---|---|
| plugin.json at .claude-plugin/, plugin at repo root | done |
| name kebab-case, not reserved, own product name ("aancer") | done; uniqueness only checked by the portal |
| displayName, author.name in one writing system | done |
| description, author, version set | done |
| README of at least 40 words | done |
| LICENSE file or license field | done: LICENSE, license "MIT" |
| .mcp.json valid, remote server type http, https URL | done |
| No credentials, no scripts, no launchers, no hooks | done |
| Only text files and SVG, each under 256 KiB, under 512 files | done |
| No .DS_Store or system files, valid file names | done |
| Skill and command front matter valid YAML with description | done |
| Repository public, under 50 MiB | open: needs your repository |
| Directory listing URLs (docs, support, privacy, terms) return 200 | checked 7 Dec 2026 |
| `claude plugin validate --strict` | NOT run: the claude CLI is not installed on aancer-lab; run it once on any machine with Claude Code, or rely on the portal Validate |
| Security scan: behaviour disclosed in README | done (privacy section) |
| Anthropic Software Directory Policy | review it once: https://support.claude.com/en/articles/13145358-anthropic-software-directory-policy |

## Open decisions

- GitHub repository: decided, Aancerai/claude-plugin; `repository` is set in plugin.json.
- Licence: decided by the owner on 2026-12-07, MIT (LICENSE, license "MIT" in plugin.json). It covers only the plugin files, not AANCER itself.
- Support contact: plugin.json uses https://aancer.ai/contact (no developers@ address exists on the site).
- Whether the MCP server should get an owner-visible usage review: the connector dashboard will show tool usage and server health.
