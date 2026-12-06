# The studio, room by room

Claude has no taste of its own: its taste is the references you give it and the rules you measure from them. Each
room below is a real step we took on the worked example (قصّاص الأثر), with the numbers it produced.

## Room 1 · المقيّس, the measurer (references → rules)
- Collect 5-10 of the most viewed Shorts in the style (your own downloads, for study only, never shown as footage).
- Run `python code/src/engine/tools/measure.py <folder> <out>`: contact sheets every 0.5 s, cuts (naive and
  motion-checked), % of frames moving, push-in / pull-back share, still frames, warm/cool colour by thirds, caption
  height and size, LUFS. Speech needs the multilingual model for Arabic (`--lang ar`); English references use `--lang en`.
- **The numbers lie until you look.** On one reference our tool counted 20 cuts, then 18 after aligning the frames;
  by eye, 12 were real. On another it counted 10 and there were 0: one camera travelling through the clouds.
  Check every suspicious number on the sheets before it becomes a rule.
- Write the rules down (`09_MEASURE.md` has ours): length, hook end, pace, captions, % moving, light by thirds.

## Room 2 · الفريق, the team (one agent per job)
- One agent per problem: characters, world, light, logic. Each edits only its own files; the main session merges.
- Brief each like a colleague: what to build, which files are theirs, which are off limits, how to test (render
  stills of a preview video and look at them), and what to report (component names, props, sizes, limits).
- The example's team: the cast agent took ~39 min and 435K tokens; the world agent took ~47 min and 590K. Use a lighter model for simple jobs.

## Room 3 · المخرج, the director (a shot list on the words)
- Before any camera code: for every line of the voice, who stands where, which word the camera lands ON, where it
  travels instead of cutting. Edits only at a place or time change (dissolves), one hard cut for the punch.
- The example: 17 beats → 12 takes (9 dissolves, 1 whip, 1 hard cut on «أنكروا»), a move every ~1.8 s.

## Room 4 · المفتّش, the inspector (code checks, then eyes)
- The gates (`06_CHECKS.md`) run on every frame before any render. The example's first run found **290** hard errors
  (camera inside a palm and the farm wall, the tracker standing between the camera and the men, a face behind a gate
  post for 176 frames). After two rounds: 17, then 0.
- **Gates at 0 is not the same as good.** The first preview still had 13 problems no checker can see: a door leaf in
  front of the hero, the camera filming the car body instead of the dent, a white pickup gone lavender in blue light,
  bare feet hidden by the robe. Read every contact sheet of every preview.
- Also compare versions side by side: the first full v2 had no captions (a layering bug), and only the v1|v2 grid made it obvious.

## Room 5 · الحكم, the judge (blind)
- A fresh agent scores two versions labelled only A and B against reference sheets (`08_JUDGE.md`). The example:
  v1 3/10 → v2 6/10, with a ranked fix list per version.
- You decide. Reject complaints about cartoon magic; check the judge's numbers too (it counted fast camera moves
  between 0.5 s tiles as "40 cuts").

## Time savers
- Render on your own PC: `render.bat` / `render.command` (gates → preview or full HD). The example: 540×960 preview ~290 s,
  1080×1920 ~390 s (22 render threads).
- Never delete a version: `versions/v1`, `v2`… each with its mp4 and its video folder.
- Put every improvement into the shared engine (characters, sets, light, camera, checks), not into one video's copy.
