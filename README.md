# Claude Code Skills

Custom [Claude Code](https://claude.com/claude-code) skills I use personally, shared publicly so others can install them.

Each skill is a directory containing a `SKILL.md` (a slash command with YAML frontmatter). Claude Code loads these from `~/.claude/commands/` (per-user) or a project's `.claude/commands/`.

## Skills

| Skill | Command | What it does |
|-------|---------|--------------|
| [dualreview](dualreview/) | `/dualreview` | Two independent review passes — Claude's own pass plus an adversarial Codex pass — merged into one pre-merge verdict bucketed **Blocker / Should-fix / Nice-to-have**, each with a plain-English impact line. Accepts one or many PRs, a branch, or the working tree. |

## Install

Pick a skill and copy (or symlink) its directory into your Claude Code commands folder.

**One skill, user-wide:**

```bash
git clone https://github.com/willburnstech/claude-skills.git
cp -R claude-skills/dualreview ~/.claude/commands/dualreview
```

**Symlink instead** (so `git pull` keeps it updated):

```bash
ln -s "$(pwd)/claude-skills/dualreview" ~/.claude/commands/dualreview
```

**Project-scoped** (only inside one repo): copy into that repo's `.claude/commands/` instead of `~/.claude/commands/`.

Restart Claude Code (or start a new session) and the command appears — e.g. type `/dualreview`.

## Requirements

Some skills shell out to external tools. `dualreview` uses:

- [`gh`](https://cli.github.com/) — GitHub CLI, authenticated (`gh auth login`), for PR mode and `--comment`.
- [`codex`](https://github.com/openai/codex) — OpenAI Codex CLI, for the adversarial second-model pass. Optional: if absent, dualreview runs the Claude pass only and says so.

## License

[MIT](LICENSE)
