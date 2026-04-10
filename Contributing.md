# Contributing

## Setup

```bash
git clone https://github.com/pietro1704/Epub-to-Mp3.git
cd Epub-to-Mp3
mise run install
```

## Testing

Always run tests before committing:

```bash
mise run test                    # Full suite: Python + web lint + build
pytest -v --tb=short             # Python only (1076+ tests)
pytest -v --tb=short -k "name"   # Single test by name
cd web && npm test               # Web only
```

Add tests for every new feature or bug fix. Critical paths need unit + integration tests.

## Code Rules

- **All code in English** — no exceptions (comments, logs, docstrings)
- **Mirror features**: any change to `converter.py` must be mirrored in `server.py`
- **No speculative abstractions**: write only what the task requires
- **No extra error handling** for scenarios that can't happen
- Follow the existing factory pattern for new TTS engines

## Commit Messages

English, concise, focus on "why":

```
fix: raise skip threshold to 1500 chars to avoid false truncation
feat: add Kokoro engine with auto-scaling workers
ci: parallelize Python and Web jobs
```

## CI

CI runs on every push to master:
- Python tests + lint (ruff)
- Web tests + lint + build
- Sample EPUB smoke conversion (Edge-TTS, chapter 1)

CI must pass before merging. Monitor with:

```bash
gh run list --limit 5
gh run view <run_id> --log-failed
```

## Reporting Vulnerabilities

See [SECURITY.md](https://github.com/pietro1704/Epub-to-Mp3/blob/master/SECURITY.md) — do not open public issues for security bugs.

## Adding a TTS Engine

1. Create `python_app/src/tts/your_engine.py` implementing the base interface
2. Register in `TTSFactory` (`tts/__init__.py`)
3. Add to the fallback chain in `converter.py` (`_EngineSelectionMixin`)
4. Mirror the fallback logic in `server.py` (`_build_engine_chain`)
5. Add env vars to `config.py` and document in [[Configuration]]
6. Add tests in `python_app/tests/`
