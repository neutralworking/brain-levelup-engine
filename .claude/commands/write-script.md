Write a complete video script for a challenge.

Instructions:
1. Read `data/input/approved_challenges.csv` or ask the user which challenge to script
2. Read the prompt templates from `prompts/hook_generator.txt` and `prompts/challenge_script.txt`
3. Generate a complete script following the structure: Hook → Challenge → Countdown Cue → Reveal → CTA
4. Run the safety filter from `prompts/safety_filter.txt` on the output
5. Generate metadata using the pattern from `prompts/metadata.txt`
6. Generate comment seeds using `prompts/comment_seed.txt`
7. Present the full output to the user in a clear format
8. If approved, offer to save it as a JSON file in `data/output/`

Constraints from `docs/safety-rules.md`:
- No medical, neurological, or IQ claims
- No banned phrases
- Frame as challenge/puzzle/test/level only
- Total script: 25-60 words for 10-25 second videos
