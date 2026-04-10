# TTS Engines

## Comparison

| Engine | Languages | Quality | Speed | Requires |
|--------|-----------|---------|-------|----------|
| **Edge-TTS** | All | ⭐⭐⭐ | Fastest | Internet |
| **Kokoro** | EN, JA, ZH | ⭐⭐⭐ | Fast (local) | `espeak-ng` |
| **Piper** | All | ⭐⭐ | Moderate (local) | ONNX model file |

## Fallback Chain

**CLI** (`converter.py`): Edge multilingual → Edge monolingual → Kokoro → Piper

**Web** (`server.py`): Edge → Kokoro → Piper (ranked by live telemetry chars/s)

Engines fail over automatically per chapter. Piper is the last resort — it always works offline for any language.

## Edge-TTS

- Microsoft Azure neural voices, accessed via the free Edge browser endpoint
- Highest quality, fastest throughput (~200 WPM)
- Rate-limited on shared IPs (HF Spaces); uses adaptive backoff + slow-mode detection
- Supports all languages and ~300 voices

**Key env vars:**
```bash
EDGE_CHUNK_CHARS=12000           # Characters per request
EDGE_MAX_CONCURRENCY=12          # Parallel requests (HF: 1)
EDGE_MIN_CHARS_PER_SECOND=45     # Slow-mode trigger (HF: 100)
```

### pt-BR voices (Edge)
Female: Francisca, Brenda, Elza, Giovanna, Leila, Leticia, Manuela, Yara, Thalita  
Male: Antonio, Donato, Fabio, Humberto, Julio, Nicolau, Valerio

## Kokoro

- 82M parameter neural TTS model, runs locally
- EN, JA, ZH only — for pt-BR it is skipped and falls through to Piper
- Requires `espeak-ng` system package for phoneme generation
- Auto-scales workers to available CPU cores

**Key env vars:**
```bash
KOKORO_CHUNK_CHARS=3000
KOKORO_MAX_WORKERS=0    # 0 = auto
```

## Piper

- Offline ONNX-based TTS; models downloaded on first use and cached in `models/piper/`
- Supports all languages
- Subprocess-based; scales to available CPU cores

**Key env vars:**
```bash
PIPER_CHUNK_CHARS=5000
PIPER_MAX_PROCS=0       # 0 = auto
DISABLE_PIPER_FALLBACK=0  # Set to 1 to retry Edge instead of falling to Piper
```

### pt-BR voices (Piper)
- `pt_BR-faber-medium` (recommended)
- `pt_BR-edresson-low`
