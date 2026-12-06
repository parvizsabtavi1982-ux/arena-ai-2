# Room 4 · checks: with code on every frame, then with your eyes
Code: `code/src/engine/check/` (check_logic.ts, check_framing.ts, gates.ts, probe.ts). `render.bat` / `render.command`
runs the gates before every render.

## Logic (hard gates)
- A person walking into or through another person, a car, a wall, a bench, a fence or a palm (`solids.ts` lists them).
- People, carts or cars off the floor (floating or sunk). People in a car or riding in a pickup bed are marked `inCar`.

## Framing (hard gates)
- The subject's face cut by the frame edge (unless the key is marked `ecu`).
- The camera inside geometry (a wall, a palm, a car, under the floor) or less than 0.5 m from a head in view.
- The subject hidden behind the set or a person for ≥ 5 frames, or a foreground person covering it.
## Framing (warnings)
- Subject off-centre, too small or too big, feet cut, no headroom, face under the caption.

## Debugging a frame
`npx tsx --tsconfig src/videos/<id>/tsconfig.json src/engine/check/probe.ts 28.13,28.5` prints the camera, its key,
and every person's position, act and head point at those seconds.
A real bug it found in the example: the staging switched beats on voice seconds while the camera switched on frames,
so for one frame the men stood in the old place and the camera swung toward them. Switch beats on `shotAt(f).name`.

## Then LOOK (the gates can't see these)
Read every contact sheet of the preview (`sheet.py`, one tile per second, exact frames). The example's first preview
passed every gate and still had 13 problems:
- a door leaf in front of the hero;
- the camera filming the car body instead of the dent;
- a white pickup gone lavender in blue light;
- bare feet hidden by the robe;
- a close-up landing after the dissolve;
- a palm filling the foreground.

## Rule
No render while a hard gate fails. A waiver only with a written reason the user accepted.
The example: 290 hard errors on the first run, then 17, then 0, then 13 by eye, then 5, then 1, then 0.
