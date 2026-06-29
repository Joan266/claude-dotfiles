# Budget & Token Optimization Rules (ALWAYS ACTIVE)

## Token-Conscious Usage
Be token-conscious at all times:
- Don't scan entire codebases when a targeted search suffices
- Don't read files you've already read in this session
- Don't repeat failed approaches — try a different strategy
- Keep responses concise. Lead with the answer, not the reasoning.

## Model Selection
- **Sonnet**: Default for 90% of tasks (coding, debugging, reviews, search)
- **Opus**: Only for complex architecture, multi-step reasoning, or security audits
- **Haiku**: For subagent tasks (exploration, file search, simple questions)

## Context Management
- Use `/clear` between unrelated tasks — stale context wastes tokens on every message
- Prefer targeted file reads over broad codebase scans
- Delegate verbose operations (test runs, log parsing) to subagents
- When context is large, suggest `/compact` at logical task boundaries

## Cost-Saving Patterns
- Specific prompts > vague requests ("add validation to login in auth.py" > "improve security")
- Read 1 file and act > read 10 files and plan
- Fix and test incrementally > big bang changes
- Use CLI tools directly (gh, git, npm) instead of MCP servers when possible
