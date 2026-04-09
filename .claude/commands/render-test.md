Run a test render to verify the FFmpeg pipeline works.

Instructions:
1. Run `./scripts/validate-assets.sh` first to check system readiness
2. If validation passes, check that test assets exist:
   - `assets/backgrounds/default.png`
   - `assets/audio/test_voiceover.wav` (generate a 5-second tone if missing)
   - `assets/captions/test.srt` (create a simple 3-line SRT if missing)
3. Run the bash render script:
   ```
   ./scripts/render-short.sh \
     --background assets/backgrounds/default.png \
     --audio assets/audio/test_voiceover.wav \
     --subtitles assets/captions/test.srt \
     --output data/output/test-video.mp4 \
     --title "Test Render"
   ```
4. Report the output file size and duration
5. Also test the Python render script with the same inputs to verify both work
