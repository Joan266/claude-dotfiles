# Code Review

Perform a thorough code review using the code-reviewer agent pattern.

## Steps

1. Get changed files: run `git diff --name-only HEAD`
2. If no git changes, ask the user which files to review
3. Read EACH changed file completely before commenting
4. Check each file for:
   - **CRITICAL**: Security vulnerabilities, data loss risks, crashes → blocks commit
   - **HIGH**: Logic errors, missing validation, broken error handling → fix before merge
   - **MEDIUM**: Design issues, missing types, duplication → improve
5. Generate a severity-tagged report with file:line locations and suggested fixes

## Output Format

Organize findings by file, then severity:

```
## file_path:line_number

**CRITICAL**: [description]
→ Fix: [suggestion]

**HIGH**: [description]
→ Fix: [suggestion]

**MEDIUM**: [description]
→ Fix: [suggestion]
```

## Verdict

- **SHIP** — No CRITICAL or HIGH issues
- **NEEDS WORK** — HIGH issues found, list as checklist
- **BLOCKED** — CRITICAL issues found, do NOT merge

If BLOCKED or NEEDS WORK, list all issues as a numbered action checklist.

After review, if security-sensitive code was touched (auth, DB, APIs, user input), suggest running `/security`.
