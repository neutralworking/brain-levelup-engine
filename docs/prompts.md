# Prompt Documentation

Each prompt file in `/prompts/` is a self-contained template designed for a specific stage of the pipeline. The LLM receives the prompt with variables substituted by n8n before the API call.

## Variable syntax

Variables in prompts use `{{variable_name}}` notation. n8n's expression system replaces these before sending to the LLM.

---

## prompts/hook_generator.txt

**Purpose:** Take a raw challenge seed and generate a curiosity-driven hook that stops the scroll.

**Input variables:**
- `{{challenge_type}}` — Type of challenge (e.g., "pattern_recognition", "reaction_test")
- `{{prompt_text}}` — Raw challenge description
- `{{difficulty}}` — Difficulty level (easy, medium, hard)

**Expected output (JSON):**
```json
{
  "hook_text": "Only 4% of people can spot the pattern in under 3 seconds.",
  "angle": "Speed-based exclusivity challenge",
  "curiosity_element": "The implied rarity of success",
  "scroll_stop_factor": "Competitive urgency"
}
```

---

## prompts/challenge_script.txt

**Purpose:** Generate a complete short-form video script from the hook and challenge seed.

**Input variables:**
- `{{hook}}` — Hook text from hook_generator output
- `{{challenge_type}}` — Type of challenge
- `{{prompt_text}}` — Raw challenge description
- `{{difficulty}}` — Difficulty level

**Expected output (JSON):**
```json
{
  "hook": "Only 4% of people can spot the pattern in under 3 seconds.",
  "challenge": "Look at this sequence: 2, 6, 18, 54... What comes next?",
  "countdown_cue": "You have 5 seconds. Go.",
  "reveal": "The answer is 162. Each number is multiplied by 3.",
  "cta": "Drop your time in the comments. Follow for Level 2.",
  "full_script": "Only 4% of people can spot the pattern in under 3 seconds. Look at this sequence...",
  "estimated_duration_seconds": 18,
  "word_count": 45
}
```

**Constraints:**
- Total word count: 25-60 words (for 10-25 second videos)
- Structure: Hook → Challenge → Countdown cue → Reveal → CTA
- Language: Simple, punchy, globally understandable
- No medical/neuro/IQ claims (see safety_filter)

---

## prompts/metadata.txt

**Purpose:** Generate platform-ready metadata for YouTube Shorts and TikTok.

**Input variables:**
- `{{script}}` — Full script JSON from challenge_script output

**Expected output (JSON):**
```json
{
  "youtube_title": "Can you spot the pattern? Level 7 #shorts",
  "youtube_description": "Most people miss this. Can you crack the sequence in under 5 seconds? #puzzle #challenge #pattern",
  "tiktok_caption": "Level 7: spot the pattern in 5 seconds 🧩 #puzzle #challenge #levelup",
  "tags": ["puzzle", "challenge", "pattern recognition", "level up", "brain challenge"],
  "category": "Entertainment"
}
```

**Constraints:**
- YouTube title: under 70 characters, include #shorts
- TikTok caption: under 150 characters with hashtags
- Tags: 5-10 relevant tags
- Category: Entertainment (not Education or Science)
- No clickbait that contradicts the actual content

---

## prompts/safety_filter.txt

**Purpose:** Screen challenge scripts for banned claims, pseudo-scientific framing, and content that drifts into medical/neurological territory.

**Input variables:**
- `{{full_script}}` — Complete script text
- `{{hook}}` — Hook text
- `{{challenge_type}}` — Type of challenge

**Expected output (JSON):**
```json
{
  "is_safe": true,
  "verdict": "safe",
  "concerns": "None. Content is framed as a pattern challenge with no health claims.",
  "suggestion": "",
  "banned_phrases_found": []
}
```

**Verdict levels:**
- `safe` — No banned claims, clean framing
- `needs_review` — Borderline phrasing that could be misread
- `reject` — Contains banned claims or pseudo-scientific framing

**Gate rule:** If `is_safe = false` or `verdict != safe`, the pipeline stops and the challenge is flagged for human review.

---

## prompts/visual_brief.txt

**Purpose:** Generate visual style instructions for the video. In v1 this is stored for reference; in v2 it will drive template-based image generation via Orshot.

**Input variables:**
- `{{script}}` — Full script JSON
- `{{metadata}}` — Metadata JSON (title, tags)

**Expected output (JSON):**
```json
{
  "background_color": "#0a0a1a",
  "background_style": "dark gradient with subtle grid pattern",
  "text_color": "#ffffff",
  "accent_color": "#00ff88",
  "mood": "cryptic, game-like",
  "title_card_text": "Level 7: Spot the Pattern",
  "font_suggestion": "Bold monospace or geometric sans-serif",
  "overlay_elements": ["progress bar", "level indicator"]
}
```

**Notes:**
- v1 ignores most of this and uses a default background
- The brief is saved to output metadata for future template rendering
- Keep suggestions achievable with basic image tools
- See `docs/visual-system.md` for the channel's visual language

---

## prompts/comment_seed.txt

**Purpose:** Generate a pinned comment and engagement-driving comment seeds to post alongside the video.

**Input variables:**
- `{{script}}` — Full script JSON
- `{{challenge_type}}` — Type of challenge
- `{{difficulty}}` — Difficulty level

**Expected output (JSON):**
```json
{
  "pinned_comment": "Drop your time below ⬇️ Level 8 drops tomorrow.",
  "comment_seeds": [
    "Got it in 2 seconds 🔥",
    "Wait... is it 162 or 148?",
    "This one actually got me 😅"
  ],
  "engagement_hook": "Reply with your answer before watching the reveal"
}
```

**Constraints:**
- Pinned comment: 1-2 sentences, drives engagement
- Comment seeds: 2-4 realistic-sounding comments
- No fake engagement (seeds should sound natural, not bot-like)
- No health/performance claims in comments either
