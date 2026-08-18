# CLAUDE.md

Guidance for AI assistants working in this repository.

## What this repository is

This is **`adk-docs`** — the source for the [Agent Development Kit (ADK)](https://adk.dev)
documentation site, published at <https://adk.dev>. It is a **documentation
project**, not the ADK framework itself. The framework lives in separate,
per-language upstream repositories (Python, TypeScript, Go, Java, Kotlin).

The site is built with **MkDocs** + the **Material for MkDocs** theme. Content is
Markdown under `docs/`, with runnable code examples under `examples/`.

> Because this repo documents a multi-language SDK, most conceptual pages present
> the same idea across languages using tabbed code blocks. Keep parity in mind when
> editing.

## Repository layout

| Path | Purpose |
|------|---------|
| `docs/` | All documentation content (Markdown). Each top-level subdir is a section (e.g. `agents/`, `tools/`, `sessions/`, `deploy/`, `mcp/`, `a2a/`, `evaluate/`, `runtime/`). |
| `docs/integrations/` | Third-party integration pages, auto-discovered into a card catalog. Not in the main nav (`not_in_nav`). |
| `docs/api-reference/` | **Generated** API/CLI reference (HTML). Do not edit by hand — see below. |
| `examples/` | Runnable code snippets/samples, one subtree per language: `python/`, `typescript/`, `go/`, `java/`, `kotlin/`. Docs embed these via snippet includes. |
| `mkdocs.yml` | Site config: nav, theme, plugins, Markdown extensions. |
| `scripts/integrations.py` | MkDocs macros module that renders the integrations catalog grid. |
| `tools/` | Generators for reference docs, feature matrix, and snippet checks (per language). |
| `overrides/` | Material theme template overrides (header, nav, actions). |
| `.agents/skills/` | Repo-scoped skills for AI coding agents (see below). |
| `.github/workflows/` | CI: docs build, link check, per-language snippet/lint/test checks. |
| `requirements.txt` | Python deps for building the docs. |
| `site/` | Build output. Generated; do not edit. |

## Local development

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
mkdocs serve          # local server, usually http://127.0.0.1:8000/
```

Build the way CI does (this must pass before a PR merges):

```bash
mkdocs build --strict   # --strict turns warnings (e.g. broken nav/snippet paths) into errors
```

## Conventions

### Multi-language code

Concept pages show each language in a **tabbed block**. Use Material content tabs:

```markdown
=== "Python"

    ```python
    ...
    ```

=== "Java"

    ```java
    ...
    ```
```

### Embedding code from `examples/`

Do **not** paste large code blocks inline. Use `pymdownx.snippets` includes so the
code stays runnable and tested. `check_paths: true` is enabled, so a wrong path
fails `mkdocs build --strict`.

```markdown
--8<-- "examples/python/snippets/agents/llm-agent/capital_agent.py:instruction"
```

The `:instruction` suffix references a named section marked in the source file. Put
real, working code in `examples/<lang>/...` and include it — don't duplicate it.

### Integration pages

- Live in `docs/integrations/<name>.md` with `catalog_title`, `catalog_description`,
  and `catalog_icon` frontmatter. The catalog grid is rendered by the
  `render_catalog` macro in `scripts/integrations.py`.
- Add a square logo to `docs/integrations/assets/<name>.png`.
- Follow an **existing shipping page** as the template (e.g. `github.md`, `notion.md`
  for MCP tools; `phoenix.md`, `arize-ax.md` for observability; `daytona.md` for
  plugins), not just the skeleton in `CONTRIBUTING.md`.
- Prefer the `integration-create` / `integration-review` skills (below) when
  authoring or reviewing these pages.

### General

- Match the structure, tone, and formatting of neighboring pages.
- Add a nav entry to `mkdocs.yml` when creating a genuinely new page (integration
  pages are excluded from nav on purpose).
- Include complete, runnable examples; link out for platform-specific detail.
- Every source file carries the Apache 2.0 license header (see `.github/header-checker-lint.yml`).

## Do NOT edit: generated content

- **`docs/api-reference/`** — pre-built HTML generated from the upstream ADK source
  repos and overwritten on each regeneration. To change reference docs, edit
  docstrings/exports in the relevant language's ADK source repo. The generators live
  under `tools/*-api-docs/`, `tools/*-cli-docs/`.
- **`site/`** — MkDocs build output.
- **`docs/tools/feature-matrix`-style generated tables** — updated by
  `tools/feature-matrix` and the `feature-matrix-updater` workflow.
- **`llms.txt` / `llms-full.txt`** at the repo root are stubs; the real files are
  generated and hosted on the site (via the `mkdocs-llmstxt` plugin).

## AI-assisted skills (`.agents/skills/`)

Repo-scoped skills available to compatible AI coding tools:

- **`integration-create`** — scaffold a new `docs/integrations/` page using the right
  category template.
- **`integration-review`** — review an integration page/PR for frontmatter,
  structure, working code, valid links, and catalog conventions.
- **`api-reference-audit`** — audit generated reference docs.
- **`adk-bot-review`** — automated docs review.

## CI checks (what must pass)

Run these expectations locally before pushing:

- **Build Docs** — `mkdocs build --strict` (broken links, missing snippet paths, and
  nav problems fail the build).
- **Check external links** — `lychee` runs over `docs/` (config in `lychee.toml`,
  ignores in `.lycheeignore`).
- **Per-language snippet checks** — Python lint (`black`, `flake8`) and tests
  (`pytest`), Go fmt + build, Kotlin snippets, TypeScript snippets. These run against
  changed sample directories, so keep `examples/` code compiling and formatted.

## Deployment

- **Production** is served from **GitHub Pages** via the `publish-docs.yaml` workflow
  on `main`.
- **Deploy previews** build on Netlify (`netlify.toml`) with `mkdocs build`.

## Contributing workflow

See `CONTRIBUTING.md` for the full process. In short: open an issue first for new
pages or major changes; small fixes (typos, links) need no issue; test with
`mkdocs serve`; contributions require signing the Google CLA. API/CLI reference
changes go to the upstream source repos, not here.
