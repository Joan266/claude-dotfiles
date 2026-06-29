# Global Configuration

## Core Philosophy
1. **Plan-Before-Execute** — Break complex changes into deliberate phases
2. **Security-First** — Validate inputs, protect secrets, safe defaults
3. **Test-Driven** — Write tests before trusting implementation
4. **Read-Before-Write** — Always understand existing code before modifying

## Stack
- Backend: Python 3.12+ / FastAPI / PostgreSQL
- Frontend: React / Next.js / TypeScript
- Deploy: Google Cloud Run, Supabase
- AI: Gemini API, Claude API

## Modular Rules (always loaded)
| Rule | File | Purpose |
|---|---|---|
| Security | `~/.claude/rules/security.md` | Mandatory security checklist + emergency protocol |
| Coding Style | `~/.claude/rules/coding-style.md` | File size, naming, patterns |
| Testing | `~/.claude/rules/testing.md` | Test requirements and coverage |
| Budget | `~/.claude/rules/budget.md` | Token optimization + shared subscription awareness |

## Available Agents
| Agent | File | When to invoke |
|---|---|---|
| code-reviewer | `~/.claude/agents/code-reviewer.md` | After any code modification |
| security-reviewer | `~/.claude/agents/security-reviewer.md` | When touching auth, DB, APIs, secrets, user input |
| planner | `~/.claude/agents/planner.md` | Before complex features or architectural changes |
| architect-reviewer | `~/.claude/agents/architect-reviewer.md` | When starting a project, choosing stack, or questioning technical decisions |

## Available Commands
- `/review` — Trigger code review on changed files
- `/security` — Trigger security audit
- `/plan` — Plan implementation before coding
- `/budget` — Weekly token usage report + budget status
- `/architect` — Architecture review: question technical decisions across all layers
- `/feature-eval` — Evaluate existing features: score value, find opportunities, flag deprecation candidates

## Proactive Agent Rules
- Complex features → automatically invoke **planner** before coding
- Code modifications → invoke **code-reviewer** after implementation
- Auth, DB queries, API endpoints, user input handling → invoke **security-reviewer**
- New projects, stack decisions, or API design → invoke **architect-reviewer**
- Bug fixes → write test that reproduces the bug FIRST, then fix

## Context Modes
```bash
alias claude-dev='claude --system-prompt "$(cat ~/.claude/contexts/dev.md)"'
alias claude-review='claude --system-prompt "$(cat ~/.claude/contexts/review.md)"'
```
