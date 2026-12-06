# Room 1 · the measured rules

Measured with `code/src/engine/tools/measure.py` on the 10 most viewed Shorts of the target style (11M–35M views),
and every suspicious number checked by eye on the contact sheets. Rules, not copies: never reuse their stories,
characters, titles or footage.

## Run it
`python code/src/engine/tools/measure.py <folder of mp4s> <out folder> [--no-speech] [--lang en|ar]`
Each video gets a JSON (cuts naive + aligned, % moving, push-in / pull-back share, still frames, warm/cool by thirds,
brightness, saturation, caption height and size, LUFS, speech) plus contact sheets. A `summary.md` holds the medians.
Needs `pip install opencv-python numpy faster-whisper` and ffmpeg. The first `--lang ar` run downloads the multilingual
speech model.

## Length, voice, pace
| rule | measured (median, range) |
|---|---|
| length | **62 s** (39–65) |
| the voice starts on frame one | 10 of 10 |
| pace | 3.7 words/s in English (3.4–3.8). Arabic words are longer: the example runs 2.25 words/s. Match the feel (no dead air), not the count |
| longest pause | 0.44 s; pauses over 0.4 s: about 1 per video |
| the hook ends at | **3.4 s** (1.7–5.0): one sentence |
| the picture ends after the last word | **0.27 s**: no goodbye, no "subscribe" |
| loudness | **−14.1 LUFS**, true peak about −2 dB |

## Hooks: all 10 are one sentence with no year and no "once upon a time"
A strange action (6 of 10), a paradox (2 of 10), or a conditional promise (2 of 10).

## Captions
On screen in 99.6 % of frames, centred at **70.6 %** of the height, text ~2.1–2.7 % of the height tall, white with
a dark outline, 1–3 words at a time.

## Camera
| rule | measured |
|---|---|
| picture moving | **84 %** of frames (69–92) |
| fully still | **1.7 %** |
| push-in | **52 %** of frames: the default move |
| pull-back | 18 %: reveals |
| hard cuts | 0 in most videos, by eye. The edits are short dissolves at place / time changes |

### The numbers lie until you look
- One reference: the tool said 20 cuts, then 18 after aligning the frames. By eye, 12 were real; the rest were fast camera moves and a smoke effect.
- Another: the tool said 10 cuts. By eye there were **0**: one aerial pull-back through clouds, a push-in on a TV and a pull-back in an explosion.
- Trusting the first number would build a choppy cut-cut-cut Short. The real style is one camera that keeps travelling.

## Colour and light
Warm 0.29 vs cool 0.34 of the saturated pixels (orange against blue). Brightness 0.58, saturation 0.48. The palette
swings between the thirds of the video (see `07_LIGHT.md`).

## The worked example against these rules
| | reference | v1 (one pass, older engine) | v2 (this studio) |
|---|---|---|---|
| picture moving | 84 % | 35.6 % | **86.9 %** |
| fully still | 1.7 % | 19.4 % | **2.8 %** |
| captions centre | 70.6 % | 77.2 % | **69.5 %** |
| cool share by thirds | swings | 0.13 → 0.17 → 0.22 | **0.08 → 0.42 → 0.12** |
| loudness | −14.1 | −13.9 | −14.3 |
