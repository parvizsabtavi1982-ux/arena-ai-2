# Light that follows the story

Measured on the reference Shorts: warm and cool trade places between the thirds of a video. Storm Oil goes warm 0.40,
then cool 0.63 in the middle (the storm at night), then warm 0.32. A flat light all the way through reads as a slideshow.

## How it works (`code/src/engine/look/look.ts`, `sky.tsx`, `render/Video.tsx`)
- `LOOK_PRESETS[tod]` is a whole light rig per time of day. It holds the key light (sun or moon) colour, strength and
  direction, the sky and ground fill, the ambient light, the background, the vignette, a **tint** for the flat
  character and animal cards (unlit, so they must be tinted to sit in the light) and a **practical** level (how
  strongly lamps and headlights glow).
- Presets: `day`, `golden`, `dusk`, `night`, `blue` (the cold one, used for a flashback or a threat), `dawn`, `indoor`, `workshop`.
- A video's `look.ts` lists the light story: `TOD = [[seconds, preset, blend?], ...]`. `blend` = seconds to fade from
  the previous preset (default 0.6); `0` = switch on the edit (use it when the camera changes place).
- `SkyDome` paints a gradient sky per preset; sets with their own night sky (the desert's stars) use that at night.

## The example's light story (`02_tracker/look.ts`)
| from | preset | why |
|---|---|---|
| 0 s hook | indoor | the station room, a warm desk lamp |
| 5.3 s | dusk | the farm, the tracker reads the sand |
| 17.3 s | blue | the theft, told as a flashback at night |
| 32.4 s | dusk | back to now: the cans in the sand |
| 37.5 s (2.2 s fade) | night | «اتصال»: the sun goes down during the call |
| 45.1 s | indoor | the room, warm again |
| 53.4 s (0.5 s fade) | blue | «أكبر من ظبي؟»: the threat turns the room cold |
| 54.5 s (0.8 s fade) | indoor | «واعترفوا»: warm again |
| 56.5 s | dawn | the sand at dawn: «والرمل ما ينسى» |

Measured result: cool share by thirds went from 0.13 → 0.17 → 0.22 (v1, flat) to 0.08 → 0.42 → 0.12 (v2).

## Rules
- Keep whites white. The first blue preset turned the white pickup lavender, so it was desaturated a step.
- Practical lights (lamps, headlights, the floodlight) live in the video's `set.tsx`, scaled by the preset's `practical`.
- The hero object is the brightest, most detailed thing in its shot.
- Ink `#241726` on everything; orange against teal/blue; medium brightness, never crushed blacks.
