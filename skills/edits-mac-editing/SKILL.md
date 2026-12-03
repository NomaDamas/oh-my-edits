---
name: edits-mac-editing
description: Build or change a video in the Edits Mac app through its MCP server - place text, shapes, images and audio, animate them with keyframes and masks, set loudness, and verify by exporting. Use when the user asks the agent to edit a project in Edits on the Mac or to recreate a layout from another editor in Edits. Run edits-setup first if the `edits` MCP server is missing.
---

# Edit in the Edits Mac app

Everything here was observed in Edits 457.0.0 on macOS. Re-check a behavior before relying on it in another version.

Before you start, the `edits` MCP server must answer `state` (see `edits-setup`). Also read "Known behavior" in `skills/edits-setup/SKILL.md`: media paths must be under `~/Movies`, and every edit needs a read-back.

## Workflow

1. **Read first.** Call `state`, `tracks`, and `elements` before any edit. `state.projectName` can show a wrong name (seen: "test"), so read `state.projectTitle` and confirm the open project by its elements. The tool list follows the screen: project tools such as `duplicateProject` appear only on the home screen, after `closeProject`.
2. **Settle color before cutting camera footage.** Probe each source with `ffprobe -show_streams`: `color_transfer` `arib-std-b67` is HLG and `bt709` is SDR. Log footage (for example Apple Log) is not reliably told apart by tags, so ask which camera app recorded it. Pick the LUT for that source from the user's camera notes, or ask, and decide HDR or SDR export at the same time. Fixing color after the cuts costs a second export and a second review. See "Apply a LUT" below.
3. **Keep the window still.** Keyframe, mask, and selection tools act at the playhead. Ask the user not to click or play in the Edits window while the agent edits, because a click moves the playhead and keyframes land at the wrong time.
4. **One edit, one read-back.** After each edit, read the element again with `getElement`, `elements`, `getTransformKeyframes`, or `exactElementValues`.
5. **Fix layer order.** New text and shapes go to any free track. After adding them, check the order and correct it with `moveToLayer`.
6. **Verify on an export.** Set the export settings right before each export, because an HDR setting resets to SDR after the project is reopened. Export under `~/Movies`, then poll `exportStatus` until it reports completion, because `export` returns before the file is written. Then measure the file (for example ffmpeg `ssim`, `psnr`, `ebur128`). `captureFrame` shows washed-out colors, so do not judge color from it.

## Units

- Positions are fractions of the canvas, 0 to 1, with the origin at the top left.
- `setTextPosition` places the center of the text.
- On a 9:16 canvas, a text size in pt equals the text's pixel size at 1080x1920 divided by 3. Glyph bounds matched another renderer within 1 px at that size.
- The timeline runs at 30 fps by default. A 60 fps project also works: `setFrameRate` 60, then an export at 1440x2560 60 fps. `slipClip` and `addMediaPanelItemsToTimeline` snap source times and lengths to frames.
- `setVolume` is linear gain: 1 is 0 dB, 10 is +20 dB.

## Recipes

### Work on a copy

Keep the user's project untouched and edit a copy:

1. `saveProject` in the editor. Without it, the home screen showed a stale length for the project.
2. `closeProject`, then `duplicateProject` on the home screen. The copy is named "<name> copy". Change it with `renameProject`.
3. `openProject` the copy and confirm it by `state.projectTitle`.

The copy points at the same media files as the original and keeps the same element ids. Never overwrite a media file the copy uses, because the original changes too. Write new media under a new file name. `copy` and `paste` clipboards are per project, so they cannot move elements between projects.

### Swap in a pre-rendered clip

When an effect is easier to render outside Edits (a counter, a rewind, a composite), render it as a video with the same length and frame rate as the clip it replaces, then call `replaceElementMedia` on that clip. A same-length source keeps the element id, start time, and transform, so overlays and sounds around it stay in sync.

- A shorter source shortens the main clip and pulls every later main clip left, together with the overlays and library sound effects attached to them. The voiceover and music tracks stay where they were, so they fall out of sync. Re-check every audio start after a length change.
- `replaceElementMedia` rejects a file that is already in the media bin ("no alias"). Use a new file name, or add the existing item with `addMediaPanelItemsToTimeline` instead.

### Pick up the user's edits

The user may edit the same project in the app between agent turns. Before the next edit:

1. Read `elements` and compare it with the last list the agent saw. Look for new, removed, and moved elements.
2. Map clips to files with `mediaBin` (`includeReferenced: true`): it lists each alias with its file name.
3. A changed `sourceDuration` in `getElement` shows that the user replaced the media of a clip.

Keep the user's changes. Do not restore an element the user deleted.

### Apply a LUT

`importLUT` loads a `.cube` file and applies it to the selected clip. On HLG iPhone footage, the export was bluer and darker than the same `.cube` applied with ffmpeg `lut3d` to the HLG signal (red mean 120 vs 166, luma median 168 vs 210 on the same frame). A possible cause (unverified): Edits applies the LUT after its own HDR conversion, so a LUT built for the camera signal does not get that signal.

- When the color must match the LUT, bake it outside Edits: run ffmpeg `lut3d` on the source, write a new file under `~/Movies`, and put it in with `replaceElementMedia`. A source with the same length keeps the cuts.
- When `importLUT` is enough, compare one exported frame with an ffmpeg reference before telling the user the color is done.

### Animate a shape

`addShape` draws the shape on a transparent image the size of the whole canvas. Transform keyframes move and scale that whole image, so a shape away from the center drifts twice as far and shrinks toward the canvas center. Choose one:

- Draw the shape at the canvas center and move it with transform keyframes.
- Keep the shape still and animate a mask on it.

### Animate a mask

`setMask` sets the starting mask, but it does not write keyframe values. To key a mask:

1. `setMask` with the starting shape.
2. `clearSelection` and `dismissTool`, then `seek` to the keyframe time. `seek` fails with "playhead did not reach" while a clip is selected or a tool is open, so retry after both calls.
3. `selectById` the element and `selectTool` with `tool: "mask"`.
4. `toggleMaskKeyframe` with `true`.
5. Read the fields with `valueFields`, then set them with `editValueField` (`match`, `index`, `text`). The edit lands on the keyframe at the playhead. Read `valueFields` again after each edit.

Field values are in source pixels: the displayed source size for a video clip (2160x3840 for a 4K iPhone clip rotated -90), the full canvas size for a shape, or the image size for a photo. The mask fields sit next to each other in `valueFields`, in the order `x`, `y`, `rotation`, `width`, `height`. With srcW x srcH as that size and the normalized mask values from `getElement`:

- x = round(srcW * (centerX - 0.5)) and y = round(srcH * (centerY - 0.5)). They are the offset of the mask center from the frame center, and up is negative.
- width = round(srcW * mask width) and height = round(srcH * mask height).

To find the fields, compute the strings for the keyframe's current mask and look for that run in `valueFields`. When several fields show the same value (for example `0`), set `index` to the number of earlier fields with the same text.

To check the keyframes, read `getElement`: `mediaKeyframes[]` lists each keyframe's `time` and its `mask` (`centerX`, `centerY`, `width`, `height`, `feather`, `rotation`, `inverted`), all normalized. `time` is in source seconds, `sourceInPoint` plus the offset into the clip. On a clip at normal speed (the only case checked), the timeline time of a keyframe is the clip `startTime` plus (`time` minus `sourceInPoint`).

### Blur a region

To blur or pixelate one region of a main clip, put a copy of the clip above it and mask the effect to the region:

1. `duplicate` the main clip with `placement: "newTrackSameTime"`. The copy goes on a new overlay track directly above the main track, below overlays such as text. It returns `cloneId`.
2. `applyEffect` on the copy (for example `effect: "video_pixelate"`).
3. `setMask` on the copy with an ellipse over the region (`feather` 0.15 was used).
4. If the region moves, key the mask as in "Animate a mask". For a position that follows the subject, track it outside Edits (local OpenCV CSRT worked) and write the values as mask keyframes. `trackObject` uploads the clip to Meta's server and timed out after 120 s on a 57 s 60 fps 1440x2560 clip.

### Follow a curve that the easing presets lack

`setKeyframeEasing` offers presets only: 0 is linear, 4 to 12 are sine, quad, and cubic variants (11 is ease-out cubic), and 13 to 14 are back curves. There is no custom bezier. To follow another curve exactly, add one keyframe per frame with the value sampled from that curve and keep linear easing between them. Export samples values only at frame times, so every frame matches.

### Set keyframe times exactly

Edits stores a keyframe time as (playhead - clip start), floored to 1/600 s. A clip that starts at 0.0667 s can store 0.065 s instead of 0.0667 s. Either start the clip at 0 s, or add 0.0001 s to each time you pass to `setTransformKeyframes`. Check the stored times with `getTransformKeyframes` or `exactElementValues`.

`setTransformKeyframes` removes the element's opacity keyframes. Set position and scale keyframes first, then opacity.

On a clip with changed speed, the two keyframe tools use different units:

- `setTransformKeyframes` `time` is timeline seconds from the clip start. A 0.47 s transition on a 2.4x clip played over 0.47 s of the timeline.
- `setKeyframeEasing` `seconds` is the stored value, `sourceInPoint` plus the relative time. Any other value fails, and the error lists `keyframeTimes`. Call it once with a wrong value (for example 0) to get the list, then use those values.
- `getTransformKeyframes` shows timeline times.

To zoom so that source point (cx, cy) sits at the canvas center at scale z, set position x = 0.5 + (0.5 - cx) * z and y = 0.5 + (0.5 - cy) * z. Position is the clip center.

To pair a text animation, a video effect, and a sound effect on an emotional beat (excited, embarrassed, emphasis, inner scream, laughter), use the verified table in [references/emotion-combos.md](references/emotion-combos.md).

More observed behavior for text, tracks, and audio is in [references/pitfalls.md](references/pitfalls.md).

## Safety

The Edits app is signed in to the user's Instagram account. Export to files only. Do not share, post, or publish from Edits on the user's behalf.
