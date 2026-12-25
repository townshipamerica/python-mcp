# townshipamerica-mcp (Python)

MCP server (stdio) and Python client for PLSS and Texas TXSS conversion, published to PyPI as `townshipamerica-mcp`. It calls the Township America API (`https://developer.townshipamerica.com`) and depends on the `townshipamerica` SDK. Requires Python 3.10+. Tools, environment variables, quota and client usage are in `README.md`.

## Commands

```bash
pip install -e ".[dev]"
pytest -v
hatch build      # needs: pip install hatch
```

No lint or type check is configured.

## Verification

Run `pytest -v`. CI (`.github/workflows/test.yml`) runs it on Python 3.10, 3.12 and 3.13 for pushes to main and for pull requests.

## Release

Pushing a `v*` tag runs `.github/workflows/publish.yml`: tests, build, a check that the tag matches the `version` in `pyproject.toml`, then `hatch publish` to PyPI (secret `PYPI_API_TOKEN`).

## Gotchas

- The version is also in `__version__` in `src/townshipamerica_mcp/__init__.py`, which the tag check does not cover.
- Constants in `src/townshipamerica_mcp/constants.py` are marked as aligned with the sibling `typescript-mcp` repo (file header).
- `TA_API_KEY` is a legacy alias for `TOWNSHIP_AMERICA_API_KEY` (`README.md`).
