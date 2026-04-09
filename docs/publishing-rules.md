# Publishing Rules — Manual Review Checklist

## Pre-publish checklist

Review every video against these criteria before uploading.

### 1. Content safety

- [ ] No medical, neurological, or IQ claims
- [ ] No healing, therapy, or diagnosis language
- [ ] No pseudo-scientific framing
- [ ] No "sigma", "unstoppable", or guru language
- [ ] Content is framed as challenge/puzzle/test/level
- [ ] See `docs/safety-rules.md` for the full banned list

### 2. Script quality

- [ ] Hook grabs attention within 2 seconds
- [ ] Challenge is clear and understandable
- [ ] Countdown/suspense beat feels natural
- [ ] Reveal is satisfying and correct
- [ ] CTA encourages engagement (comment, replay, follow)
- [ ] Total duration: 10-25 seconds
- [ ] No jargon or cringe language

### 3. Audio quality

- [ ] Voiceover is clear, no glitches or artifacts
- [ ] Pacing feels natural, not rushed or dragging
- [ ] Volume is consistent throughout

### 4. Video quality

- [ ] Aspect ratio is 9:16 (1080x1920)
- [ ] Captions are readable on mobile
- [ ] Captions are synced to audio (no major drift)
- [ ] No text cut off at edges
- [ ] Background is not distracting
- [ ] Title card (if used) is clean and readable
- [ ] Countdown overlay timing matches audio (if used)

### 5. Metadata

- [ ] YouTube title is under 70 characters, includes #shorts
- [ ] YouTube description is accurate and engaging
- [ ] TikTok caption is under 150 characters with hashtags
- [ ] Tags are relevant (not trend-jacking)
- [ ] No metadata contradicts video content
- [ ] Category is Entertainment (not Education or Science)

### 6. Platform compliance

- [ ] No copyrighted music or images
- [ ] No community guideline violations
- [ ] No misleading or deceptive framing
- [ ] No inappropriate content

## Publishing workflow

1. Review video file in `data/output/`
2. Run through the checklist above
3. If any check fails, update status to `rejected` with rejection code in content queue
4. If all checks pass, upload to YouTube Shorts with generated metadata
5. Upload to TikTok with generated caption
6. Update content queue status to `published` with platform URLs
7. Log publish event in `data/logs/pipeline_log.csv`

## Rejection codes

Use these codes when marking a video as rejected:

| Code | Meaning |
|------|---------|
| `safety_violation` | Contains banned claims or phrasing |
| `audio_poor` | Voiceover quality issues |
| `caption_misaligned` | Subtitles out of sync |
| `too_long` | Over 25 seconds |
| `too_short` | Under 10 seconds |
| `boring_hook` | Hook doesn't grab attention |
| `metadata_bad` | Title/description issues |
| `challenge_unclear` | Challenge or reveal is confusing |
| `answer_wrong` | Reveal answer is incorrect |
| `other` | Other issue (add note) |

## Posting schedule

- **Testing phase:** 1 video per day
- **Scaling phase:** 2-3 videos per day after pipeline reliability is proven
- **Timing:** Post at consistent times (test what works)
- **Platform stagger:** 24-hour gap between YouTube and TikTok for same content
