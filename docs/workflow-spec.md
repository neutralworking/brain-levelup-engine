# Workflow Specification — v1

## Overview

The v1 workflow is a linear, single-item pipeline. It processes one challenge seed per execution. No branching, no parallel paths. Publishing is manual.

## Stages

### Stage 1: Load next challenge seed

- **Node type:** Google Sheets node or HTTP Request (Baserow)
- **Action:** Retrieve first row where `status = pending`
- **Input:** Content queue (Google Sheets or Baserow table)
- **Output:** `{ id, challenge_type, prompt_text, difficulty, category, status, notes }`
- **Failure:** Log "no pending challenges", stop gracefully
- **Human review:** Operator adds and approves challenge seeds before this stage

### Stage 2: Generate hook

- **Node type:** HTTP Request to LLM API
- **Prompt file:** `prompts/hook_generator.txt`
- **Input variables:** `{{challenge_type}}`, `{{prompt_text}}`, `{{difficulty}}`
- **Output:** `{ hook_text, angle, curiosity_element, scroll_stop_factor }`
- **Failure:** Mark challenge as `error`, stop

### Stage 3: Generate challenge script

- **Node type:** HTTP Request to LLM API
- **Prompt file:** `prompts/challenge_script.txt`
- **Input variables:** `{{hook}}`, `{{challenge_type}}`, `{{prompt_text}}`, `{{difficulty}}`
- **Output:** `{ hook, challenge, countdown_cue, reveal, cta, full_script, estimated_duration_seconds, word_count }`
- **Validation:** Duration must be 10-25 seconds (warning if outside range)
- **Failure:** Mark challenge as `error`, stop

### Stage 4: Safety filter

- **Node type:** HTTP Request to LLM API
- **Prompt file:** `prompts/safety_filter.txt`
- **Input variables:** `{{full_script}}`, `{{hook}}`, `{{challenge_type}}`
- **Output:** `{ is_safe, verdict, concerns, suggestion, banned_phrases_found }`
- **Gate logic:** If `is_safe = false` or `verdict = reject`, mark as `needs_review` and stop
- **Gate logic:** If `verdict = needs_review`, mark as `needs_review` and stop
- **Human review:** Failed safety checks require manual review before reprocessing

### Stage 5: Generate metadata

- **Node type:** HTTP Request to LLM API
- **Prompt file:** `prompts/metadata.txt`
- **Input variables:** `{{script}}` (full script JSON)
- **Output:** `{ youtube_title, youtube_description, tiktok_caption, tags, category }`
- **Failure:** Continue with empty metadata (log warning)

### Stage 6: Generate visual brief

- **Node type:** HTTP Request to LLM API
- **Prompt file:** `prompts/visual_brief.txt`
- **Input variables:** `{{script}}`, `{{metadata}}`
- **Output:** `{ background_color, background_style, text_color, accent_color, mood, title_card_text, font_suggestion, overlay_elements }`
- **Note:** v1 stores this for reference but uses static defaults for rendering
- **Failure:** Continue with defaults (log warning)

### Stage 7: Generate voiceover

- **Node type:** HTTP Request to TTS API
- **Endpoint:** `POST /v1/audio/speech`
- **Body:** `{ model: "kokoro", input: full_script_text, voice: "af_heart" }`
- **Saves to:** `assets/audio/{challenge_id}_voiceover.wav`
- **Failure:** Mark as `error`, stop
- **TODO:** Exact request/response format depends on TTS engine version. Test with your local endpoint and adjust.

### Stage 8: Prepare render assets

- **Node type:** Function node (JavaScript in n8n)
- **Actions:**
  - Generate SRT subtitle file from script with estimated timings
  - Save SRT to `assets/captions/{challenge_id}.srt`
  - Determine background image path (default or from visual brief)
  - Build command arguments for render script
- **Output:** `{ background_path, audio_path, subtitles_path, output_path, title_text }`
- **TODO:** SRT timing generation is approximate. May need manual adjustment for v1.

### Stage 9: Render video

- **Node type:** Execute Command
- **Command:** `./scripts/render-short.sh --background {background_path} --audio {audio_path} --subtitles {subtitles_path} --output {output_path} --title "{title_text}"`
- **Output:** MP4 file at `data/output/{challenge_id}.mp4`
- **Failure:** Mark as `error`, log stderr

### Stage 10: Save output metadata

- **Node type:** Google Sheets node or HTTP Request (Baserow) + Code node for CSV
- **Actions:**
  - Append row to `data/output/generated_videos.csv`
  - Append row to `data/logs/pipeline_log.csv`
  - Update content queue status to `ready_for_review`
- **Failure:** Log error but do not delete generated video

## Error handling summary

| Stage | On failure |
|-------|-----------|
| 1 | Log "no pending", stop gracefully |
| 2 | Mark `error`, stop |
| 3 | Mark `error`, stop |
| 4 | Mark `needs_review`, stop |
| 5 | Continue with empty metadata, log warning |
| 6 | Continue with defaults, log warning |
| 7 | Mark `error`, stop |
| 8 | Mark `error`, stop |
| 9 | Mark `error`, log stderr, stop |
| 10 | Log error, keep generated video |

## Human review points

1. **Before Stage 1:** Operator adds and approves challenge seeds in the queue
2. **After Stage 4:** Failed safety checks route to `needs_review`
3. **After Stage 10:** Videos marked `ready_for_review` for manual publishing
4. **Publishing:** Entirely manual in v1

## Credentials

See `n8n/credentials-schema.md` for required credential configuration.

## Known limitations and TODOs

- SRT timing in Stage 8 is estimated from word count, not audio analysis
- Visual brief (Stage 6) is stored but not used for rendering in v1
- TTS request format may vary between Kokoro and Chatterbox versions
- Countdown overlay in render is time-based, not audio-synced
- No retry logic for transient LLM API failures (add in v2)
