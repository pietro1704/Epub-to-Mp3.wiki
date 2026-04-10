# Architecture

## Dual Conversion Paths

There are two completely separate conversion pipelines that must be kept in sync:

| Path | Entry point | Orchestration |
|------|-------------|---------------|
| **CLI** | `python -m python_app.main convert` | `converter.py` + 8 mixins |
| **Web** | `uvicorn python_app.server:app` | `server.py` + 4 helper submodules |

Any feature added to one path must be mirrored in the other.

## CLI Path (`converter.py`)

`AudioConverter` uses 8 mixins:

| Mixin | Responsibility |
|-------|---------------|
| `_HealthWatchdogMixin` | Detects stalled conversions |
| `_MetricsReportMixin` | Prints throughput summary |
| `_OutputFileMixin` | Assembles final MP3 / ZIP |
| `_CacheMixin` | Reads/writes parsed text cache |
| `_EdgeThrottleMixin` | Adaptive backoff for Edge-TTS |
| `_EngineSelectionMixin` | Four-tier fallback logic |
| `_RetryMixin` | Per-chapter retry with deferred safe pass |
| `_ValidationMixin` | WPM-based audio completeness check |

**Four-tier fallback per chapter:**
1. Edge multilingual
2. Edge monolingual (after `EDGE_MONOLINGUAL_THRESHOLD=3` failures)
3. Kokoro (after 3 more failures; EN/JA/ZH only)
4. Piper (after 3 more failures; all languages)

## Web Path (`server.py`)

Heavy logic extracted into 4 submodules:

| Module | Responsibility |
|--------|---------------|
| `_server_engine_helpers.py` | Engine chain, perf profile, language normalisation |
| `_server_job_helpers.py` | Job persistence, cleanup, progress checkpoints |
| `_server_audio_helpers.py` | Audio hashing, duplicate detection, output sorting |
| `_server_conversion_helpers.py` | Per-chapter progress helpers |

**Engine chain:** `_build_engine_chain()` → `_switch_to_next_engine()` → `_maybe_retry()`

Edge is disabled for the whole job after 2 consecutive chapter timeouts or if slow mode persists through a health check.

## EPUB Parsing (`ebook_reader.py`)

1. Tries NCX first (EPUB2), then `nav.xhtml` (EPUB3)
2. TOC hierarchy levels propagate to chapter numbers (`4.1`, `4.2`, ...)
3. Min-level wins when multiple TOC entries map to the same file
4. Duplicate chapter detection via Jaccard 3-gram similarity

## Caching (`cache_manager.py`)

- Per-chapter parsed text stored in `.cache/Book_Title/`
- In-memory cache (`_memory_cache`) avoids redundant disk reads within a session
- `--show-structure` saves cache without starting conversion

## Job Queue (`job_manager.py`)

- Async job queue with persistent JSON state in `.jobs/`
- Jobs survive server restarts
- TTL-based cleanup: completed jobs deleted after `COMPLETED_JOB_TTL_HOURS`

## Shared Paths (`paths.py`)

```
PERSISTENT_ROOT/
├── .cache/          # Parsed text per book
├── output/          # Final MP3s and ZIPs
├── .jobs/           # Web job metadata
└── .uploads/        # Uploaded EPUBs (web only)

PROJECT_ROOT/
└── models/piper/    # Piper ONNX model files (always local)
```

## Frontend (`web/src/`)

- React + TypeScript, built with Vite
- State machine in `hooks/useConversionFlow.ts`
- API client in `services/ConversionService.ts` (SSE + polling)
- i18n: pt-BR and en-US in `i18n/translations.ts`
