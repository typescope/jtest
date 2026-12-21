# jtest contributor instructions

- `src/core/` is pure Jo. Keep host FFI out of it.
- `src/runner/` is compiled into the runner package. Keep it free of host FFI.
- `src/python/` implements the host operations.
- Run `jo run test-python` and `python3 scripts/check-output.py`.
- Run `jo package core` and `jo package python` for package changes.
- Use `rg` for searches and preserve unrelated changes.
- Do not edit generated `.build/` output.
- Review the diff and report validation before handing off a change.
