# Safety Rules

## Purpose

This document defines what content is banned, what phrasing is dangerous, and how to frame challenges safely. The safety filter prompt (`prompts/safety_filter.txt`) enforces these rules automatically, but human reviewers must also check against this list.

## Core rule

**This is a challenge/engagement channel, not a health or science channel.**

Everything must be framed as a game, puzzle, test, or level. Never as therapy, training, enhancement, or diagnosis.

## Banned claims

Never produce content that implies or states:

| Banned claim | Why it's banned |
|-------------|----------------|
| Increases IQ | Pseudoscience, misleading |
| Improves brain function | Medical claim |
| Enhances neurological performance | Medical claim |
| Heals or treats any condition | Medical claim |
| Diagnoses any condition | Medical claim |
| Upgrades your brain | Literal enhancement claim |
| Makes you smarter | Unverifiable performance claim |
| Rewires your neural pathways | Pseudo-neuroscience |
| Unlocks hidden potential | Deceptive self-help claim |
| Backed by science / studies show | False authority for entertainment content |
| Only high-IQ people can solve this | IQ-gating claim |
| This test reveals your intelligence | Diagnosis framing |
| Neuroplasticity hack | Medical buzzword misuse |

## Banned phrasing

These exact phrases or close variants must never appear in scripts, metadata, or comments:

- "train your brain"
- "boost your intelligence"
- "cognitive enhancement"
- "neural upgrade"
- "brain hack"
- "scientifically proven"
- "studies show"
- "research confirms"
- "neurological benefit"
- "mental health improvement"
- "therapy"
- "treatment"
- "diagnosis"
- "IQ test"
- "intelligence level"
- "become smarter"
- "unlock your potential"
- "rewire your brain"
- "biohack"
- "nootropic"

## Safe alternatives

Instead of banned framing, use these safe alternatives:

| Instead of | Use |
|-----------|-----|
| "Train your brain" | "Test yourself" |
| "Boost your intelligence" | "Try this challenge" |
| "IQ test" | "Pattern challenge" |
| "Only smart people can solve this" | "Most people miss this" |
| "This improves your brain" | "Can you beat this level?" |
| "Scientifically proven" | (Don't make authority claims at all) |
| "Neural upgrade" | "Level up" (as game metaphor only) |
| "Cognitive training" | "Perception game" |
| "Brain exercise" | "Quick challenge" |
| "Mental workout" | "Speed test" |

## Safe framing examples

These are acceptable ways to frame content:

- "Can you spot the odd one out in under 5 seconds?"
- "Most people get this wrong on the first try."
- "Level 12: Find the pattern."
- "Only 3% of people solve this in under 10 seconds."
- "How fast can you find it?"
- "This sequence breaks most people."
- "Try this before the timer runs out."

## Unsafe framing examples

These would be flagged by the safety filter:

- "This puzzle will make you smarter." (enhancement claim)
- "Train your brain with this daily exercise." (medical framing)
- "Science says solving puzzles increases IQ." (false authority + IQ claim)
- "This is basically a cognitive upgrade." (enhancement claim)
- "Only geniuses can solve this." (IQ-gating)

## Edge cases

### "Level up" usage
- **OK:** "Level up" as a game progression metaphor ("Welcome to Level 5")
- **NOT OK:** "Level up your brain" (implies enhancement)

### Statistics claims
- **OK:** "Most people miss this" (vague, engagement-driven)
- **OK:** "Only X% get it right" (presented as challenge framing)
- **NOT OK:** "Studies show that X% of people..." (false authority)

### Difficulty framing
- **OK:** "This is the hardest level yet"
- **OK:** "Can you beat the average?"
- **NOT OK:** "Only high-IQ individuals can solve this"

## Enforcement

1. The safety filter prompt runs on every script before TTS/render
2. Scripts flagged as `needs_review` or `reject` stop the pipeline
3. Human reviewers check against this document during manual review
4. When in doubt, reject and rephrase
