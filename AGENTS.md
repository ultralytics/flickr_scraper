# AGENTS.md

## Core Principles (CRITICAL)

**Less is more. The simplest solution is the best solution.** The action hierarchy for every change: **Delete > Replace > Add**.

1. **Solve at the owner**: Put behavior in the code path that owns or observes it. For fixes, never guard a symptom with a staleness check, initialization flag, skip-first-call branch, or `try/except` around broken logic; relocate the trigger and delete the wrong path. For features, extend the existing owner rather than creating a parallel abstraction.
2. **Search and reuse first**: Search the whole repository before creating a feature, component, helper, workflow, or utility. Reuse or adapt what exists, consolidate in-scope duplication in the shared owner, and delete duplicate paths. Three similar lines beat a helper nobody else calls.
3. **Delete and modify existing code before creating new code**: Bugfixes are net-negative by default unless deletion and relocation are demonstrably impossible. A new file must first prove it cannot fit cleanly in an existing owner.
4. **Keep scope minimal**: Implement only the simplest complete solution. Avoid impossible-state handling, speculative flags, compatibility shims, policy scaffolding, and unrelated cleanup. Tests are out of scope by default — rely on existing coverage and focused validation; only an uncovered, high-risk regression path justifies minimal new test code.
5. **Ship zero-regression, production-ready changes**: Understand what you remove instead of retaining broken code as insurance. Remove unused imports, functions, types, files, and comments; run relevant cleanup checks; and thoroughly debug and validate the changed owner. Do not break existing features or workflows unless the PR intentionally removes them with evidence.

**Review gate:** for every addition, the reviewer decides whether deleting or changing existing code would have fixed the problem instead — if it would, that is a blocking finding. A missing or thin PR description is never itself a finding.

NEVER push to `main`. NEVER force push. Always start work in a new git worktree (`git worktree add`) on a feature branch and open a PR — never edit the primary checkout directly, it may hold in-flight work.

## PR Workflow

After opening a PR:

1. Wait for the automated PR review and auto-format commit from Ultralytics Actions (`format.yml`), then pull and address every finding.
2. Review the full diff in-session against the Core Principles, performance, and the review gate above, then batch the fixes into one commit and push. After each round of bot or human commits, pull and resume the same reviewer on `<last-reviewed-sha>..HEAD` plus anything that delta could have invalidated. Repeat until the local head matches the live head.
3. Hand off or merge only on a clean final pass: one cold full-diff review returning LGTM with no findings, on a head that is still live at merge time.
4. Never fight other commits: Ultralytics Actions pushes auto-format and header commits, and multiple users may work on the same PR. `git pull --rebase` before pushing; never reset or revert commits you did not author.
5. After the PR merges, clean up: remove local worktrees and branches for it, then `git checkout main && git pull`.

## Commands

```bash
uv pip install -r requirements.txt pytest # CI also installs `ultralytics`; tests don't need it
python -m compileall -q .                 # CI's first gate
pytest -q                                 # hermetic: no network or Flickr credentials
pytest tests/test_flickr_scraper.py::test_get_urls_uses_json_search_and_redacts_output -v
python flickr_scraper.py --search 'honeybees on flowers' --n 10 --download # live run, needs credentials
```

- CI (`ci.yml`): one job, `ubuntu-latest`, Python 3.11, plus a daily schedule. The README promises Python 3.8+, and the bot's Ruff runs with `--target-version py38`.
- No `pyproject.toml` or in-repo Ruff/pytest config: a script repo, not a package. No `__version__`, no releases.

## Where to look

- CLI, credentials, search loop → `flickr_scraper.py` (`resolve_credentials()`: `--key`/`--secret`, then `FLICKR_API_KEY`/`FLICKR_API_SECRET`, then the module `key`/`secret` constants; `get_urls()`).
- Download and filename sanitizing → `utils/general.py` (`download_uri`, `safe_filename_from_uri`), the only module imported by the scraper and tests.
- Standalone scripts, run directly and never imported → `utils/clean_images.py` (needs OpenCV, which is not in `requirements.txt`), `utils/multithread_example.py`, `utils/flickr_scraper_noapi.py`.
- Tests → `tests/test_flickr_scraper.py`; `tests/conftest.py` puts the repo root on `sys.path`.

## Conventions

- Google-style docstrings. Ultralytics Actions adds the `# Ultralytics 🚀 AGPL-3.0 License` header to new files and pushes Ruff/docformatter/Prettier/codespell fixes to PRs; don't add headers by hand.
- Tests monkeypatch `FlickrAPI` and `requests.get`; never add live Flickr calls or credentials.

## Pitfalls

- `get_urls()` uses the `photos.search` parsed-JSON response directly (not `flickrapi.walk()`), keeps only photos with `url_o`, and never builds URLs from other metadata so secret-bearing fields stay out of paths and logs; the README documents both.
- Downloads go to `./images/<search with spaces → _>/` under the current working directory, not the repo root.
