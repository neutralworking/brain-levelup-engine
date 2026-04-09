# Architecture

## System overview

The brain-levelup-engine is a linear pipeline that turns challenge seeds into publishable short-form videos. Every run processes one challenge at a time.

```
┌─────────────┐    ┌─────────┐    ┌──────────┐    ┌─────────┐
│  Content    │───▶│  n8n    │───▶│  LLM     │───▶│  TTS    │
│  Queue      │    │  (orch) │    │  (script +│    │  Engine │
│  (Sheets/   │    │         │    │   safety) │    │ (Kokoro/│
│   Baserow)  │    │         │    │          │    │  Chtrbx)│
└─────────────┘    └────┬────┘    └──────────┘    └────┬────┘
                        │                              │
                        │       ┌──────────┐           │
                        │──────▶│  FFmpeg  │◀──────────┘
                        │       │  (render)│
                        │       └────┬─────┘
                        │            │
                        ▼            ▼
                   ┌─────────┐  ┌──────────┐
                   │ Tracking│  │  Output  │
                   │  Sheet  │  │  MP4 file│
                   └─────────┘  └──────────┘
```

## Components

### 1. Content queue (Google Sheets / Baserow)

- Stores challenge seeds with status tracking
- Columns: id, challenge_type, prompt_text, difficulty, category, status, created_at, notes
- n8n reads next row where status = `pending`
- After processing, status is updated to `ready_for_review`

### 2. n8n (orchestration)

- Self-hosted via Docker
- Runs the v1 linear workflow
- Calls LLM API for hook generation, script writing, safety filtering, metadata
- Calls TTS API for voiceover
- Triggers render script via Execute Command node
- Writes output metadata back to tracking sheet/CSV

### 3. LLM (script generation + safety filtering)

- Called via HTTP Request nodes in n8n
- Used for: hook generation, challenge script writing, safety filtering, metadata, visual brief, comment seeds
- Prompt templates stored in `/prompts/` and loaded by n8n
- Can be Claude API, OpenAI-compatible local model, or any HTTP LLM endpoint

### 4. TTS engine (voiceover)

- Kokoro TTS or Chatterbox TTS, running locally
- Exposes an HTTP API (OpenAI-compatible `/v1/audio/speech` endpoint)
- Receives script text, returns WAV/MP3 audio file
- Audio saved to `assets/audio/` before render

### 5. FFmpeg (video assembly)

- Called via `scripts/render-short.sh` or `scripts/render-short.py`
- Inputs: background image, voiceover audio, subtitle file (SRT)
- Output: 9:16 MP4 (1080x1920) with burned-in captions
- Optional title card prepended
- Optional countdown overlay
- Optional branded overlay composited on top
- No complex motion graphics — static background with text overlay

### 6. Output tracking

- `data/output/generated_videos.csv` tracks all generated videos
- `data/logs/pipeline_log.csv` tracks pipeline execution status
- Content queue row updated with final status

## Data flow

```
level_prompts.csv / Sheets row
  → hook_generator prompt → hook text + angle
  → challenge_script prompt → script JSON (hook, challenge, countdown_cue, reveal, cta)
  → safety_filter prompt → safety verdict (safe / needs_review / reject)
  → metadata prompt → title, description, tags
  → visual_brief prompt → background/overlay instructions
  → comment_seed prompt → pinned comment text
  → TTS API → voiceover.wav
  → FFmpeg render → output.mp4
  → tracking CSV/sheet updated
  → status = ready_for_review
```

## Network topology (single server)

All components run on one Linux machine:

| Service | Default port | Protocol |
|---------|-------------|----------|
| n8n | 5678 | HTTP |
| TTS (Kokoro/Chatterbox) | 8880 | HTTP |
| LLM API (if local) | 8080 | HTTP |
| Orshot (optional) | 3000 | HTTP |
| Baserow (optional) | 8000 | HTTP |

## File system layout

```
/home/operator/brain-levelup-engine/     # This repo
/home/operator/tts-server/               # TTS engine (separate install)
/home/operator/n8n-data/                 # n8n Docker volume (persistent)
```

## Security notes

- No secrets in the repo — all credentials via `.env` or n8n credential store
- n8n should not be exposed to the public internet without auth
- TTS and LLM endpoints are localhost-only by default
