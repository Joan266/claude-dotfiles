# Testing Rules (ALWAYS ACTIVE)

## Requirements
- Every service method has tests covering happy path + key edge cases
- Bug fixes: write a failing test FIRST that reproduces the bug, then fix
- Tests run without external dependencies (mock DB, APIs, file system)

## Test Structure
```
tests/
  test_<module>.py          # Unit tests per module
  test_<module>_integration.py  # Integration tests (if needed)
```

## What to Test
- Happy path (expected input → expected output)
- Edge cases (empty input, boundary values, None/null)
- Error paths (invalid input → correct error raised)
- Authorization (user A can't access user B's data)

## What NOT to Test
- Framework internals (FastAPI routing, React rendering)
- Third-party library behavior
- Simple getters/setters with no logic

## Coverage
- Target: 80%+ on service layer
- 100% on critical paths (auth, payments, data mutations)

## Running Tests
- Python: `pytest -v`
- TypeScript: `npm test` or `npx vitest`
- Always run tests after changes before considering work complete
