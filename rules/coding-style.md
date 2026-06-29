# Coding Style Rules (ALWAYS ACTIVE)

## Language
- Code: English (variables, functions, comments)
- User-facing strings: Spanish where needed

## File Organization
- Small files: 200-400 lines target, 800 max
- Functions under 50 lines
- Nesting max 4 levels deep
- One module = one responsibility

## Python
- Type hints on ALL function signatures
- async/await everywhere (no sync DB calls)
- Pydantic models for all API inputs/outputs
- Layered architecture: routes → services → repositories
- Routes NEVER access DB directly. Services NEVER import FastAPI types.

## TypeScript / React
- Functional components only
- Props typed with interfaces, not `any`
- No `as any` type assertions unless unavoidable (add comment explaining why)
- Prefer named exports

## General
- No dead code. Delete it, don't comment it out.
- No TODO comments without a linked issue or clear owner
- Prefer explicit over clever. Three clear lines > one cryptic one-liner.
