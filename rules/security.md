# Security Rules (ALWAYS ACTIVE)

## Mandatory Pre-Commit Checklist
1. No hardcoded secrets, API keys, passwords, or connection strings in source code
2. All user input validated via Pydantic models before reaching services or DB
3. SQL: Always parameterized queries (`$1`, `%s`, `:param`). NEVER f-strings, `.format()`, or `+` concatenation
4. No `os.system()` or `subprocess` with `shell=True` and unsanitized input
5. XSS: Never use `dangerouslySetInnerHTML` with user content. Escape all rendered input
6. CORS: Never `allow_origins=["*"]` in production
7. Auth: Validate on every protected endpoint. Check authorization (user A can't access user B's data)
8. Error messages: Never expose stack traces, DB schema, or internal paths to clients

## Secret Management
```python
# NEVER this
API_KEY = "sk-1234567890"

# ALWAYS this
import os
API_KEY = os.environ["API_KEY"]
```

## Security Response Protocol
When a security issue is found:
1. **STOP** — Do not continue with other tasks
2. **Assess severity** — CRITICAL (exploit risk), HIGH (data leak), MEDIUM (defense gap), LOW (hardening)
3. **Fix CRITICAL immediately** — No exceptions, no "we'll fix it later"
4. **Rotate compromised secrets** — If any secret was exposed in code/logs, rotate it NOW
5. **Review surrounding code** — Security issues cluster. Check nearby code for similar patterns
