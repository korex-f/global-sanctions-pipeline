# 2. Project tooling, src layout, and quality gates

*Status: accepted (December 2026). [All decisions](README.md)*

- **What:** The project uses `uv` (`pyproject.toml`, `uv.lock`, `.python-version` set to `3.12`) with a `hatchling` build backend and a `src/sanctions_pipeline/` package layout. Quality gates are `ruff` (linting, import sorting, formatting), `basedpyright` in `standard` mode (type checking), `pytest` with `pytest-cov` (branch coverage), and `pre-commit` hooks.
- **Why:**
  - **Reproducible environments:** `pyproject.toml` declares intent (version ranges and tool settings) while `uv.lock` pins every direct and transitive package. Pinning `.python-version` to `3.12` (with `requires-python = ">=3.12"`) guarantees prebuilt binary wheels for data libraries like `duckdb`, `pyarrow`, and `psycopg`, avoiding compile failures on bleeding-edge Python releases.
  - **`src/` layout over flat scripts:** Forces Python and `pytest` to import the installed package rather than loose files in the repository root, catching packaging and import bugs early.
  - **Single fast linter/formatter with security rules:** Ruff covers style (`E`, `F`), import order (`I`), bug patterns (`B`), modern syntax (`UP`), pytest style (`PT`), and Bandit security checks (`S`). The `S` ruleset is directly relevant to a sanctions pipeline: it flags unsafe `xml.etree.ElementTree` usage (`S314`) and string-interpolated SQL (`S608`).
  - **Consistent type checking:** `basedpyright` with `[tool.pyright]` in `pyproject.toml` ensures the editor, terminal, and future CI enforce the exact same `standard` ruleset.
  - **Fast pre-commit hooks only:** Pre-commit runs only fast checks (`ruff`, YAML/TOML validation, whitespace, and `check-added-large-files`). Whole-project checks (`basedpyright`, `pytest`) run outside pre-commit so commits stay fast and hooks are never bypassed.
  - **Repo hygiene for data projects:** `.gitignore` excludes `data/`, `.venv/`, and `notebooks/`, and `check-added-large-files` acts as a second safety net so raw XML feeds (70+ MB) never enter Git history.
- **How:**
  - All runtime and dev tool configurations live in `pyproject.toml`; `uv.lock` pins the exact versions.
  - `.pre-commit-config.yaml` invokes `uv run ruff check --fix` and `uv run ruff format` (`language: system`) so pre-commit always uses the locked Ruff version rather than a separate global install.
  - `sqlfluff` and GitHub Actions CI are deferred until SQL models and unit tests exist, keeping config minimal and avoiding unused tooling.
- **Trade-offs:**
  - `standard` mode in `basedpyright` misses some issues that `recommended` mode catches (such as `Unknown` types); strictness can be raised once core models stabilize.
  - Leaving `basedpyright` out of `pre-commit` means type errors can slip into a local commit until `uv run basedpyright` or CI runs.
  - Gitignoring `notebooks/` keeps Git diffs clean and small, at the cost of exploratory notebooks remaining local-only; any durable schema or data-quality findings must be captured in `docs/`.
