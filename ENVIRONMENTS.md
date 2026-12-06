# Environment & prop bank
Code: `code/src/engine/kits/`. All sets are low-poly 3D with flat toon materials, procedural canvas textures
(`code/src/engine/look/draw.ts`) and dark ink outlines. Every desert-kit set takes a `position` (origin offset); its
solids functions take the same offset, so several places can live far apart in one video.

## 1 · Desert kit (`kits/desert/`, from the worked example; layout numbers in `desertData.ts`)
- `Desert`: rolling dunes, sand ripples, stones, shrubs, acacias, an optional fence line, a starry night sky + moon
  (`sky={false}` to use the time-of-day `SkyDome` instead). Keep people inside the `flat` zones (y = 0).
- `TyreTracks` (two tread bands along a path, gauge 1.54, `glow`), `Prints` (shoe / bare footprints, per-print `glow`),
  `walkPrints(path, 'shoe' | 'bare')` makes alternating L/R prints along a walk.
- `FarmGate`: a 4.8 m gate opening at local (0,0,0) (outside +z, farm −z), posts at x ±2.8, a 2.4 m wall, a guard booth
  with an Arabic sign «الحراسة», palms, a gazelle pen (x 5–13.5, z −14…−7) with grazing spots `GATE.gazelles`. `open` 0..1, `lamps`.
- `StationRoom`: inside x ±3.2, z ±2.6, 3 m high. Bench (3 men sit at x −1.6 / −0.6 / 0.4, z −2.2, or stand at z −1.65),
  desk + lamp + officer spot, ceiling fan, notice board, a window on the night, the sign «مركز الشرطة», a door in the left wall.
- `StationYard`: the station building (x −8…8, z −8…0) with its sign, a canopy, a floodlight pole, parking bays (the pickup's bay at 5.5, 0, 4.9).
- `Pickup`: a generic white single-cab pickup, 4.52 × 1.72 × 1.73 m, CarP convention (front = local +x, driver on the left).
  Options: `dent`, `bloodStains`, `tailgate`, `headlights`/`beams`/`lightCast`, `butts` in the dash ashtray, `dust`, wheel `spin`.
  Points: bed centre (−1.44, 0.62, 0), dent (2.22, 0.56, ±0.48), ashtray (0.74, 0.98, 0.02), door spots (−0.15, 0, ∓1.4).
- `Gazelle`: a 2D cut-out in the cast's style (`run`, `graze`, `fallen`, faces left/right, tinted with `setGazelleTint`).
- Props: `SodaCan` (generic red, standing / lying), `CigaretteButt` (`lit`, `len`), `Ashtray` (round or dash), `Phone`
  (glowing screen, `ringing`), `Torch` (beam), `JerryCan` (sittable), `Stone` (sittable).

## 2 · The studio kit (`kits/studio/`, from tutorial 04; layout numbers in `studioData.ts`)
- `Studio` {signOn, count, pulled, marks, tvA, tvB, cards, vals}: a corridor (x 0..57, walk line z 1.5) with the neon
  sign «سوّيها ستوديو» in the lobby and five dollhouse rooms opening off it at x 11 / 21 / 31 / 41 / 51:
  المقيّس (light desk + film strip, a stats board, contact sheets), الفريق (drawing desk, workbench with a toy pickup,
  lighting desk), المخرج (storyboard wall, director's chair, dolly camera), المفتّش (marked filmstrip, a digital
  counter `count`, a tape archive with `pulled`), الحكم (raised bench, score paddles `cards`, screens «أ» «ب»).
- Work spots per room in `STUDIO.rooms[k].spots`, framing boxes in `studioProps()` (`prop:<room>`, `prop:<room>Hero`,
  `prop:sign`), solids in `studioSolids()`.
- Hand props: `Megaphone`, `Magnifier`, `Tape` {label}, `ScoreCard` {value}, `Clipboard`, `Pencil`, `Hammer`.
- The worked example: `src/videos/10_studio` (a 16:9 video, 5.5 min, on a tutorial's narration).

## 3 · Corner grocery, 1930s (`kits/grocery/store.tsx`)
Striped wallpaper, shelves of labelled goods, a checkerboard floor, counter and register, a shop front with awning and
sign. Props: a shopping cart (`Cart`), baskets, coins, a light bulb, a workshop pegboard.

## 4 · 1930s downtown street (`kits/downtown/`)
A block of 28 shop fronts with signs, lanes, sidewalks, lamp posts, a street clock, cars (`Car`), parking meters.

## Palette
| use | colours |
|---|---|
| ink (all outlines) | `#241726` |
| faces | `#fdf9f6` |
| warm oranges / reds | `#d0532f` `#c8432a` `#b2391f` `#f2992a` `#f2b234` |
| teals / blues | `#2f6f73` `#3f9a8c` `#3f8a86` `#2a5f9a` `#5b7fb5` `#3d4a66` |
| creams / sand | `#f4ead6` `#f2e3c0` `#e8d8b0` `#d9a06c` `#c9a983` |
| browns / wood | `#7a3b22` `#8a5a32` `#6b5240` `#4a2418` |
Rule: orange against teal/blue; medium brightness; never crushed blacks; the story's hero object is the most detailed
and brightest thing in its shot. The light per time of day is in `references/07_LIGHT.md`.
