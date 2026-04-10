# Configuration

All settings are controlled via environment variables. No config file needed.

## Storage Paths

```bash
PERSISTENT_ROOT=.          # Root for cache/output/jobs (default: project root)
CACHE_DIR=.cache/          # Parsed text per book
OUTPUT_DIR=output/         # Final MP3s and ZIPs
JOBS_DIR=.jobs/            # Web job metadata
```

On HF Spaces (`SPACE_ID` is set), `PERSISTENT_ROOT` auto-switches to `/data/epub-to-mp3/`.

## Edge-TTS

```bash
EDGE_CHUNK_CHARS=12000           # Characters per request
EDGE_MAX_CONCURRENCY=12          # Parallel requests (HF: 1)
EDGE_MAX_SEGMENT_SECONDS=85      # Max audio segment duration
EDGE_ENABLE_PARALLEL=true        # Parallel chunks (HF: false)
EDGE_AUTO_TUNE=true              # Auto-adjust chunk size based on throughput
```

## Slow-Mode & Fallback Triggers

```bash
EDGE_MIN_CHARS_PER_SECOND=45     # Below this → slow mode (HF: 100)
EDGE_SLOW_RATIO_THRESHOLD=2.5    # Elapsed/estimated ratio trigger (HF: 1.5)
_CHAPTER_TIMEOUT_MAX=300         # Max seconds per chapter (HF: 120)
_CHAPTER_RETRY_ROUNDS=3          # Retry rounds before giving up
```

## Parallelism

```bash
CHAPTER_PARALLEL_COUNT=0         # 0 = auto-detect from CPU cores
KOKORO_MAX_WORKERS=0             # 0 = auto
PIPER_MAX_PROCS=0                # 0 = auto
```

## Oversized Chapters

```bash
MAX_CHAPTER_CHARS=0              # Skip chapters larger than N chars (0 = disabled)
EXPECTED_WPM=200                 # TTS speed for audio validation (Edge neural ≈ 200)
```

## Jobs & TTL

```bash
COMPLETED_JOB_TTL_HOURS=4       # How long to keep completed job files (HF: 48)
JOB_STALL_THRESHOLD_SECONDS=300  # Stall detection threshold
JOB_HEALTHCHECK_INTERVAL_SECONDS=15  # Slow-detection check interval (HF: 10)
```

## Upload Limits

```bash
MAX_UPLOAD_MB=100                # Max EPUB/PDF upload size
```

## HF Spaces Auto-Profile

When `SPACE_ID` is set, the following are applied automatically:

```bash
EDGE_MAX_CONCURRENCY=1
CHAPTER_PARALLEL_MAX=1
EDGE_ENABLE_PARALLEL=false
EDGE_CHUNK_CHARS=12000
EDGE_MIN_CHARS_PER_SECOND=100
EDGE_SLOW_RATIO_THRESHOLD=1.5
_CHAPTER_TIMEOUT_MAX=120
JOB_HEALTHCHECK_INTERVAL_SECONDS=10
COMPLETED_JOB_TTL_HOURS=48
```
