# Development

Notes specific to **cfxdb**: development setup, running the tests, and supported runtimes. The
contribution workflow shared by all WAMP projects — GitHub issue first, red → green tests, and the
AI-assistance disclosure — is in [CONTRIBUTING.md](CONTRIBUTING.md).

## Reporting bugs

In addition to what CONTRIBUTING.md asks for, please include:

- the cfxdb version: `python -c "import cfxdb; print(cfxdb.__version__)"`
- the zLMDB / LMDB version, if relevant

## Development setup

Development is driven by [`just`](https://github.com/casey/just) and [`uv`](https://github.com/astral-sh/uv);
run `just` to list all recipes. Every recipe takes the name of a managed virtual environment:
`cpy315`, `cpy314`, `cpy313`, `cpy312` (CPython). PyPy (`pypy312`) is mapped but
not in the default matrix — see the note under "Supported runtimes" below.

```bash
git clone https://github.com/crossbario/cfxdb.git
cd cfxdb
git submodule update --init --recursive
just create cpy314
just install-dev cpy314
```

## Running the tests

```bash
just test cpy314            # the test suite
just test pypy312           # the same on PyPy (currently blocked, see below)
just check cpy314           # formatting, typing and the other checks
```

**Supported runtimes:** CPython 3.12–3.15. PyPy is targeted in principle
(cfxdb's own code is pure Python) but is **temporarily unavailable**: cfxdb
requires NumPy and no released NumPy ships a PyPy 3.12 wheel, so `just test
pypy312` cannot resolve its dependencies yet. PyPy returns once NumPy ships PyPy
wheels again. See
[fleet#37](https://github.com/crossbario/autobahn-crossbar-fleet/issues/37).

## Code style

`ruff` enforces formatting and linting (`just check-format cpy314`); the line length is 119. Add
docstrings for public APIs, and type hints for new code (`just check-typing cpy314`).

## Documentation

The documentation is reStructuredText, built with Sphinx: `just docs cpy314`.
