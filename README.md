# Knowledge base skills

![License](https://img.shields.io/badge/License-MIT-green)

Agent skills for building your own knowledge base: a local folder of Markdown notes (an
[Obsidian](https://obsidian.md) vault, or any folder) that your AI agent searches before it
answers, and adds to as you work. Every article says whether it is verified, when, and against
what, so the agent knows how far to trust it. The scripts upload nothing; what your agent reads
from the notes is sent to the model you use.

Should work with Claude Code, Codex, Cursor, Gemini CLI, Antigravity, GitHub Copilot, OpenCode
and any other agent that reads [Agent Skills](https://agentskills.io). No test inside a
particular agent is recorded.

## Skills

| Skill | What it does |
|-------|--------------|
| `knowledgebase-setup` | Creates a new vault (or adopts an existing one): agent guidance, writing guide, templates, section Index pages, drafts and archive folders, optionally a git repository so every agent edit can be reviewed and undone. Registers it in `~/.config/knowledgebase/vaults.json`. |
| `knowledgebase-search` | Ranked search across your vaults with status and date, then bounded reads that always include prerequisites and pitfalls. Drafts and archive are excluded or flagged. `kb.py check` reports missing metadata, broken links, folders without `Index.md` and old drafts. |
| `knowledgebase-write` | Records reusable knowledge as it comes up: verified findings as full articles, unverified ones as searchable `status: draft` articles. Corrects wrong articles and archives stale ones, following the vault's own rules. Checks the vault afterwards and commits its own changes in a git vault. |

## Install

### Any agent: the `skills` CLI

```bash
npx skills add kastruppro/knowledgebase
```

Non-interactive examples:

```bash
npx skills add kastruppro/knowledgebase -a claude-code -a codex -y               # this project
npx skills add kastruppro/knowledgebase --skill knowledgebase-search -g          # one skill, globally
```

Install globally (`-g`) if you want your knowledge base available in every project.

### Claude Code: the plugin

```text
/plugin marketplace add kastruppro/knowledgebase
/plugin install knowledgebase@knowledgebase
```

Use either the plugin or the `skills` CLI for Claude Code, not both, or the skills appear twice.

### Codex

`.codex-plugin/plugin.json` lets Codex load this repo as a plugin.

### Manually

Copy the folders you want from `skills/` into your agent's skills directory, for example
`~/.claude/skills/` (Claude Code) or `~/.agents/skills/` (Codex, Cursor, Gemini CLI,
Antigravity, OpenCode, Copilot).

## Get started

Ask your agent: **"Set up a knowledge base for my notes"**. It asks where, what the vault
covers and which sections you want, then scaffolds and registers it. After that:

- "Check my knowledge base: why does X fail with error 0x8018..."
- "Write down what we figured out today in my KB."

Several vaults are fine (for example one for work, one for development); each gets a short
name and a one-line description the agent uses to pick the right one.

## Make it automatic

An agent decides for itself whether to load a skill, so it can answer from its own knowledge or
save a new finding somewhere else. For the agent to check the knowledge base and keep it up to
date every time, say **"Always use my knowledge base"**. The `knowledgebase-setup` skill then adds
[a short marked block](skills/knowledgebase-setup/assets/standing-instructions.md) to your agent's
global instructions (`~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md`, `~/.gemini/GEMINI.md`), with your
consent. To undo it, delete the block with both markers, and the vault path if you let setup add it
to the agent's settings file.

The `knowledgebase-write` skill can save new findings, and commit them in a git vault, without
asking, also without the block. The block makes it happen more reliably. The agent tells you what it
wrote. Keep the vault in git if you want to review those edits, and leave that skill out if you
don't want this.

**Vaults made with 0.1.0:** their `_templates/Writing Guide.md` puts unverified notes in `_drafts/`,
where search does not look. To make them searchable, replace the points under "What goes in" with
those in the [new guide](skills/knowledgebase-setup/assets/vault/_templates/Writing%20Guide.md), and
keep your own line about what stays out.

## Config

`~/.config/knowledgebase/vaults.json` (or the path in `KB_CONFIG`):

```json
{
  "vaults": {
    "it": {"path": "~/Documents/Obsidian/IT", "about": "Endpoint management, identity, PowerShell"},
    "dev": {"path": "~/Documents/Obsidian/Dev", "about": "Web and app development"}
  },
  "aliases": [["k8s", "kubernetes"], ["aad", "entra"]]
}
```

## Requirements

- Python 3.9+ (`python3`), nothing else. The `knowledgebase-setup` skill checks for it.
- Optional: git, to version the vault.
- Obsidian is optional.

## Privacy

The skills work on the folders you register and keep the list in
`~/.config/knowledgebase/vaults.json`. If you ask for it, `knowledgebase-setup` also adds a marked
block to your agent's global instructions (`~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md`,
`~/.gemini/GEMINI.md`) and, if you agree, adds the vault path to `~/.claude/settings.json` or
`~/.codex/config.toml`. The scripts upload nothing, but what your agent reads from the notes is sent
to the model you use, and a vault in a synced folder such as iCloud is stored by that service. Keep
vaults with private content out of public repositories.

## Repository layout

```
skills/<name>/SKILL.md (+ scripts/, assets/)   the skills
.claude-plugin/plugin.json, marketplace.json   Claude Code plugin "knowledgebase" + marketplace
.codex-plugin/plugin.json                      Codex plugin manifest
AGENTS.md                                      contributor and agent instructions
```

## License

MIT - see [LICENSE](LICENSE).
