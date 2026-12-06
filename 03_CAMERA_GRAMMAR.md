# Camera grammar: one camera that keeps travelling

From room 1 (`09_MEASURE.md`): in the target style the picture moves in **84 %** of frames and is fully still in only
**1.7 %**. Push-in is the default move (**52 %** of frames), pull-backs reveal (18 %), and there are almost no hard
cuts: the edits are 3-6 frame dissolves at place or time changes. A fast camera move looks like a cut to a naive
detector. Check by eye.

## The rules
1. **One take per place / time.** Inside it, the camera travels between subjects (push-in, pull-back + arc, pan)
   instead of cutting. Average take ~4-5 s, a move every ~2 s, each move 0.6-1.0 s, with the speed peaking at ~40 % of the move.
2. **Land on the word.** A move ends ON the noun or verb it shows: «ظبي» lands on the gazelles, «الطفّاية» on the ashtray.
   Key it ~0.15 s before the word (`lead`), so the move lands with the word, not after the dissolve.
3. **Never hold still.** Between moves the camera creeps (the `push` scale) and drifts (a small arc).
4. **Edits:** a 5-frame dissolve (`edit: 'dissolve'`) at a place or time change, a whip (`WHIPS`) to hide a staging
   jump inside a scene, and ONE hard cut for the punch (the example: «أنكروا»).
5. **Hits:** a kick (`KICKS`: a short shake + zoom) and a 4-frame white flash (`FLASHES`) on impacts.
6. **Framing:** the subject's face never cut, nothing between the camera and the face, the face clear of the caption band
   (y ≈ 70 %), no foreground palm / fence / door leaf filling the frame. Check with the gates AND with your eyes.

## How to write it (`src/videos/<id>/takes.ts`)
`K(seconds, subject, size, az, el, fov, {move, dur, push, arc, bump, ...})`
- **subject:** `'who'` (a character's head box), `'arms:who'` (head + hands, for gestures and held props), `'hand:who'`,
  `'car:0'`, `'pos:x,y,z,r'` (any world point with a radius: a print, the dent, the bed of a truck).
- **size:** ECU, CU, MCU, MS, FS, WS, EWS. The solver places the camera so the subject fills that size.
- **az / el:** the camera's direction from the subject in degrees (az 0 = camera on +z looking −z, az 90 = on +x);
  el > 0 looks down, el < 0 is a low angle (power).
- **fov:** 34-40 normal. A narrow fov (14-16) gives a telephoto close-up from far away, for example through a windshield
  when a close camera would be inside the car.
- **move** (how the camera travels INTO this key): `arc` (orbit, the default), `pullpush` (pull back then push in,
  `bump` = how far), `dolly`, `pan` (aim leads, position lags), `whip`.
- The first key of a take sits on the beat's start (`SHOT_REAL.<beat>`); a take runs until the next take starts.

## The example's shot list
`src/videos/02_tracker/SHOTLIST.md`: 17 beats → 12 takes, 9 dissolves, 1 whip after the hit, 1 hard cut. Measured:
moving 86.9 %, still 2.8 % (the reference: 84 %, 1.7 %).
