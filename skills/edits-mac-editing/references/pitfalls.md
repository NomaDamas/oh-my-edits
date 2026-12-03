# Observed behavior of the Edits Mac MCP

Edits 457.0.0 on macOS. Each item was seen in a real project and checked by reading the element back or by comparing exports.

## Tracks and placement

- New text and shapes go to any free track, not to the top. Fix the stacking with `moveToLayer`.
- `addMediaPanelItemsToTimeline` keeps only one item when the same media alias appears twice in one call. Add the second use in a separate call.
- `addOverlay` places a photo for 3 s by default, on a new track each time.
- A transparent 1440x2560 PNG added with x 0.5, y 0.5, and scale 1 covers a 9:16 canvas 1:1. Use this to add pre-rendered text, for example captions with shadows.
- Placing a clip at the end of a track fails with "occupied" when its start equals the previous clip's end. Start it 0.001 s later.
- Deleting a main clip also deletes the overlays and library sound effects that sit in its time span. Read `elements` after the delete and add back what should stay.
- An audio or overlay track that becomes empty is removed. A later call with its old `trackId` fails with "track not found". Add without `trackId` to get a new track.
- `addMediaPanelItemsToTimeline` floors an audio item's length to whole frames (a 14.3999 s wav became 14.3667 s).

## Text

- `trim` on the right edge of a text element sets a wrong length. A 0.533 s caption trimmed by -2.633 became 24.133 s and pushed other captions to other tracks. Move text with `move` and read it back with `getElement`. Photo overlays trim correctly.
- `setEmphasis` with `backgroundPill` (color `#RRGGBBAA`) draws a dark pill behind a caption without a separate shape.
- `setTextFont` picks up a font that was just installed in `~/Library/Fonts` without restarting the app. Pass its PostScript name (for example `BMHANNA11yrsold`, `Pretendard-Bold`, `GmarketSansBold`): it renders that font, Korean included, even though `listFonts` does not list it. The built-in Edits fonts drew Korean in the system gothic.

## Audio

- Mono sources play at full level on both channels. A mono file measured alone reads about 3 LU below what it adds to the stereo mix, so compute loudness gain on the stereo equivalent.
- The export has no limiter. True peaks can go above 0 dBTP, and a loudly mastered song peaks about 1.2 dB higher in the AAC export than in the input.
- `setDucking` (`any`, 0.5) on a wav added with `addMediaPanelItemsToTimeline` did not duck: two exports with and without it were the same. Bake volume ramps into the audio file and add it as one clip.
- `replaceAudio` accepts only songs from the music library and rejects imported wav files.
- `addSoundEffect` places the sound at the playhead. It goes on any audio track that has room there, which can be the voiceover track, or on a new track. Check its track with `elements` and move it if needed.
- After `splitAt` on an audio clip, deleting the middle piece does not move the later piece.
- `listTTSVoices` returned 27 voices, all English. There is no Korean text-to-speech in Edits, so make Korean narration outside and add it as a file.
- To add an audio file, `importToMediaPanel` with `path`, then `addMediaPanelItemsToTimeline` with `aliasIds` and `startTime`. (`emotion-combos.md` names `importToMediaBin` for the same step: use whichever name the tool list shows.) `slipClip` (`id`, `deltaSeconds`) moves only the source in-point: the clip keeps its place and length on the timeline.

## Sound effects and animated text

- `addSoundEffect` takes a catalog id or exact title from `searchSoundEffects`, not a file (a local wav goes in through `importToMediaBin` and `addMediaPanelItemsToTimeline` with `startTime`, see `emotion-combos.md`). It adds the sound at the playhead (`seek` first). Sounds that overlap in time go on separate audio tracks. The answer carries `licensed: false` for every sound tried. What that flag means was not checked.
- `searchSoundEffects` matches words in sound titles ("sparkle", "finger snap", "wind chime", "laugh", "scream"). A query with no title match returns `relevant: false` and no rows ("heavy brass", "laugh track", "pyong", "zoom", "emphasis"), and a loose match can return unrelated rows ("drum hit" returned two boings). A Korean word ("웃음") returned laugh sounds. A text query returned at most 10 rows and a `category` browse 20. Try a simpler word or browse a `category`.
- A sound that runs past the end of the timeline lengthens the project. A 3.8 s "Laugh (crowd)" added at 12.5 s on a 15 s project made the project 16.27 s, and the first export was 16.27 s long instead of 15 s (the tail content was not inspected). `trim` with `side: right` on the sound element shortens it and the project returns to 15 s. Right-trim worked on audio, unlike on text.
- `applyEffect` applies to one video clip element, so an effect covers the whole clip. Split the clip with `splitAt` (`id`, `times`) to give each beat its own effect.
- `fligFlickerWord`, `fligZoomBox`, and `fligDriftUp` start invisible: nothing shows on the first frame at the element start, and the text was readable by 0.5 to 1 s. `fligWavy` and `fligWiggle` already show the text on the first frame.
- `addText` creates 24 pt HelveticaNeue text. Korean falls back to a system font. Set `setTextFont` (`AppleSDGothicNeo-Bold` resolved) and `setTextStyle` size. A 40 pt "민망해서 얼굴 빨개짐" wrapped to two lines, so keep reel captions short or set `boxWidth` in `setTextStyle`.

## Inspection and export

- `captureFrame` returns colors that look washed out. Exported colors are correct.
- A 9:16 project exports as 1440x2560 HEVC at 30 fps with the default settings. With `setFrameRate` 60, a 60 fps project exported 1440x2560 at 60 fps.
- `seek` fails with "playhead did not reach <t>s" while a clip is selected or the mask tool is still presented. Call `clearSelection` and `dismissTool` first, and retry in a loop when it still fails.
- `jobStatus` takes `id`, not `jobId`.
- `setExportSettings` HDR (HLG, 10-bit) resets to SDR (8-bit bt709) after `closeProject` and `openProject`. Set it again right before each export and check the file with `ffprobe`.
- `importLUT` color differs from ffmpeg `lut3d` on HLG footage (bluer, darker). See "Apply a LUT" in `SKILL.md`.
- `export` returns before the file is complete. Poll `exportStatus` until it reports completion before reading the file.
- `state.projectName` showed "test" for a project with another name. `state.projectTitle` was correct.
- Seen in one Claude Code session: after `newProject` the server listed the editor tools (`tools/list` showed 277), but the client's tool search never surfaced them (`addSoundEffect`, `setTextAnimation`, and others). The calls worked when sent straight to the MCP endpoint. If editor tools are missing after the screen changes, reconnect the MCP server or start a new session.
- The tool list follows the screen. `duplicateProject`, `duplicateViaMcomp`, `exportMcomp`, and `importMcomp` appear only on the home screen.
- `exactElementValues` and `getTransformKeyframes` return the stored keyframe times and values, including floored times.

## Speed and keyframes

- `setSpeed` on a main clip ripples: later main clips move. Read `elements` after each speed change.
- On a speed-changed clip, `setTransformKeyframes` takes timeline seconds from the clip start, but `setKeyframeEasing` takes `sourceInPoint` plus that time. See "Set keyframe times exactly" in `SKILL.md`.
- `setKeyframeEasing` preset 3 is ease-in-out.
