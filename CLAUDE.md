# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

All commands should be run from the project root using the virtual environment:

```bash
# Install dependencies
.venv/Scripts/pip install -e ".[dev]"

# Run tests
.venv/Scripts/pytest

# Run a single test
.venv/Scripts/pytest tests/test_example.py::test_example

# Lint
.venv/Scripts/ruff check src/

# Auto-fix lint issues
.venv/Scripts/ruff check src/ --fix
```

## Project Structure

- `src/py_test_project/` — main package source code
- `tests/` — pytest test files
- `pyproject.toml` — project metadata, dependencies, and tool config
- `.venv/` — virtual environment (not committed)

## Notes

- Python 3.12+
- The package is named `py-test-project` (not `pytest`) to avoid conflict with the pytest testing framework.
- Line length is 88 characters (ruff).
