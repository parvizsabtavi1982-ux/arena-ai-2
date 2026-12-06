# Room 5 · the blind judge

## Prepare (one folder)
- `A-sheet01..05.jpg`, `B-sheet01..05.jpg`: contact sheets of two versions (`measure.py` or `sheet.py`, one tile every
  0.5 s). Name them A and B only. Decide which is which yourself and don't put the version number in the file name.
- 2-3 reference Shorts' sheets (`<id>-sheet01.jpg`...), `rules.md` (room 1), `script.txt` (with a one-paragraph
  summary in English if the narration is Arabic).

## The prompt (spawn one fresh agent; it must not know which version is newer)
> Answer in English only. You are the JUDGE for an animated YouTube Short. Two versions, A and B, must be scored
> against the reference channel's style. You do not know which is newer; judge each on its own merits. Everything is
> in <folder>: rules.md (the style measured as numbers), the reference sheets, A-sheet01..05 and B-sheet01..05 (one
> tile every 0.5 s), script.txt. Look at every tile. Score each version 1-10 with ONE concrete reason (with timestamps)
> for: characters, world, light (does it follow the story), camera (moving, travelling instead of cutting, framing),
> story logic (does each beat show what the narration says; can a viewer follow it with the sound off), captions,
> overall. Cartoon magic is allowed: do not complain about it. Compare against the references, not against each
> other. Return a table (category | A | reason | B | reason), then the 5 most important fixes for each version,
> ranked, one line each with a timestamp. Under 450 words.

## Then you decide
- The example: v1 3/10, v2 6/10 (characters 4 → 7, light 4 → 7, story logic 3 → 8, captions 5 → 8).
- Check its numbers too. It counted fast camera moves between 0.5 s tiles as "about 40 cuts", the same trap room 1 warns about.
- Fix only what a viewer would notice. Re-run the judge on the next pair (vN vs vN+1), with fresh labels each time.
