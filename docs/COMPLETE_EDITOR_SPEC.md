# NEXORA Studio — Complete Mobile Editing & Conversion Specification

Status: implementation contract / acceptance specification. This document does not claim that the listed features are already implemented.

## Product goal

Build NEXORA Studio as a practical, mobile-first Android non-linear video editor. Every visible control must perform a real operation, update the project state, preview correctly where applicable, and survive save/reopen. Do not ship decorative buttons, fake progress, placeholder output, or settings that are silently ignored.

Keep the product focused on 2D video, image, and audio editing. Do not add a 3D modelling workspace to this editing scope. Keep the existing clean, neutral, professional visual direction (not sci-fi).

## Core UX

- Home: New Project, Recent Projects, Import Media, Templates only when templates are implemented, and Settings.
- Editor: large preview, compact tool rail, multi-track timeline, contextual inspector, undo/redo, play/pause, frame stepping, timeline zoom, snapping toggle, and export.
- Beginner mode: plain-language presets and guided actions.
- Advanced mode: expose codec, bitrate, color, keyframe, audio, and render controls.
- Every tool panel has a short explanation, reset action, and safe defaults.
- Disable a control only when the selected media or device cannot support it; show the reason and an alternative.
- Show unsaved state and autosave status. Restore the last project after process death.
- Keep destructive actions undoable where possible; confirm deletion of source assets or project data.

## Editing project model

Use a non-destructive edit decision list (EDL). Keep source files read-only. A project contains:
- project ID, name, canvas dimensions, frame rate, color space, audio sample rate;
- source asset URI, persisted URI permission, media metadata, proxy/thumbnail references;
- tracks and ordered clips;
- clip source-in/source-out, timeline start, playback rate, transform, crop, opacity, volume, channel mapping;
- effects, transitions, keyframes, text, captions, LUT references, and audio automation;
- export profile and versioned project schema.

Use stable IDs for tracks, clips, effects, and keyframes. Persist edits transactionally in local SQLite. Use schema migrations. Store large media in app-managed files and keep only references/metadata in the database. Do not store temporary cache paths as permanent source references.

## Timeline and clip editing

Required working tools:
1. Import video, image, and audio using Android document picker; retain persistable URI permissions.
2. Multi-track timeline: video, overlay, image, text, subtitle, music, and SFX tracks.
3. Add, remove, duplicate, rename, reorder, mute, hide, lock, and solo tracks.
4. Drag clips to reposition; snap to playhead, clip edges, markers, and grid; provide precise numeric placement.
5. Trim start/end with frame/timecode precision; ripple and non-ripple modes.
6. Split at playhead; split selection; join only when media and settings permit.
7. Delete, duplicate, copy/paste, replace media, detach audio, freeze frame, and extract frame.
8. Crop, fit, fill, rotate, flip, scale, position, anchor, opacity, and aspect ratio.
9. Canvas presets: 16:9, 9:16, 1:1, 4:5, 4:3, and custom.
10. Timeline zoom, horizontal scroll, track height, thumbnails, audio waveforms, markers, and snapping.
11. Undo/redo with a bounded command history and checkpointed project state.
12. Frame-accurate playhead and timecode; do not assume every source has a constant frame rate.

## Preview and playback

- Use Media3/ExoPlayer for source playback where supported.
- Preview must reflect clip trims, transforms, speed, effects, transitions, text, and audio mix to the extent supported by the preview pipeline.
- If an effect is render-only, clearly mark preview limitations rather than showing a false result.
- Support play/pause, seek, frame-step, playback speed, mute, volume, fit/fill, and preview quality.
- Use proxies or reduced preview resolution on constrained devices; final export uses original sources.
- Release decoders, surfaces, and audio resources when leaving the editor.

## Speed and motion tools

- Constant speed from 0.1x to 8x where the render engine supports it.
- Speed ramp editor with draggable curve points and linear/ease-in/ease-out interpolation.
- Reverse video and reverse audio as separate options; pre-render/cache reverse media when required.
- Freeze frame with duration control.
- Keyframes for position, scale, rotation, opacity, crop, volume, and supported effect parameters.
- Motion tracking: select a region/object, track forward/backward, review tracking path, attach supported text/sticker/blur/overlay, and allow manual correction. Show tracking confidence and failure states.
- Stabilization only when a real stabilization implementation is integrated; never expose a nonfunctional toggle.

## Color Studio

- Exposure, brightness, contrast, highlights, shadows, whites, blacks.
- Temperature, tint, saturation, vibrance.
- Hue, saturation, and luminance controls per color range (HSL).
- Curves: RGB master and individual red/green/blue curves.
- Color wheels: shadows, midtones, highlights.
- LUT import (.cube) with preview, intensity, enable/disable, and missing-file handling.
- Before/after preview and reset per control / reset all.
- Preserve source color metadata when possible. Explicitly handle SDR/HDR conversions and warn when tone mapping is required.

## Effects and transitions

- Real effects must have implemented preview/render code and validated parameter ranges.
- Baseline effects: blur, sharpen, vignette, grain, exposure, contrast, saturation, monochrome, sepia, chroma key, and supported masks.
- Transition library: cut, cross dissolve, fade to/from black, wipe, and slide.
- Transition duration, direction, and easing; transitions must not exceed available adjacent clip handles.
- Effect stack ordering, enable/disable, duplicate, reorder, reset, and keyframe parameters.
- Avoid shipping named effects that are only labels or empty panels.

## Text, titles, captions, and subtitles

- Add text/title clips with font, size, weight, color, stroke, shadow, background, alignment, line spacing, and safe-area guides.
- Position, scale, rotation, opacity, and animation keyframes.
- Subtitle import/export: SRT and WebVTT; preserve timestamps and Unicode.
- Manual caption editing, splitting, merging, styling, and track visibility.
- Auto-caption/ASR is optional and must remain hidden until an on-device or explicitly configured engine is actually bundled and tested.
- Font picker must handle missing fonts safely and use licensed fonts.

## Audio Studio

- Multi-track audio timeline with waveform and scrubbing.
- Clip gain, track gain, mute, solo, pan, fade-in/out, trim, split, duplicate, and detach audio.
- Volume automation/keyframes.
- Audio ducking only when a working sidechain/analysis implementation is available.
- Noise reduction, EQ, compressor, limiter, and reverb only when real DSP implementations are included.
- Maintain sync after speed changes, trims, and transitions.
- Export AAC, Opus, FLAC, and PCM only when the chosen container and encoder support the selected combination.

## Video Converter and H.266 Studio

### Input/output containers
- Input probing for MP4, MOV, MKV, WebM, and other formats supported by the bundled demuxers.
- Output containers: MP4, MKV, MOV, and WebM only where the selected codec/audio/subtitle combination is valid.
- Display a clear compatibility warning when a codec cannot be muxed into the chosen container.

### Video codecs
- H.264/AVC
- H.265/HEVC
- H.266/VVC
- AV1
- VP9
- ProRes and FFV1 only if supported by the selected native build and device constraints.

### Conversion controls
- Resolution: source/original, 480p, 720p, 1080p, 1440p, 4K, and custom, subject to source/device limits.
- Frame rate: preserve source, or explicit supported output rate; never silently force 30 fps.
- Bitrate: auto, target bitrate, constrained quality, CBR, VBR, and two-pass where the encoder supports them.
- Quality: lossless, visually lossless, balanced, and smaller file. Explain that these are encoder modes/presets, not universal guarantees.
- Encoder preset/speed, profile, level, bit depth, GOP/keyframe interval, B-frames, reference frames, and rate-control options only when supported by the selected encoder.
- Audio codec, bitrate, sample rate, channels, loudness target, and passthrough when valid.
- Subtitle and metadata handling: copy, burn-in, or omit, with explicit selection.
- Batch queue, pause/cancel, retry, resume where safe, per-job logs, and output naming.
- Never overwrite source files. Write to a temporary output and publish only after successful finalization and validation.

### H.266/VVC implementation requirements
- Treat H.266 as an optional native encoder/decoder capability, not a guaranteed Android hardware feature.
- Integrate a compatible VVC implementation (for example VVenC encoder and VVdeC decoder) through a maintained NDK/JNI build only after license, ABI, size, and device-performance review.
- Probe encoder availability at runtime. If unavailable, disable H.266 with a clear explanation and offer H.265/AV1/H.264 alternatives.
- Do not claim GPU/NPU acceleration unless the actual codec implementation exposes and uses a supported hardware path.
- Start with CPU VVC encoding and bounded worker threads; add hardware acceleration only after device-specific validation.
- Test decoding/encoding on supported ABIs and Android versions, memory limits, thermal behavior, cancellation, and long files.
- Verify output by reopening/probing the encoded file and checking duration, stream count, resolution, frame rate, audio sync, and decode errors.
- Respect VVC patent/licensing and third-party library obligations before distributing builds.

### Quality-preservation rules
- Source-preserving mode: copy streams when no transformation is required and container compatibility permits it.
- Lossless mode: only offer when the chosen codec/encoder configuration is genuinely lossless; do not promise that a lossy source can regain lost detail.
- Visually lossless mode: use a quality-based setting and label it as an estimate, not a guarantee.
- Avoid unnecessary re-encoding. If the user only changes container and streams are compatible, remux instead of transcode.
- Preserve source resolution, frame rate, rotation, color metadata, audio channels, and timestamps unless the user changes them.
- Detect HDR/10-bit input and prevent accidental downgrade without confirmation.
- Show estimated output size as an estimate, not a promise.

## Quality Analyzer

- Inspect streams, codec, profile, level, dimensions, frame rate, bitrate, bit depth, chroma subsampling, HDR/color metadata, audio format, duration, and rotation.
- Compare original and output using PSNR/SSIM where meaningful; VMAF only when the correct model and pipeline are bundled.
- Provide frame-aligned A/B preview, 100% zoom, difference view, and scene sampling.
- Explain that metrics do not perfectly represent perceived quality and should not be used as an absolute guarantee.
- Report dropped/duplicated frames, timestamp discontinuities, clipping, audio sync drift, and decode errors when detectable.

## Render and device management

- Use a job queue with foreground-service-compatible progress reporting and cancellation.
- Hardware encoder/decoder selection via Android MediaCodec capability queries; software fallback only when supported and safe.
- Do not assume GPU compute can accelerate a codec unless a real hardware integration exists.
- Monitor thermal status and reduce concurrency/quality preview load when the device overheats.
- Limit parallel jobs based on RAM, codec instances, thermal state, and device capabilities.
- Persist job state and clean incomplete temporary files after restart.
- Use bounded caches for thumbnails, waveforms, proxies, and preview frames.
- Avoid loading entire videos into RAM; process via streams and bounded buffers.

## Project manager and reliability

- Autosave after meaningful edits with debounce and periodic checkpoints.
- Save/reopen all tracks, effects, transitions, text, audio, keyframes, source references, and export settings.
- Detect missing source media and offer relink; never silently discard clips.
- Project backup/import/export with versioned JSON manifest and media reference policy.
- Undo/redo must restore both UI and render state.
- Handle storage full, permission revoked, unsupported media, decoder failure, encoder failure, app backgrounding, and process death.
- Provide actionable error messages and retry paths.

## Architecture direction

Keep Kotlin + Jetpack Compose UI and the existing Media3 baseline. Separate modules/classes by responsibility:
- project: schema, repository, migrations, autosave, undo/redo;
- media: probe, URI access, thumbnails, waveforms, proxies;
- timeline: tracks, clips, snapping, time mapping, selection;
- preview: player, effect preview, frame stepping;
- editing: transforms, speed, keyframes, transitions, captions;
- audio: mixer, DSP, waveform;
- render: export graph, job queue, validation, MediaStore publication;
- codecs: capability registry, MediaCodec adapters, optional native VVC/AV1 integrations;
- diagnostics: logs, quality metrics, thermal and memory monitor.

Do not put the whole editor in one large Activity. Use repositories and immutable state models with explicit command handling. Keep all long-running media work off the main thread.

## Delivery phases

1. Reliability foundation: project schema, autosave, undo/redo, source relinking, frame/time mapping, tests.
2. Core editor: multi-track timeline, drag, trim, split, crop, rotate, scale, preview and audio sync.
3. Creative tools: audio mixer, text/subtitles, transitions, keyframes, speed ramp, color and effects.
4. Export engine: H.264/H.265 profiles, remux, batch queue, metadata/HDR handling, validation.
5. Advanced codecs: AV1/VP9 and optional H.266/VVC native integration after licensing and device validation.
6. Quality and performance: A/B analyzer, metrics, thermal management, long-file and low-storage tests.

## Definition of done

A tool is considered implemented only when:
- its UI action changes real project state or runs a real operation;
- the result is visible in preview or a clearly documented render-only workflow;
- export contains the requested result;
- save/reopen preserves the operation;
- invalid inputs and unsupported devices produce a clear message;
- unit tests cover its math/state logic;
- integration tests cover media import, preview, render, and output validation;
- no fake success/progress is shown;
- Android build, lint, unit tests, and instrumented smoke tests pass.

Do not describe the app as 100% complete until the full end-to-end acceptance suite passes on real Android devices. A successful Gradle build alone is not proof that all editing tools work.
