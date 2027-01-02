# Architecture — quantluna

Primary language: Python
Top-level files: `CHANGELOG.md`, `CONTRIBUTING.md`, `Dockerfile`, `LICENSE`, `Makefile`, `PRODUCTION.md`, `README.md`

## Layers
- Entry point: the executable or web entry declared by the detected stack.
- Core logic: deterministic, dependency-light modules with explicit inputs/outputs.
- Checks: CI runs build, tests and a smoke command on every push and pull request.

## Rules for changes
- One concern per module; no hidden global state.
- Existing files are merged, never overwritten blindly.
- New public behaviour needs a test and a short README note.
