Show the current status of the brain-levelup-engine pipeline.

Instructions:
1. Read `data/input/level_prompts.csv` and count challenges by status (pending, approved, rejected, rendered, published)
2. Read `data/input/approved_challenges.csv` and count approved challenges
3. Read `data/output/generated_videos.csv` and count videos by status
4. Read `data/logs/pipeline_log.csv` and summarize recent pipeline runs (last 10 entries)
5. Run `./scripts/validate-assets.sh` to check system readiness
6. Report a summary table showing:
   - Total challenge seeds
   - Approved / pending / rejected counts
   - Videos generated / published
   - System readiness status
   - Any errors in recent pipeline logs
