# Agent team: copy-paste briefs

Run them in parallel. Each agent edits ONLY its own files; the main session merges. Start each with "Answer in English only."

## Research round (read-only, lighter model)
> Spawn 4 agents in parallel with a lighter model. One reads references/04_SHAPE_GUIDE.md, one reads
> 03_CAMERA_GRAMMAR.md, one reads 02_STORY_FORMULA.md, and one reads 09_MEASURE.md. Each returns the 3 most important
> rules for THIS video, one line each. Then show all 12 in one table.

## Build round (one job each)
- **Cast agent.** "Add these characters to code/src/engine/chars/charparts.ts (LOOKS, SHAPES, the Who type), in the same style
  (white egg heads, wedge brows, stick limbs with joints, ball hands, variable ink #241726; the costume is the identity).
  New acts go in rig.tsx only if needed. Make a review video in src/videos/9x_cast_lineup, render stills, look at them,
  iterate until each character reads at phone size. Report the ids, the acts, and any rig limits."
- **World agent.** "Build these sets and props as a kit in code/src/engine/kits/<name>/ (low-poly 3D, flat toon, procedural
  textures in look/draw.ts (ADD functions only), ink outlines, the hero object the most detailed). Every set takes a
  `position` prop; export its solids with the same offset. Make a review video in src/videos/9x_set_preview, render
  stills, look. Report component names, props, sizes, where people stand."
- **Logic agent.** "List every frame where a person walks through a person, a wall or a car, a hand misses what it holds, or
  something floats or sinks. Fix stage.ts only. Run the gates."

## Director (strongest model), room 3
> Read the script, timeline.ts and 03_CAMERA_GRAMMAR.md. Write SHOTLIST.md. For every line, give who stands where, the camera
> size and angle, the word the camera lands ON, and where it travels instead of cutting. Dissolves go only at place / time
> changes, with one hard cut for the punch. Then implement it in takes.ts and run the gates.

## Judge (every round), room 5
See `08_JUDGE.md`: blind A/B, reference sheets, scores and ranked fixes. Then YOU decide what to fix. Cartoon magic is allowed.
