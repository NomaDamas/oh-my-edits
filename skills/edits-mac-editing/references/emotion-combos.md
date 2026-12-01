# Emotion combos: text animation + video effect + sound effect

Short-form reels often pair a text animation, a video effect, and a sound effect on one emotional beat (excited, embarrassed, emphasis, inner scream, burst of laughter). This table says which Edits catalog items to use for each beat.

Verified in Edits 457.0.0 on macOS: one test project with five beats on a 15 s 9:16 clip. Each beat was exported, the frames were extracted with ffmpeg, and the audio level per 0.5 s window was measured. Every id below was applied by the tool call shown and appeared in the export. Items marked "unverified" were seen in a catalog but never applied.

## Verified table

| Beat | Text animation (`setTextAnimation`) | Video effect (`applyEffect`) | Sound effect (`addSoundEffect`, title and id) |
|---|---|---|---|
| Excited (sparkle) | `fligFlickerWord` (Flicker) | `video_sparkle` (Sparkle) | "Sparkle", `1510313150012788`, 3.6 s |
| Embarrassed (wobbly) | `fligWavy` (Wave) | `video_wavy` (Sway) | "Boing (cartoon) 2", `25580621711564807`, 1.2 s |
| Emphasis | `fligZoomBox` (Zoom) | `video_zoom_in` (Zoom) | "Finger snap", `28456078640672403`, 1.0 s |
| Inner scream | `fligWiggle` (Wiggle) | `video_shake` (Shake) | "Impact (horn)", `1377940726888727`, 2.2 s |
| Burst of laughter | `fligDriftUp` (Drift Up) on a "ㅋㅋㅋ" text | `video_drift_up` (Drift up) | "Laugh (crowd)", `1854873468796163`, 3.8 s (trim it, see "Sound effects" in `pitfalls.md`) |

What each looked like in the exported frames:

- `fligFlickerWord`: the words fade in one after another. `video_sparkle` draws white sparkles over the clip.
- `fligWavy`: the letters wobble up and down. `video_wavy` tilts and sways the whole picture.
- `fligZoomBox`: the text starts small and grows to full size in about 0.5 s. `video_zoom_in` pushes the picture in.
- `fligWiggle`: the letters jitter. `video_shake` shakes the picture.
- `fligDriftUp`: the text fades in while it rises. `video_drift_up` moves the picture (checked only as a change between frames).

The sound ids come from the server catalog and could change. Treat the id as a hint, search the title again with `searchSoundEffects`, and pass the exact title if the id fails.

Other catalog items that fit the same beats but were not applied (unverified): text `fligTwitchy`, `fligEmphasize`, `fligLoud`, `fligFloatWord`; video `video_bling`, `video_bulge`, `video_super_shake`; text preset "POOL PARTY"; sound "Awkward (anime)" (`1464601841532561`), "Dun dun dun" (`774668471954094`), "Giggle (cartoon)" (`1314513326927182`).

## How `addSoundEffect` works

Edits has a searchable server sound-effects catalog. It takes no file.

1. `searchSoundEffects` with `query` (one plain word works best) or `category` (`comedy`, `reactions`, `alerts`, `musical`, `transitions`, `cinematic`, and others). It returns up to 20 rows with `id`, `title`, `durationSeconds`.
2. `seek` to the time the sound should start.
3. `addSoundEffect` with `effect` set to the `id`, the `audioAssetId`, or the exact title. The sound starts at the playhead. The answer gives the element `id`, `trackId`, and `duration`.

`getCapabilities` does not list sounds as a catalog kind. `searchSoundEffects` is the only way to browse them. The editor tool list has `searchSoundEffects`, `listSoundEffects`, `previewSoundEffect`, `replaceSoundEffect`, `deleteSoundEffect`, and `splitSoundEffect`, and it shows them only on the editor screen.

## Procedure

1. Read first: `state`, `tracks`, `elements`.
2. Give each beat its own main-clip piece, because `applyEffect` applies to a whole clip. Split the clip with `splitAt` (`id` of the clip, `times` list in seconds) and read the new piece ids from `pieces`.
3. For each beat, with `t` the beat start in seconds:
    1. `addText` with `text`, `atSeconds: t`, `duration`.
    2. `setTextFont` (for Korean, `AppleSDGothicNeo-Bold`), `setTextStyle` (`size` 40, `bold`), `setTextPosition` (`x` 0.5, `y` 0.5). The default font is HelveticaNeue at 24 pt, small for a reel.
    3. `setTextAnimation` with the text `id` and `animation`.
    4. `applyEffect` with the clip-piece `id` and `effect`.
    5. `seek` to `t`, then `addSoundEffect`.
4. Read back with `elements` (start times) and `getElement` (`animation` on the text). Trim any sound that runs past the end of the timeline with `trim` (`side` right, `deltaSeconds` the overrun).
5. Export under `~/Movies` and measure: ffprobe for duration, per-window audio level for sound starts, extracted frames for text and effects.

Timing rule: start the sound at the text element's start time, which is the first frame of its animation. In the test, the audio level jumped in the window that began at each text start (0.5 s, 3.5 s, 6.5 s, 9.5 s, 12.5 s), and the text was still invisible on that first frame and fully visible about 0.5 s later. The sound therefore leads the readable text slightly, which suits a hit or a pop. For a slower animation such as `fligFlickerWord`, start the sound 0.1 to 0.2 s later if it should land on the first visible word (unverified offset).

## Not available in Edits

- No sparkle text animation. Sparkle exists only as the video effect `video_sparkle` (and `video_bling`), which acts on the clip, not on the text.
- No distortion or squash text animation. The closest are `fligWavy` for text and `video_wavy`, `video_bulge`, `video_stretch` for the picture.
- No sound-effect catalog in `getCapabilities`, no emotion tags, and no combo preset. The pairing above is a hand-made choice.
- No exact match for "Pyong" or "heavy brass hit": `searchSoundEffects` returned nothing relevant for those words. "Boing (cartoon) 2" and "Impact (horn)" are the nearest sounds found.
- `applyEffect` takes a clip id and no time range, so an effect covers its whole clip. Split the clip first to limit it.
