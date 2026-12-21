# NEXORA Studio — CapCut-class Mobile Editor UX & Product Specification

This is the product and implementation contract for the Android application. It is not a claim that all features are already implemented. Every control must be connected to real project state and a working preview/render operation before it is marked complete.

## Product direction

- Product: NEXORA Studio, mobile-first Android video editor.
- UX reference: the supplied mobile-editor screenshots: large preview, horizontal clip timeline, playhead, contextual tool rail, prominent Export action.
- Visual identity: clean professional dark editor with charcoal surfaces, restrained cyan accent, readable typography, rounded but compact controls. Do not copy CapCut logos, names, icons, or proprietary artwork.
- Editing focus: 2D video, images, audio, text, captions, effects and export. Remove the unrelated 3D destination from the editing navigation.
- Target: Android phones in portrait first, with responsive landscape editor support.
- Beginner-first: common actions one tap away; advanced parameters live in contextual panels.
- Offline-first: editing and export run locally. Network is not required for core editing.

## Information architecture

### Home
- Create project, open recent project, import media, project search.
- Recent projects show thumbnail, name, aspect ratio, duration, last edited date, and missing-media warning.
- Project actions: open, rename, duplicate, export project package, delete with confirmation.
- Empty state explains how to import first media.

### Editor
- Top app bar: back, project title, save state, undo, redo, export.
- Preview stage: aspect-ratio-aware video canvas, playback controls, timecode, fit/fill, fullscreen.
- Timeline: multi-track horizontally scrollable canvas with ruler, playhead, clip thumbnails, audio waveforms, text/caption blocks, transition markers, snapping and zoom.
- Contextual tool rail: Edit, Audio, Text, Effects, Overlay, Captions, Filters, Adjust, Speed, Canvas.
- Selected clip inspector: controls for the selected clip only. No unrelated options.
- Media bin opens as a bottom sheet with Video, Photo, Audio and Imported tabs.
- Tool panels use a consistent bottom-sheet or full-height inspector pattern and never cover the preview controls unexpectedly.

### Export
- Quick export and Advanced export modes.
- Quick mode: resolution, frame rate, quality preset, destination.
- Advanced: codec, container, bitrate/rate control, profile, bit depth, HDR policy, audio, metadata and subtitles.
- Job status: queued, preparing, rendering, validating, saved, failed, cancelled.
- Show real progress from the render engine; never fabricate progress.
- Output validation before success: duration, dimensions, streams, audio sync and file readability.

## Design system

- Background: deep charcoal; elevated panels: dark neutral; cards: slightly lighter neutral; primary action: cyan; text: high-contrast off-white; secondary text: muted grey; destructive: restrained red.
- Spacing: 4/8/12/16/20/24 dp scale.
- Touch targets: minimum 48 dp where practical; timeline handles may be visually narrow but need a larger hit area.
- Typography: 12 dp metadata, 14 dp control labels, 16 dp body, 20 dp section title, 24 dp screen title.
- States: default, pressed, selected, disabled, loading, success, warning and error.
- Accessibility: content descriptions for icon buttons, scalable text, adequate contrast, TalkBack labels, keyboard focus for external devices.
- Motion: short, purposeful transitions; no heavy animation during playback or render.

## Editor layout and behavior

### Top bar
- Back: return to project list; prompt only if unsaved edits cannot be recovered.
- Project title: tap to rename.
- Undo/redo: command-based history, enabled only when available.
- Export: opens export sheet with current project settings.
- Save indicator: Saved / Saving / Unsaved / Recovery restored.

### Preview
- Always show actual selected composition, not a static placeholder.
- Playback, pause, seek, previous/next frame, mute, preview quality and fullscreen.
- Canvas overlay controls appear for selected text, image, sticker or transform.
- Fit and Fill must be distinct; Fit letterboxes, Fill crops.
- When no media is imported, show a clear Import Media action.

### Timeline
- Tracks: primary video, additional video/overlay, image/sticker, text, captions, music, SFX and voiceover.
- Track controls: lock, hide, mute, solo, reorder and delete.
- Clip actions: select, drag, trim left/right, split at playhead, duplicate, copy, paste, delete, replace, detach audio, freeze frame.
- Timeline ruler: timecode or frames according to project timebase.
- Snap targets: playhead, clip edges, markers, transitions and grid.
- Gestures: horizontal drag to move clip, handle drag to trim, pinch to zoom, long press for clip menu. Provide numeric controls for precision and accessible alternatives.
- Multi-select and group actions.
- Preserve source in/out points and timeline placement separately.

## Editing tool catalog

### Edit
- Trim: start/end handles, numeric timecode, frame stepping, ripple/non-ripple.
- Split: split selected clip at playhead.
- Delete: remove selected item; ripple delete is explicit.
- Duplicate: duplicate clip and its effects.
- Replace: replace source while preserving timeline position and optionally transforms.
- Freeze: create a still frame with adjustable duration.
- Extract frame: save current frame as an image.
- Reverse: render reverse media; keep audio reverse separate.
- Crop: freeform and preset aspect ratios.
- Transform: scale, position, rotation, flip, anchor and opacity.
- Canvas: 16:9, 9:16, 1:1, 4:5, 4:3 and custom.

### Speed and motion
- Constant speed: bounded supported range, with duration recalculated.
- Speed curve: editable points, linear/ease-in/ease-out.
- Keyframes: position, scale, rotation, opacity, crop, volume and supported effect parameters.
- Motion tracking: target selection, track forward/backward, confidence, correction and attach supported overlays.
- Stabilization: expose only after an actual implementation is integrated and tested.

### Audio
- Import music, SFX and voiceover.
- Waveform, trim, split, move, duplicate, fade in/out, gain, pan, mute, solo and volume automation.
- Detach source audio.
- Audio ducking, EQ, compressor, limiter, denoise and reverb only when real DSP modules are available.
- Maintain A/V sync after speed changes, trim, transitions and export.

### Text and captions
- Text/title clips with font, size, weight, fill, stroke, shadow, background, alignment and line spacing.
- Text transform and keyframe animation.
- Subtitle tracks, SRT and WebVTT import/export.
- Caption edit, split, merge, timing and style.
- Auto captions are hidden until a bundled or configured ASR engine is available and tested.
- Missing font fallback must be safe and visibly reported.

### Effects and transitions
- Effect stack with enable/disable, reorder, duplicate, reset and keyframe controls.
- Baseline effects: blur, sharpen, vignette, grain, exposure, contrast, saturation, monochrome, sepia and chroma key.
- Transitions: cut, dissolve, fade to/from black, wipe and slide.
- Respect clip handles and prevent invalid transition duration.
- Every effect must have matching preview and render behavior or be explicitly labelled render-only.

### Filters and color
- Preset filters with intensity.
- Exposure, brightness, contrast, highlights, shadows, whites, blacks.
- Temperature, tint, saturation and vibrance.
- HSL per color range.
- RGB curves and color wheels.
- LUT import (.cube), intensity, missing-file handling.
- Before/after preview and reset controls.
- HDR/SDR conversion warnings; do not silently discard HDR metadata.

### Overlay and media
- Video, photo, logo, sticker and shape overlays.
- Layer order, opacity, blend mode where supported, mask and chroma key.
- Media bin with import, search, sort, metadata and missing-media relink.
- Stickers and templates only if assets are licensed and shipped or locally user-provided.

## Video conversion and H.266

- Input probe: codec, container, resolution, frame rate, bitrate, bit depth, chroma, HDR metadata, audio, duration and rotation.
- Output codec options: H.264, H.265, H.266/VVC, AV1, VP9; ProRes and FFV1 only when supported by the selected build.
- Containers: MP4, MKV, MOV, WebM only for valid codec/container combinations.
- Quality modes: genuine lossless when encoder supports it, visually lossless estimate, balanced and smaller file.
- Preserve source resolution, frame rate, color, rotation, timestamps and audio unless user changes them.
- Remux when stream copy is valid; avoid needless re-encoding.
- H.266 is optional: runtime capability probe, native library/license/ABI review, device performance test, clear unavailable state and fallback. Do not promise hardware/GPU/NPU encoding without an implemented supported path.
- Conversion queue: batch, pause, cancel, retry, resume only where safe, output naming and per-job logs.
- Never overwrite source files. Render to temporary output, validate, then publish atomically.

## Project and reliability

- Non-destructive project model with stable IDs for tracks, clips, effects and keyframes.
- SQLite schema migrations; persist source URI permission and project manifest.
- Autosave, undo/redo, crash recovery and missing-media relink.
- Project backup/import with versioned manifest.
- Bounded cache for thumbnails, waveforms, proxies and preview frames.
- Long media work off main thread.
- Handle low storage, revoked URI access, corrupt media, unsupported codec, decoder/encoder failure, app backgrounding, process death and thermal throttling.
- No silent data loss and no fake success state.

## Core user flows

1. New project → choose canvas preset → import media → editor opens with primary clip.
2. Select clip → trim/split/crop/speed → preview updates → undo/redo works.
3. Add audio → waveform appears → trim and adjust gain → preview stays synchronized.
4. Add text/captions → style and position in preview → timeline block can be moved and trimmed.
5. Add effects/transition → preview updates → export contains same result.
6. Export → choose quick/advanced settings → real render → validate → save to Movies/NEXORA Studio.
7. Close/reopen → project restores all clips, tracks, settings and source references.

## Implementation architecture

- Kotlin + Jetpack Compose UI.
- Media3 ExoPlayer for playback and Media3 Transformer for supported export operations.
- Project repository, timeline model, command/undo stack, media repository, preview renderer, render graph, export job manager, codec capability registry and diagnostics as separate modules.
- Use Android MediaCodec capability queries for hardware paths; software fallback only when available and safe.
- Optional native codec modules behind interfaces; VVC via reviewed native encoder/decoder integration after license and device validation.
- Avoid putting editor state and rendering logic in one Activity.

## Delivery gates

1. UX shell: home, editor layout, contextual tool panels, navigation, dark design system.
2. Core editing: real multi-track model, trim, split, move, crop, transform, preview and undo/redo.
3. Creative editing: audio, text, captions, transitions, filters, effects, speed and keyframes.
4. Export: validated H.264/H.265, presets, queue, metadata and recovery.
5. Advanced codecs: AV1 and optional H.266 after native integration.
6. QA: unit, integration, instrumentation, low-memory, long-file, cancellation, thermal and real-device tests.

## Definition of done

A feature is complete only when it:
- performs a real action and updates project state;
- appears correctly in preview or has an explicit render-only explanation;
- survives save/reopen;
- is included in the final rendered output;
- handles unsupported input and failure safely;
- has automated tests and a real-device smoke test.

A successful Gradle build is not proof that the complete editor is finished.
