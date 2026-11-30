# Contributing to riffy

Thanks for your interest in contributing! This guide explains how to set up your
environment, make changes, and submit a pull request. Please be respectful and
constructive in all project interactions.

## Getting Started

1. Fork the repository and clone your fork:

   ```bash
   git clone https://github.com/<your-username>/riffy.git
   cd riffy
   git remote add upstream https://github.com/jmcmeen/riffy.git
   ```

2. Install [uv](https://docs.astral.sh/uv/getting-started/installation/), then
   create the environment. This makes `.venv` (fetching a suitable Python if
   needed) and installs riffy in editable mode with its development tools:

   ```bash
   make install   # uv sync --extra dev
   ```

3. (Optional but recommended) install the pre-commit hooks:

   ```bash
   uv tool install pre-commit
   pre-commit install
   ```

## Development Workflow

Create a branch from an up-to-date `upstream/main`, named after the kind of change
(`feat/`, `fix/`, `docs/`, `refactor/`, `test/`, ...):

```bash
git fetch upstream
git switch -c feat/short-description --no-track upstream/main
```

Make your change, then run the full local check suite before opening a PR:

```bash
make check     # lint + format check + type-check + tests (the CI gate)
```

All of these run automatically in CI on every pull request, so running them
locally first keeps the feedback loop fast.

### Makefile shortcuts

A `Makefile` wraps the common tasks. Run `make help` to list every target:

```bash
make install    # uv sync --extra dev
make check      # lint + format-check + typecheck + test (the CI gate)
make test       # run the test suite
make coverage   # tests with a coverage report
make lint       # ruff check
make format     # auto-format with Ruff
make typecheck  # mypy
make docs       # build the docs strictly (make docs-serve to preview)
make precommit  # run the pre-commit hooks on every file
```

The targets run each tool through `uv run`, so there is no virtualenv to
activate. To run a tool directly, prefix it with `uv run`, e.g.
`uv run pytest -k guano`.

## Guidelines

- **Tests:** Add or update tests for any behavior change. The suite aims to stay
  at/near 100% coverage. Tests live in `tests/` and generate their own WAV files
  via fixtures in `tests/conftest.py` (no binary fixtures are committed).
- **Types:** The library is fully typed and ships a `py.typed` marker. Keep new
  code typed and `mypy`-clean.
- **Style:** Code is formatted and linted with Ruff (line length 100). Run
  `make format` and `uv run ruff check --fix .` before committing.
- **Docs:** Update `README.md`, docstrings, and the docs in `docs/` when you
  change the public API. Docstrings drive the generated API reference.
- **Changelog:** Add a note under an "Unreleased"/next-version heading in
  [CHANGELOG.md](CHANGELOG.md) describing your change.
- **Commits:** Write clear, descriptive commit messages.

## Building the Documentation

```bash
make docs-serve   # preview at http://127.0.0.1:8000
make docs         # mkdocs build --strict
```

## Submitting a Pull Request

1. Push your branch to your fork.
2. Open a pull request against `main` and fill out the PR template.
3. Ensure CI is green and address any review feedback.

## Reporting Bugs and Requesting Features

Please use the [issue templates](https://github.com/jmcmeen/riffy/issues/new/choose).
For security issues, see [SECURITY.md](SECURITY.md) instead of opening a public issue.

## License

By contributing, you agree that your contributions will be licensed under the
project's [MIT License](LICENSE).
