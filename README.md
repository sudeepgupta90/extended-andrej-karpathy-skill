# Karpathy Extended Guidelines

An agent skill with five behavioral principles for coding agents. Everything it does lives in one file: [skills/karpathy-extended/SKILL.md](skills/karpathy-extended/SKILL.md).

This merges two projects:

- [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) (Forrest Chang) — four principles distilled from Andrej Karpathy's observations on LLM coding pitfalls: Think Before Coding, Simplicity First, Surgical Changes, Goal-Driven Execution.
- [30Cool/signal-uncertainty](https://github.com/30Cool/signal-uncertainty) — a proposed fifth principle, Signal Uncertainty, addressing the gap where an agent follows the first four correctly but still states unverified claims with false confidence.

## Install

Claude Code, as a plugin:

```
/plugin marketplace add sudeepgupta90/extended-andrej-karpathy-skill
/plugin install karpathy-extended@karpathy-extended-skills
```

Codex and Antigravity CLI have no marketplace install, so copy the folder in:

```sh
# from the root of your project
git clone --depth 1 https://github.com/sudeepgupta90/extended-andrej-karpathy-skill /tmp/kx
mkdir -p .agents/skills && cp -r /tmp/kx/skills/karpathy-extended .agents/skills/
rm -rf /tmp/kx
```

Swap the destination for a different tool or to install it everywhere:

| tool | this project | everywhere |
|---|---|---|
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |
| Codex | `.agents/skills/` | `~/.agents/skills/` |
| Antigravity CLI | `.agents/skills/` | `~/.gemini/config/skills/` |

All three load the skill on demand, matching against the `description` in its frontmatter. To invoke it explicitly: `$karpathy-extended` in Codex, `/karpathy-extended` in Antigravity.

## Repo layout

```
.
├── skills/
│   └── karpathy-extended/
│       └── SKILL.md          the skill — the only file that matters
├── .agents/
│   └── skills/
│       └── karpathy-extended → ../../skills/karpathy-extended
├── .claude-plugin/           plugin.json + marketplace.json
└── .githooks/                pre-commit: manifests valid, symlink resolves
```

## Contributing

Git can't enable hooks on clone, so run this once:

```sh
git config core.hooksPath .githooks
```

## License

MIT. See [LICENSE](LICENSE) for attribution to the two upstream projects this merges.
