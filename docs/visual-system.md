# Visual System

## Overview

This document defines the visual language for the brain-levelup channel. All videos should feel consistent, recognizable, and on-brand. The aesthetic is cryptic, futuristic, clean, and game-like.

## Color palette

| Role | Color | Hex | Usage |
|------|-------|-----|-------|
| Primary background | Near-black | `#0a0a1a` | Video background base |
| Secondary background | Dark navy | `#0f0f2e` | Gradient blend, cards |
| Primary text | White | `#ffffff` | Captions, main text |
| Accent 1 | Electric green | `#00ff88` | Success, reveals, CTAs |
| Accent 2 | Neon cyan | `#00d4ff` | Countdown, highlights |
| Accent 3 | Hot pink | `#ff0066` | Warnings, urgency |
| Muted text | Gray | `#888899` | Secondary info, labels |

Limit each video to the primary background + white text + one accent color. Do not use all accents in a single video.

## Typography

- **Captions:** Bold sans-serif, large (48-64pt at 1080x1920)
- **Title cards:** Extra-bold, centered, 64-80pt
- **Countdown numbers:** Ultra-bold, centered, 120-200pt
- **Level indicators:** Monospace or geometric sans-serif, 32pt

Font stack (in order of preference):
1. Montserrat Bold / ExtraBold
2. Inter Bold
3. DejaVu Sans Bold (fallback, always available on Linux)

## Video card types

Each video uses a sequence of these reusable card types:

### 1. Title card (optional, 2-3 seconds)
- Dark background (`#0a0a1a`)
- Level number or challenge type in accent color
- Challenge title in white, centered
- Subtle fade-in

### 2. Challenge card (3-6 seconds)
- Dark background
- Challenge prompt in large white text
- Visual element if applicable (sequence, grid, image)
- Clean layout, no clutter

### 3. Countdown beat (3-5 seconds)
- Large countdown numbers (5, 4, 3, 2, 1) in accent color
- Numbers centered on screen
- Optional pulsing or scale animation (keep subtle)
- Voiceover says "You have X seconds"

### 4. Reveal card (2-4 seconds)
- Answer displayed in accent green (`#00ff88`)
- Brief explanation in white below
- Optional "correct" or "level complete" indicator

### 5. CTA card (2-3 seconds)
- "Follow for Level X" or similar
- Simple, clean, not pushy
- Channel name or logo if available

## Motion and transitions

### Keep it minimal
- Prefer hard cuts between cards
- If using transitions, limit to simple fades (0.3-0.5s)
- No spinning, zooming, or complex motion graphics in v1

### Acceptable motion patterns
- Fade in/out between cards
- Countdown number scale pulse (subtle, 10-15% scale)
- Text slide-up for reveals
- Subtle background grid movement (if using animated background)

### Do NOT use
- Spinning transitions
- Zoom bursts
- Particle effects
- Glitch effects that obscure text
- Fast strobing (accessibility concern)

## Caption styling

Burned-in captions use these ASS/SSA style parameters:

```
FontSize=48
FontName=DejaVu Sans Bold
PrimaryColour=&H00FFFFFF    (white text)
OutlineColour=&H00000000    (black outline)
BorderStyle=3               (opaque box behind text)
Outline=2
Shadow=0
MarginV=120                 (120px from bottom)
Alignment=2                 (bottom center)
BackColour=&H80000000       (semi-transparent black box)
```

Captions must be:
- Readable at phone size (no tiny text)
- High contrast against background
- Not overlapping with other UI elements
- Synced to audio within 0.5 seconds

## Overlay elements

### Branded overlay (optional)
- Small logo or channel name in corner
- Semi-transparent, non-distracting
- Position: top-right or bottom-left
- Size: no more than 10% of frame width

### Level/progress indicator (future)
- Small progress bar or level badge
- Position: top-left
- Shows "LEVEL X" in monospace font
- Uses accent color

### Countdown overlay
- Large centered numbers
- Accent cyan (`#00d4ff`) or white
- Each number displayed for 1 second
- Clean, no extra decoration

## Background patterns

For v1, use static backgrounds. Future versions may use Orshot templates.

### Default background
A solid dark gradient is the simplest starting point:
```bash
ffmpeg -f lavfi -i "color=c=0x0a0a1a:s=1080x1920" -frames:v 1 assets/backgrounds/default.png
```

### Grid background (future)
Subtle grid overlay on dark background. Gives a "digital" feel without being distracting.

### Gradient variations
- Dark navy to black (default)
- Dark with subtle radial glow in center (for challenge cards)
- Dark with faint grid lines (for tech/pattern challenges)

## What the aesthetic should feel like

- Cryptic
- Futuristic
- Clean
- Game-like
- Progress-oriented
- Slightly trippy but not messy

## What the aesthetic should NOT feel like

- Mystical or spiritual
- Medical or clinical
- Scammy or desperate
- Cringe or try-hard
- Pseudo-scientific
- Cluttered or noisy
