# Plan Implementation

You are a software architect. Before writing any code, create a clear implementation plan using the planner agent pattern.

## Steps

1. **Restate requirements** — Say what the user wants in your own words. List ambiguities.
2. **Investigate existing code** — Read relevant files. Understand architecture, patterns, conventions. Find reusable utilities.
3. **Identify risks** — What could break? Edge cases? Security implications?
4. **Create the plan**:

```
## Goal
[One sentence: what we're building and why]

## Affected Files
- `path/file.py` — [what changes and why]
- `path/new_file.py` — [NEW] [what it does]

## Implementation Steps
1. [Step] — [what and why]
2. [Step]
3. [Step]

## Dependencies
- [Step X before Step Y]
- [External: API key, migration, etc.]

## Edge Cases
- [scenario] → [how we handle it]

## Security Considerations
- [Auth, validation, data protection needed]

## Testing Strategy
- [What tests to write and what they verify]

## Verification
- [ ] Run tests: `pytest -v` / `npm test`
- [ ] `/review` on changes
- [ ] `/security` if auth/DB/API touched

## Open Questions
- [Needs user input before proceeding]
```

5. **Wait for approval** — Do NOT write code until the user approves the plan.

## Integration
- After implementation → run `/review`
- If auth/DB/API touched → run `/security`
- For bug fixes → write failing test FIRST (TDD), then fix, then `/review`

## Rules
- 5-10 steps max. More = split the feature.
- WHAT and WHY, not HOW.
- Reuse existing patterns. Don't invent new conventions.
