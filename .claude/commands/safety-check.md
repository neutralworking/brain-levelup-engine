Run a safety check on challenge content.

Instructions:
1. Read `docs/safety-rules.md` to load the full banned claims and phrasing list
2. Ask the user for the content to check (script text, hook, or full challenge)
3. Evaluate the content against every rule in the safety doc:
   - Check for banned claims (medical, neurological, IQ, healing, etc.)
   - Check for banned phrases ("train your brain", "boost intelligence", etc.)
   - Check for unsafe framing (therapy, training, diagnosis)
   - Check edge cases (level up usage, statistics claims, difficulty framing)
4. Report verdict: SAFE, NEEDS_REVIEW, or REJECT
5. If not safe, explain exactly which rules were violated and suggest safe alternatives
