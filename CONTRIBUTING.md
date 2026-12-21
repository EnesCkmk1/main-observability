# Contributing

## Local workflow

```bash
make setup
make lint
make test
make eval
```

Dependencies are pinned in `pyproject.toml` and installed from `requirements.lock` and `requirements-dev.lock`. After changing a pin (including Dependabot bumps, which only edit `pyproject.toml`), run `make lock` with [uv](https://docs.astral.sh/uv/) installed and commit the lock files. `make setup` runs `pip check` and fails if the lock files and `pyproject.toml` disagree.

Use the mock provider for reproducible changes. Keep examples synthetic, preserve the privacy defaults, and add or update deterministic evaluation cases when behavior changes.

## Pull requests

Describe the user-visible behavior, telemetry impact, evaluation evidence, and any configuration changes. Keep commits focused. Changes that affect prompts, retrieval, guardrails, or providers should include the relevant regression coverage.
