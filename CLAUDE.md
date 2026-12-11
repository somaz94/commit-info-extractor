# CLAUDE.md - commit-info-extractor

GitHub Action to extract and process information from commit messages using customizable patterns and commands.

## Project Structure

```
entrypoint.py                    # Thin wrapper (calls app.main.run)
app/
  __init__.py
  main.py                       # Orchestration entrypoint
  config.py                     # AppConfig dataclass (from_env, validate)
  git_client.py                 # Git operations (configure, fetch commits)
  extractor.py                  # Extraction logic (command & regex pattern)
  formatter.py                  # Output formatting (text/json/csv)
  output_writer.py              # GITHUB_ENV/GITHUB_OUTPUT writing
  logger.py                     # Logging utilities (header, debug, error)
tests/
  __init__.py
  conftest.py                   # pytest fixtures (clean_env, default_env)
  test_config.py                # AppConfig unit tests
  test_extractor.py             # Extraction logic tests
  test_formatter.py             # Formatter tests
  test_git_client.py            # Git client tests
  test_output_writer.py         # Output writer tests
  test_main.py                  # Integration tests (mocked)
  test_local.py                 # Local integration test (requires git repo)
backup/
  entrypoint.py                 # Original single-file entrypoint
Dockerfile                      # Single-stage (python:3.14-slim)
action.yml                      # GitHub Action definition (10 inputs, 3 outputs)
requirements-dev.txt            # pytest, pytest-cov, ruff (pinned)
.coveragerc                     # Coverage config
```

## Build & Test

```bash
make venv          # Create virtualenv and install dev dependencies
make test          # Run unit tests with coverage
make test-local    # Run local integration test
make coverage      # Generate HTML coverage report
make lint          # Lint with ruff (make lint-fix to auto-fix)
make format        # Format with ruff (make format-check to verify)
make ci            # Lint + format check + unit tests
make clean         # Remove venv, cache, and build artifacts
make help          # Show all available commands
```

## Key Inputs

- **Required**: `commit_limit`
- **Options**: `extract_command`, `extract_pattern`, `pretty`, `key_variable`, `fail_on_empty`, `output_format` (text/json/csv), `commit_range`
- **Advanced**: `debug`, `timeout`
- **Note**: `extract_command` and `extract_pattern` are mutually exclusive

## Outputs

`key_variable`, `value_variable`, `match_count`

## Workflow Structure

| Workflow | Name | Trigger |
|----------|------|---------|
| `ci.yml` | `Continuous Integration` | push(main), PR, dispatch |
| `release.yml` | `Create release` | tag push `v*`, dispatch (`image_tag` seeds the image before the tag) |
| `changelog-generator.yml` | `Generate changelog` | after release, PR merge, dispatch |
| `use-action.yml` | `Smoke Test (Released Action)` | after release, dispatch |

### Workflow Chain
```
tag push v* -> Create release
                ├-> Smoke Test (Released Action)
                └-> Generate changelog
```

### CI Structure
```
unit-tests ──┬──> docker-build
             ├──> test-basic-extraction
             ├──> test-pattern-extraction
             └──> test-options
```

## Testing Notes

- Modular `app/` package with dataclass config, pytest fixtures, 90%+ coverage
- Local integration test in `tests/test_local.py`, also run by CI's `unit-tests` job (needs `fetch-depth` of at least 4 for its `HEAD~3..HEAD` case)
- Integration tests in ci.yml run this commit's code through `uses: ./.action`, a HEAD export
  whose image is switched to the Dockerfile, because `uses: ./` would run the image pinned in `action.yml`
- Smoke tests in `use-action.yml` use `somaz94/commit-info-extractor@v1` (released)
- Uses `subprocess.run` with shell=True for extract commands

## Conventions

- **Commits**: Conventional Commits (`feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `ci:`, `chore:`)
- **Branches**: `main` (production)
- **Secrets**: `PAT_TOKEN` (cross-repo ops), `GITHUB_TOKEN` (changelog, releases)
- **Docker**: Single-stage build, python:3.14-slim base
- **Comments**: English only
- **Release**: `git switch` (not `git checkout`), git-cliff for RELEASE.md
- **paths-ignore**: `.github/workflows/**`, `**/*.md`, `backup/**`
- **Testing**: pytest with coverage, fixtures in conftest.py
- Do NOT commit directly - recommend commit messages only
