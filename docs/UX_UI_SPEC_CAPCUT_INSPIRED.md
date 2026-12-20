# NEXORA Studio — Mobile UX/UI Specification
## CapCut-inspired workflow, original NEXORA visual identity

Target: Android phone, portrait-first, Kotlin + Jetpack Compose.
Product principle: Make common edits possible in a few obvious taps. Keep advanced controls available without crowding the screen. This is a design specification, not a claim that unimplemented features already work.

## 1. Product direction
NEXORA should feel as approachable as a modern short-form video editor:
- Start a project quickly from a clear New project action.
- Show media and recent projects before complex tools.
- Keep preview, timeline and contextual tools in one focused workspace.
- Select a clip first; show only tools relevant to that clip.
- Support tap to select, drag to move, edge drag to trim, long-press to reorder, pinch to zoom timeline.
- Save locally and automatically; show a visible save state.
- Keep advanced controls in expandable groups, not a permanently crowded toolbar.
Use CapCut as a workflow reference, not a pixel-for-pixel copy. Keep NEXORA's own branding, icons and layouts.

## 2. Visual system
- Professional, clean, smooth, neutral; no sci-fi or neon HUD styling.
- Editor background #101114; surfaces #191B20 and #22252B.
- Primary text #F5F6F8; secondary text #A5A9B2.
- Accent blue-violet #7775F5, used for selected tools, playhead and primary actions.
- Restrained green for success, amber for warnings, red for destructive actions.
- Cards and sheets 12–18dp radius; buttons 10–14dp; subtle borders, no heavy glow.
- Typography: system sans/Roboto; title 22–24sp, section 16–18sp, body 14–16sp, labels 11–13sp.
- Minimum touch target 48dp; icon-only controls need accessibility labels.
- Spacing scale 4, 8, 12, 16, 20, 24dp.
- Motion 120–220ms, sheets 220–300ms; respect reduced-motion settings.
- Open directly to Home; no blocking splash animation.

## 3. Navigation
Bottom navigation has four destinations:
1. Home — create and resume projects.
2. Projects — local projects, folders, sorting and search.
3. Templates — optional starter layouts; never force a template.
4. Settings — storage, export defaults, performance, privacy and help.
Editor is a full-screen task destination. Back should never silently discard work.

## 4. Home screen
Header: NEXORA logo/name, search, and Settings. Do not show a dead login/profile action.
Main actions: large New project button; secondary Quick edit; Continue editing card with thumbnail, title, last-edited time and Resume.
Recent projects: responsive thumbnail grid/list with project name, duration and last-edited time. Overflow actions: Rename, Duplicate, Move to folder, Export, Delete.
Delete confirms and explains that source media is retained.
Empty state: one short explanation and one New project action; no fake projects.

## 5. Media import
1. Tap New project.
2. Open Android Photo Picker / Storage Access Framework; request only necessary access.
3. Select multiple video, photo and audio files.
4. Show a selected-items tray with count, remove and reorder.
5. Tap Add to timeline.
6. Use first visual item as cover, or a neutral placeholder if none exists.
7. Explain unsupported media clearly; never crash.
Categories: Recent, Videos, Photos, Audio, Files. Sorting: newest, oldest, name, duration. Use system picker rather than broad storage permission when possible.

## 6. Editor workspace
Portrait layout:
- Top bar 48–56dp: Back, project title/rename, undo, redo, save status, Export.
- Preview: approximately 34–42% of usable height, adaptive to aspect ratio.
- Preview controls: play/pause, current/total time, fit/fill, optional fullscreen.
- Timeline: approximately 25–32% of usable height, horizontally scrollable.
- Contextual tool dock: bottom 18–24%, horizontally scrollable.
- Tool panels open as bottom sheets/focused panels and should not permanently obscure the preview.

### Timeline
- Main video track with thumbnail strip and clip boundaries.
- Additional video/overlay tracks when implemented.
- Audio tracks with waveform when available.
- Text/subtitle tracks when implemented.
- Clear vertical playhead; tap ruler to seek.
- Selected clip has obvious outline and trim handles.
- Drag clip body to move; edge handles to trim; long-press to reorder.
- Pinch to zoom; snap to clip edges, playhead and markers with optional haptics.
- Ruler labels adapt to zoom.
- Empty tracks show a small Add action and hint.

### Contextual selection
No clip selected: Add media, Canvas/Format, Audio, Text, Captions, Overlay.
Video/photo selected: Edit, Split, Speed, Animation, Adjust, Crop, Volume, Replace, Delete.
Audio selected: Volume, Fade, Split, Trim, Replace, Delete.
Text selected: Edit text, Font, Style, Animation, Duration, Delete.
Never display controls that are unsupported by the selected item or current build.

## 7. Core editing actions
- Trim: drag start/end handles, show exact duration, support undo.
- Split: split at playhead; disable outside selected clip.
- Speed: presets 0.5x, 1x, 1.5x, 2x plus precise slider if supported; explain pitch handling.
- Crop/Format: 9:16, 16:9, 1:1, 4:5, Original; preview before apply.
- Volume: slider, mute and reset.
- Adjust: brightness, contrast, saturation, temperature and tint; reset individual/all.
- Text: add/edit text, choose font/style, set duration on timeline.
- Audio: import, trim, volume, fade in/out and waveform.
- Undo/Redo: visible in top bar, disabled when unavailable, scoped to current project.

## 8. Tool organisation
First-level groups:
- Edit: trim, split, speed, crop, rotate, duplicate, delete.
- Audio: music, sound effects, voice recording (only if implemented), volume, fade.
- Text: text, subtitles/captions, title presets.
- Overlay: photo/video overlay, opacity, transform.
- Effects: effects and transitions by category.
- Adjust: basic colour controls; HSL/curves under Advanced.
- Animation: in/out/combined presets; keyframes under Advanced.
- Canvas: aspect ratio, background colour/blur.
- Export: resolution, frame rate, bitrate/quality, supported codec.
Use plain labels and recognisable icons. Common actions should be no more than two taps away.

## 9. Export
Dedicated export sheet:
- Resolution Auto, 720p, 1080p; show 2K/4K only when actually supported.
- Frame rate Auto, 24, 30, 60; hide unsupported choices.
- Quality Recommended, Smaller file, Higher quality; bitrate in Advanced.
- Estimate file size and check free space.
- Primary Export video action.
During export show progress, elapsed time and cancel confirmation; retain project on failure.
Completion shows preview, Share, Save location and Open project.
Errors must be actionable: unsupported codec, low storage, thermal issue, permission or render failure.
Never show success until output file is verified.

## 10. Saving and recovery
- Persist project metadata and edit decision list locally (SQLite/Room).
- Keep source media references with persisted URI permissions; do not silently duplicate large media.
- Autosave after meaningful edits with debouncing; show Saving / Saved / Save failed.
- Create recoverable snapshots before destructive operations and migrations.
- Restore last project and timeline position when possible.
- Missing media offers Relink, Remove from timeline or Cancel.
- Bound undo history and retain it during the editing session.
- Deleting a project never deletes source media unless user explicitly runs a separate cleanup action.

## 11. Performance
- Use lower-quality preview/proxies on low-memory devices while retaining export quality.
- Generate thumbnails lazily with bounded cache.
- Keep timeline scrolling responsive during thumbnail generation.
- Pause nonessential background work during export.
- Detect thermal throttling and offer safe pause/lower-preview options.
- Respect battery saver.
- Preview quality: Auto, Performance, High.
- Show cache usage; Clear cache must never delete projects or source media.
- Use hardware codec/GPU acceleration when supported, with fallback where feasible.

## 12. Accessibility and language
- TalkBack labels and state descriptions for all controls.
- Support font scaling and screen sizes; no clipping at 1.3–1.5x font scale.
- 48dp touch targets; clear selected and disabled states.
- Never communicate state by colour alone.
- Confirm destructive actions and provide undo where possible.
- Provide concise Malay and English strings; do not mix languages within one control.
- Haptics can be disabled.

## 13. Settings
Appearance: dark/light/system.
Editing: default canvas, preview quality, autosave.
Export: default resolution, frame rate, quality and destination.
Storage: cache size, clear cache, project storage overview.
Performance: acceleration status, preview quality, thermal guidance.
Privacy: local file handling and permission explanation.
About: version, licences, diagnostics export and support.
Do not show cloud, account, collaboration or subscription controls unless backed by real services.

## 14. Suggested Compose architecture
Components: HomeScreen, ProjectLibraryScreen, MediaPickerRoute, EditorScreen, PreviewPanel, EditorTopBar, TimelineView, TimelineRuler, TimelineTrack, TimelineClip, Playhead, ContextToolDock, ToolBottomSheet, ExportSheet, ExportProgressScreen, SettingsScreen.
State models:
- ProjectUiState: metadata, media list, duration, save status.
- TimelineUiState: zoom, scroll, playhead, selected clip and tracks.
- EditorHistoryState: undo/redo availability and operations.
- ExportUiState: options, progress, output URI and error.
Use ViewModel + StateFlow. Keep rendering and media processing off the main thread. Separate UI from edit engine and export engine. Every visible control must dispatch a real command; no decorative dead buttons.

## 15. Quality gates
Navigation: create project from Home in one tap; resume in one tap; Back never loses work.
Editing: selected clip is obvious; trim/split/move/delete/undo/redo are deterministic; timeline handles multiple clips; unsupported tools are hidden.
Persistence: project survives force-stop/restart; missing media handled; autosave failure visible.
Export: options reflect device capability; output verified before success; failure retains editable project.
Android: no main-thread disk/video decode; no crashes on rotation, background/foreground or permission denial; test low-memory and mid-range devices, font scaling, TalkBack, portrait and landscape.

## 16. Delivery phases
Phase A — usability foundation: Home, Projects, media import, editor shell, preview, timeline selection, trim/split/move/delete, undo/redo, Room autosave.
Phase B — everyday editing: speed, crop/format, audio, text, volume, fades, basic colour and reliable Media3 export.
Phase C — advanced editing: multi-track overlays, transitions, keyframes, HSL/curves, captions, audio mixer and reusable presets.
Phase D — performance/pro workflow: proxy media, cache controls, device-aware export, advanced timeline gestures and diagnostics.
Release rule: a screen existing does not mean a feature is complete. Complete only after operation, persistence, error handling and automated/manual tests pass.
