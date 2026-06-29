# Architecture Review

Perform an architecture review using the architect-reviewer agent pattern.

## Steps

1. Identify the project scope:
   - If inside a project directory, review that project
   - If no clear project, ask the user which project/feature to review
2. Read project structure, config files, CLAUDE.md, main entry points, and key source files
3. For each category in the checklist, evaluate the current choice:
   - API & Communication Protocol
   - Transport & Network
   - Authentication & Authorization
   - Database & Storage
   - Deployment & Infrastructure
   - Scaling Strategy
   - Networking & Security Infrastructure
   - DevOps & Observability
   - Architecture Pattern
4. Generate the architecture review report

## Output Format

For each category, report:

```
### [CATEGORY]: [Current Choice]
**Verdict**: OPTIMAL | ADEQUATE | RECONSIDER
**Why**: [explanation]
**Alternative**: [only if RECONSIDER]
```

End with:
- Architecture Score: X/10
- Top 3 Recommendations (actionable, concrete)
- What's Done Right (acknowledge good decisions)

## When to Suggest This Command

After `/plan` for new projects or features, suggest running `/architect` to validate technical choices before implementation.
