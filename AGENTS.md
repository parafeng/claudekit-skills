## Cursor Cloud specific instructions

This repository is a **skill/plugin library** for Claude Code — it is not a runnable application. There are no servers, databases, or services to start.

### Development overview

- **Python 3.10+** and **Node.js 18+** are required.
- A Python virtualenv at `.venv/` holds all Python dependencies.
- Three Node.js projects under `.claude/skills/` have their own `node_modules/` (chrome-devtools, mcp-management, payment-integration).

### Running tests

Activate the virtualenv and run pytest from the repo root:

```bash
source .venv/bin/activate
python -m pytest .claude/skills/*/scripts/tests/ -v
```

Per-skill tests:

```bash
python -m pytest .claude/skills/<skill-name>/scripts/tests/ -v --cov=.claude/skills/<skill-name>/scripts
```

### TypeScript

Only `mcp-management` has TypeScript. Type-check with:

```bash
cd .claude/skills/mcp-management/scripts && npx tsc --noEmit
```

### Linting

No project-wide linter is configured. Python scripts compile-check with `python -m py_compile`.

### Known test failures

31 tests in the repo have pre-existing failures (mock patching mismatches in `ai-multimodal/test_document_converter`, `databases/test_db_*`, and `devops/test_docker_optimize`). These are not caused by environment setup.

### Gotchas

- `python3.12-venv` system package must be installed before creating the virtualenv (Ubuntu/Debian).
- The `payment-integration` package.json has no external deps (all devDependencies are zero); `npm install` is still needed for the project structure.
- External API keys (e.g. `GEMINI_API_KEY`) are not needed for tests; they use mocking.
