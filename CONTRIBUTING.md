# Contributing

Use a topic branch for changes. Review [the project overview](README.md) and [the full guide](docs/user-and-developer-guide.md) first. Keep PRs focused, describe the problem and verification, and use synthetic fixtures only. Document changes to commands, dependencies, configuration or output contracts.

## Local checks

Run from the repository root. CI uses Python 3.12, avoids live provider credentials and uses the same scoped checks:

```bash
uv sync --locked --python 3.12
uv run --locked ruff format --check .
uv run --locked ruff check .
uv run --locked ty check
uv run --locked pytest -m 'not live_model and not public_download'
uv run --locked python scripts/verify_reference_pack.py reference_packs/enterprise_core
uv build
```

Do not include secrets, actual inbox/financial records, confidential documents, generated private outputs or broad unrelated refactors. Report any skipped checks and why. Live-provider quality is separate from deterministic checks.

The project explicitly declares MIT; preserve existing attributions and third-party terms.
