# Web Server & API

## Starting the Server

```bash
mise run web                                   # Recommended (sets up everything)
uvicorn python_app.server:app --port 8000      # Direct
python hf_app.py                               # HF Spaces entry (port 7860)
```

Frontend dev server (hot reload):

```bash
cd web && npm run dev
```

## API Reference

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/api/convert` | Upload EPUB/PDF and start conversion |
| `GET` | `/api/jobs/{job_id}` | Job status + SSE progress stream |
| `POST` | `/api/jobs/{job_id}/cancel` | Cancel a queued or running job |
| `GET` | `/api/outputs/{job_id}/{filename}` | Download MP3 / ZIP |
| `GET` | `/api/voices` | Available voices for the frontend |
| `GET` | `/api/telemetry` | Engine throughput (chars/s) |
| `GET` | `/api/health` | Health check |
| `GET` | `/api/sessions` | Conversion session log |
| `DELETE` | `/api/sessions` | Clear session log |
| `GET` | `/api/uploads` | List uploaded files |
| `POST` | `/api/uploads` | Upload a file without starting conversion |

## Upload Limits

Default: **100 MB**. Override:

```bash
export MAX_UPLOAD_MB=200          # backend
export VITE_MAX_UPLOAD_MB=200     # frontend build
```

## SSE Progress Stream

`GET /api/jobs/{job_id}` returns a Server-Sent Events stream. Each event is a JSON object:

```json
{
  "job_id": "...",
  "status": "converting",
  "progress": 0.45,
  "chapters": [
    {"index": 1, "title": "Chapter 1", "status": "done", "duration_s": 312},
    {"index": 2, "title": "Chapter 2", "status": "converting", "progress": 0.6}
  ]
}
```

## Job Lifecycle

```
queued → converting → done
                    ↘ failed
```

Completed job files are retained for 4 hours locally (48 hours on HF Spaces).
Override: `COMPLETED_JOB_TTL_HOURS=24`.
