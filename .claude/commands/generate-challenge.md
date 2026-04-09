Generate a new challenge seed for the brain-levelup-engine pipeline.

Instructions:
1. Read `data/input/level_prompts.csv` to see existing challenges and find the next available ID
2. Ask the user for challenge type (pattern_recognition, reaction_test, memory_test, logic_challenge, perception_game) and difficulty (easy, medium, hard) — or pick randomly if they say "surprise me"
3. Generate a challenge seed that follows the safety rules in `docs/safety-rules.md`
4. Run the safety filter prompt from `prompts/safety_filter.txt` mentally against the generated content
5. Append the new row to `data/input/level_prompts.csv`
6. Show the user what was added and ask if they want to approve it (move to approved_challenges.csv) or edit it
