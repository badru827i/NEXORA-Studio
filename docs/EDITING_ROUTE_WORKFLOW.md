# NEXORA Studio — Editing Route and Workflow Ownership

## Purpose
Define how the app routes users between editing workspaces and which subsystem owns each operation. Navigation must preserve the active project, selected clip, playhead, timeline zoom, tool state and unsaved edits.

## Global route structure
- Home: project list, create/open project, import entry points, recent projects and settings.
- Project editor: persistent editor shell containing preview, timeline, playhead, selection, undo/redo and export access.
- Edit Studio: clip operations such as trim, split, delete, duplicate, replace, crop, transform and freeze frame.
- Audio Studio: audio tracks, waveform, gain, fades, pan, mute/solo, detach audio and supported DSP.
- Text Studio: titles, text layers, subtitle tracks, SRT/WebVTT import/export and caption styling.
- Visual Studio: effects, filters, color grading, masks, chroma key and transitions.
- Motion Studio: speed, speed curves, reverse, keyframes and motion tracking when implemented.
- Media Studio: media browser, overlays, images, stickers, import and relink.
- Converter: inspect media, choose codec/container/quality, queue conversions and validate outputs.
- Export: quick/advanced export, destination picker, render queue, progress and result validation.
- Storage Hub: internal storage, portable SSD, project packages, drive state and relinking.
- Settings: preview quality, cache location, proxy settings, performance, accessibility and diagnostics.

## Route behavior contract
- Opening a tool must not create a second project or discard current editor state.
- Tool routes operate on the active project and current selection unless the user explicitly chooses another target.
- Back returns to the editor at the same playhead, zoom, scroll position, selection and panel state where sensible.
- Switching tools must commit valid edits to the project command stack and autosave according to policy.
- If a tool requires a selected clip and none is selected, show a helpful selection prompt instead of an empty panel.
- If the selected media does not support a feature, explain why and show supported alternatives.
- Use stable route identifiers and typed arguments; do not pass large media bytes through navigation arguments. Pass project, track, clip and asset IDs.
- Deep links and restored navigation must validate IDs before opening; missing project or clip IDs return to a safe route.
- The global export action is available from the editor and always exports the active project, not an unrelated media item.

## Ownership of editing operations
- Project repository owns project metadata, asset references, schema migrations, autosave and recovery.
- Timeline engine owns track order, clip positions, source in/out, snapping, time mapping and selection.
- Command/undo manager owns reversible edits and redo invalidation.
- Preview engine reads the project render graph and reflects supported operations.
- Audio engine owns audio mix, automation and sync.
- Text/caption engine owns text styling, timing and subtitle serialization.
- Effects/color engine owns effect parameters, ordering and preview/render parity.
- Motion engine owns speed curves, keyframes and tracking data.
- Render engine owns export graph, codec selection, job queue, progress, cancellation and output validation.
- Storage manager owns SAF permissions, SSD availability, project packages, cache policy and media relinking.

## Route-level workflow examples
1. Home → New Project → choose aspect ratio/frame rate → Media Studio import → Editor with primary clip selected.
2. Editor → select clip → Edit Studio trim/split → preview updates → return to editor with selection retained.
3. Editor → Audio Studio → add audio asset → create audio track clip → waveform appears → edit gain/fades → preview sync.
4. Editor → Text Studio → add title → text clip appears on timeline → edit typography and transform in preview.
5. Editor → Visual Studio → add effect or transition → update project graph → preview and render use matching parameters.
6. Editor → Motion Studio → change speed or keyframes → recalculate clip duration and downstream placement according to ripple mode.
7. Editor → Storage Hub → select SSD folder → import/reference assets or set export destination → return to same editor state.
8. Editor → Converter → inspect source → choose codec/container → validate compatibility → queue job → verify output.
9. Editor → Export → configure output → render → validate → publish to selected internal or SSD destination.

## Portable SSD route rules
- Storage Hub requests SAF access and persists permissions where supported.
- Project files remain recoverable in app-private storage; portable project packages can be saved to SSD.
- Source assets may be referenced in place only when the provider supports reliable access and seeking.
- If reliable seeking is unavailable, offer an explicit copy/proxy workflow with a space estimate.
- Drive removal marks linked assets offline and pauses/fails affected jobs safely; it must not corrupt project metadata.
- Reconnection offers relink using URI/path and media metadata with user confirmation for ambiguous matches.

## Navigation state and data safety
- Route state includes projectId, selectedTrackId, selectedClipId, playheadTime, timelineZoom, horizontalScroll, activeTool and panel state.
- Persist only compact route state; project content remains in the project repository.
- Use lifecycle-aware state collection and restore editor state after process recreation.
- Every edit is a command with validation, undo and redo behavior.
- Prevent duplicate render jobs from repeated taps; disable or guard actions while a job is being created.
- Show saving, saved, unsaved, recovering and error states accurately.

## Acceptance criteria
- Navigate between every workspace and return without losing project or editor state.
- Every tool route opens the correct panel for the current selection.
- Tool changes update the same project and are undoable where applicable.
- Save/reopen restores tracks, clips, effects, keyframes, captions, audio and source references.
- SSD disconnect/reconnect does not corrupt project state.
- Export always uses the active project render graph and selected destination.
- No navigation destination is presented as implemented until its underlying operation is real and tested.