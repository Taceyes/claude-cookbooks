# Claude Cookbooks

A collection of Jupyter notebooks and Python examples for building with the Claude API, the Claude Agent SDK, and Claude Managed Agents.

## Quick Start

```bash
# Install dependencies (Python 3.11–3.12)
uv sync --all-extras

# Install pre-commit hooks
uv run pre-commit install

# Set up API key
cp .env.example .env
# Edit .env and add your ANTHROPIC_API_KEY
```

`uv` is the canonical package manager. Plain `pip install -e ".[dev]"` also works if `uv` is unavailable.

## Development Commands

```bash
make format        # Format code with ruff
make lint          # Run ruff linting
make check         # format-check + lint (run before committing)
make fix           # Auto-fix issues + format
make test          # Run pytest

# Notebook testing
make test-notebooks                              # Structure tests (fast, no API)
make test-notebooks-exec                         # Execute notebooks (slow, needs API key)
make test-notebooks-tox                          # Run in isolated tox env
make test-notebooks NOTEBOOK=path/to/nb.ipynb    # One notebook
make test-notebooks NOTEBOOK_DIR=capabilities    # One directory

make sort-authors  # Sort authors.yaml alphabetically
make clean         # Remove cache files
```

Direct `uv` equivalents:

```bash
uv run ruff format .            # Format
uv run ruff check .             # Lint
uv run ruff check --fix .       # Auto-fix
uv run pre-commit run --all-files
uv run pytest
```

Tox environments (defined in `tox.ini`): `structure`, `structure-single`, `execution`, `execution-single`, `registry`, `quick`, `third-party`, `lint`, `format`.

## Code Style

- **Line length:** 100 characters
- **Quotes:** Double quotes
- **Formatter / linter:** Ruff (rules `E, F, I, W, UP, S, B`; see `pyproject.toml` for ignores)
- **Target Python:** 3.11

Notebook files have relaxed rules for mid-file imports (E402), redefinitions (F811), and variable naming (N803, N806).

## Git Workflow

**Branch naming:** `<username>/<feature-description>` (e.g. `alice/add-rag-example`).

**Commit format (conventional commits):**

```
feat(scope): add new feature
fix(scope): fix bug
docs(scope): update documentation
style: lint/format
refactor: restructure code
test: add or update tests
chore: maintenance
ci: CI/CD changes
```

Keep commits atomic — one logical change per commit. Open one PR per feature/fix.

## Key Rules

1. **API Keys:** Never commit `.env`. Load via `dotenv.load_dotenv()` and access keys with `os.environ` / `os.getenv()`.

2. **Dependencies:** Use `uv add <package>` or `uv add --dev <package>`. Do not edit `pyproject.toml` directly.

3. **Models:** Always use current Claude model aliases. Check https://docs.claude.com/en/docs/about-claude/models/overview for the latest.
   - Sonnet: `claude-sonnet-4-6`
   - Haiku: `claude-haiku-4-5`
   - Opus: `claude-opus-4-6`
   - **Never use dated model IDs** (e.g. `claude-sonnet-4-6-20250514`). Always use the non-dated alias.
   - **Bedrock model IDs** follow a different format. Use the base Bedrock model ID from the docs:
     - Opus 4.6: `anthropic.claude-opus-4-6-v1`
     - Sonnet 4.5: `anthropic.claude-sonnet-4-5-20250929-v1:0`
     - Haiku 4.5: `anthropic.claude-haiku-4-5-20251001-v1:0`
     - Prepend `global.` for global endpoints (recommended): `global.anthropic.claude-opus-4-6-v1`
     - Note: Bedrock models before Opus 4.6 require dated IDs in their Bedrock model ID.

4. **Notebooks:**
   - Keep cell outputs in committed notebooks (intentional for demonstration).
   - One concept per notebook; clear narrative + headings.
   - Notebooks must run top-to-bottom without errors.
   - Use minimal tokens for example API calls; include error handling.

5. **Quality checks:** Run `make check` before committing. Pre-commit hooks run ruff and validate notebook structure on every commit.

## Adding a New Cookbook

1. Create the notebook in the appropriate directory (see Project Structure below).
2. Add an entry to `registry.yaml` with `title`, `description`, `path`, `authors`, `categories`, and `date`. Schema: `.github/registry_schema.json`.
3. Add new contributors to `authors.yaml` (schema: `.github/authors_schema.json`). Run `make sort-authors` to keep it alphabetical.
4. Run `make check` and `make test-notebooks NOTEBOOK=<path>`.
5. Open a PR using the template in `.github/pull_request_template.md`.

## Slash Commands & Agents

Defined in `.claude/`. They run identically locally (Claude Code) and in CI.

**`.claude/commands/`:**
- `/notebook-review` – Comprehensive notebook quality review
- `/model-check` – Validate Claude model references against current public models
- `/link-review` – Check links in changed files for quality and security
- `/add-registry` – Add a new notebook entry to `registry.yaml`
- `/review-issue` – Review and respond to a GitHub issue
- `/review-pr` – Review an open PR (interactive)
- `/review-pr-ci` – Review a PR and post the review to GitHub (automated CI use)

**`.claude/agents/`:**
- `code-reviewer` – Performs PR-style review of notebooks, GitHub Actions, and scripts.

**`.claude/skills/`:**
- `cookbook-audit` – Audit a cookbook notebook against the rubric.

## CI/CD

GitHub Actions workflows in `.github/workflows/`:

- `lint-format.yml` – ruff lint + format check
- `notebook-quality.yml` – Claude-powered notebook review
- `notebook-tests.yml` – Notebook execution tests
- `notebook-diff-comment.yml` – Diff summaries on PRs
- `claude-pr-review.yml` – Claude PR review
- `claude-model-check.yml` – Model usage validation
- `claude-link-review.yml` – Link validation (also `links.yml` via lychee — see `lychee.toml`)
- `verify-authors.yml` – Validate `authors.yaml` schema and ordering

External contributors get limited API testing to conserve resources.

## Project Structure

```
capabilities/         # Core Claude capabilities (classification, RAG, summarization, text-to-SQL, etc.)
skills/               # Skills feature notebooks (xlsx, pptx, pdf, docx generation) — see skills/CLAUDE.md
claude_agent_sdk/     # Claude Agent SDK examples (research, chief-of-staff, observability, SRE, session browser)
managed_agents/       # Claude Managed Agents (CMA) tutorials and example agents
patterns/agents/      # Agent design patterns (basic workflows, evaluator-optimizer, orchestrator-workers)
tool_use/             # Tool use, parallel tools, tool search, programmatic tool calling, memory
tool_evaluation/      # Tool/agent evaluation example
multimodal/           # Vision, charts, transcription, sub-agents
extended_thinking/    # Extended reasoning examples
coding/               # Coding-focused examples (e.g. frontend aesthetics)
observability/        # Usage / cost API examples
finetuning/           # Fine-tuning (e.g. on Bedrock)
misc/                 # Batch, caching, evals, JSON mode, citations, PDFs, session memory
third_party/          # Pinecone, Voyage, Wikipedia, MongoDB, Deepgram, ElevenLabs, LlamaIndex, WolframAlpha
tests/                # pytest suite (notebook structure & execution under tests/notebook_tests/)
scripts/              # Validation scripts (validate_notebooks.py, validate_authors_sorted.py, test_notebooks.py, ...)
.claude/              # Claude Code commands, agents, and skills shared with CI
.github/              # Workflows, issue/PR templates, JSON schemas
anthropic_cookbook/   # Empty placeholder package for the hatchling build backend
registry.yaml         # Index of all notebooks (title, path, authors, categories, date)
authors.yaml          # Contributor metadata
```

`claude_agent_sdk/` and `managed_agents/` each have their own `pyproject.toml` for SDK-specific dependencies. `skills/` has its own `CLAUDE.md` with Skills-specific guidance (beta headers, Files API quirks). `claude_agent_sdk/chief_of_staff_agent/CLAUDE.md` documents that example.

## Testing

- `tests/notebook_tests/` validates notebooks via pytest. Custom flags: `--notebook`, `--notebook-dir`, `--execute-notebooks`, `--notebook-timeout`, `--registry-only`. See `tests/conftest.py`.
- Execution tests need `ANTHROPIC_API_KEY` (and provider-specific keys: `OPENAI_API_KEY`, `VOYAGE_API_KEY`, `PINECONE_API_KEY`, `MONGODB_URI`, `DEEPGRAM_API_KEY`, `ELEVENLABS_API_KEY`, `WOLFRAM_APP_ID`).
- `scripts/validate_notebooks.py` runs in pre-commit on staged `.ipynb` files.
- `scripts/validate_authors_sorted.py --fix` keeps `authors.yaml` sorted (also runs in pre-commit).

## Security

- Never commit API keys or secrets. `.env` is in `.gitignore`.
- Report security issues to security@anthropic.com (see `CONTRIBUTING.md`).
