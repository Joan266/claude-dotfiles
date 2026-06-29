# Claude Code Dotfiles

My global configuration for [Claude Code](https://docs.anthropic.com/en/docs/claude-code).

## What's included

| Directory | Purpose |
|---|---|
| `CLAUDE.md` | Global instructions loaded in every session |
| `commands/` | Custom slash commands (`/review`, `/plan`, `/security`, etc.) |
| `agents/` | Specialized agents (code reviewer, security reviewer, planner, architect) |
| `rules/` | Always-active rules (security, coding style, testing, budget) |
| `contexts/` | Context modes for different workflows (dev, review) |

## Setup

```bash
# Clone into ~/.claude
git clone https://github.com/YOUR_USER/claude-dotfiles.git ~/.claude

# Or if ~/.claude already exists, clone elsewhere and copy
git clone https://github.com/YOUR_USER/claude-dotfiles.git ~/claude-dotfiles
cp -r ~/claude-dotfiles/* ~/.claude/
```

## Available Commands

- `/review` - Code review with severity-tagged findings
- `/security` - OWASP-based security audit
- `/plan` - Implementation planning before coding
- `/budget` - Weekly token usage report
- `/architect` - Architecture review across all layers
- `/feature-eval` - Evaluate existing features: score value, find opportunities, flag deprecation
- `/visual-review` - Automated frontend visual review via Playwright

## Available Agents

- **code-reviewer** - Senior code reviewer (auto-invoked after code changes)
- **security-reviewer** - Security specialist (auto-invoked on auth/DB/API code)
- **planner** - Software architect (auto-invoked for complex features)
- **architect-reviewer** - Infrastructure reviewer (invoked via `/architect`)

## License

MIT
