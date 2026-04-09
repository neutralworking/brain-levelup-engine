# brain-levelup-engine

Automated content engine for generating faceless YouTube Shorts and TikTok videos with cryptic "level up" style challenges.

## What this is

A single-operator pipeline that takes a challenge seed, expands it into a short script with hook/challenge/countdown/reveal/CTA structure, generates voiceover audio, assembles a vertical video with captions, and queues it for manual review before publishing. No face camera. No cinematic AI video. Just solid, repeatable template-based content.

## What this is NOT

This is not a science, health, or brain-training channel. Content is framed as challenges, puzzles, tests, and levels. No medical, neurological, IQ, or brain-enhancement claims. See `docs/safety-rules.md` for details.

## Why a separate repo

This repo is separate from [language-tidbits-engine](https://github.com/neutralworking/language-tidbits-engine). Different content niche, different safety rules, different visual system. Same stack and architecture patterns.

## Stack

| Component | Tool | Why |
|-----------|------|-----|
| Orchestration | n8n (self-hosted) | Free, visual, API-friendly |
| TTS | Kokoro TTS or Chatterbox TTS | Local, open-source, no API costs |
| Image generation | Orshot (template-based) | Deterministic, no GPU needed for basic use |
| Video assembly | FFmpeg | Reliable, scriptable, free |
| Content queue | Google Sheets or Baserow | Simple, accessible, no DB setup |
| Prompts | Plain text files in repo | Version-controlled, editable |
| LLM | Claude API or local model | Script generation, safety filtering |

## Quick start

### Prerequisites

- Linux server (Ubuntu 22.04+ recommended)
- Docker and Docker Compose (for n8n)
- Python 3.10+
- FFmpeg 5.0+
- A TTS engine running locally (Kokoro or Chatterbox)

### Setup

```bash
git clone https://github.com/neutralworking/brain-levelup-engine.git
cd brain-levelup-engine
cp .env.example .env
# Edit .env with your actual values
chmod +x scripts/*.sh
./scripts/validate-assets.sh
```

### Running a test render

```bash
# Shell version
./scripts/render-short.sh \
  --background assets/backgrounds/default.png \
  --audio /path/to/voiceover.wav \
  --subtitles /path/to/captions.srt \
  --output data/output/test-video.mp4

# Python version
python3 scripts/render-short.py \
  --background assets/backgrounds/default.png \
  --audio /path/to/voiceover.wav \
  --subtitles /path/to/captions.srt \
  --output data/output/test-video.mp4
```

## v1 workflow

1. Add challenge seed to content queue (Google Sheets / Baserow)
2. n8n picks up next unprocessed challenge
3. LLM generates hook from challenge seed
4. LLM generates challenge script (hook → challenge → countdown → reveal → CTA)
5. Safety filter screens for banned claims
6. Metadata generated (titles, tags, captions)
7. Visual brief generated (for future template rendering)
8. TTS generates voiceover audio
9. FFmpeg assembles final 9:16 MP4 with burned captions
10. Output metadata saved to tracking sheet
11. Item marked `ready_for_review`
12. **Human reviews and publishes manually**

## Project structure

```
├── README.md
├── CLAUDE.md
├── .env.example
├── docs/
│   ├── architecture.md
│   ├── workflow-spec.md
│   ├── prompts.md
│   ├── publishing-rules.md
│   ├── safety-rules.md
│   └── visual-system.md
├── prompts/
├── data/
│   ├── input/
│   ├── output/
│   └── logs/
├── n8n/
│   ├── workflows/
│   └── samples/
├── scripts/
└── assets/
```

## Future improvements

- Automated publishing via YouTube/TikTok APIs
- A/B testing different hook styles
- Batch processing (multiple videos per run)
- Analytics feedback loop (engagement → challenge selection)
- Claude Code <> n8n MCP integration for workflow generation
- Thumbnail generation pipeline
- Dynamic difficulty progression across videos
- Orshot-driven challenge card templates
