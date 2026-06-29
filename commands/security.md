# Security Audit

Perform a security audit using the security-reviewer agent pattern.

## Steps

1. **Scope**: If files specified, audit those. Otherwise, find all entry points:
   - Python: `grep -r "@app\.\|@router\." --include="*.py"`
   - TypeScript: `grep -r "app\.\(get\|post\|put\|delete\)" --include="*.ts"`
2. **Trace data flow**: For each entry point, follow input → validation → processing → storage → output
3. **Run OWASP Top 10 checklist** (see `~/.claude/agents/security-reviewer.md`)
4. **Check dependencies**: Run `pip audit` or `npm audit` if available
5. **Generate report** with severity, file:line, impact, and fix (with code examples)

## Output Format

```
## CRITICAL (exploit risk — fix NOW)
- [file:line] [vulnerability] [impact]
  BAD:  [vulnerable code]
  GOOD: [fixed code]

## HIGH (data leak risk)
- [file:line] [vulnerability] [impact] [fix]

## MEDIUM (defense gap)
- [file:line] [issue] [fix]

## LOW (hardening)
- [file:line] [issue] [fix]

## PASSED
- [items checked and correctly implemented]
```

**Security Score: X/10**

**Top 3 Priorities:**
1. [most urgent]
2. [second]
3. [third]

## Emergency Protocol
If CRITICAL found:
1. STOP all other work
2. Fix immediately
3. If secrets exposed → tell user to rotate NOW
4. Search codebase for similar patterns
