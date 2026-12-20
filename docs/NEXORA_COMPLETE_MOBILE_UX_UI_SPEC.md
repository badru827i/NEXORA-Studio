# NEXORA Studio — Complete Mobile UX/UI Product Specification

> Product direction: a clean, approachable, mobile-first video editor inspired by the workflow clarity of modern editors such as CapCut, while retaining original NEXORA identity. This is a design and implementation contract, not a claim that every feature is already implemented.

## 1. Product principles
1. Fast to start: a new user can import media and reach the editor in two obvious actions.
2. Preview first: the video canvas is the visual centre of the editing experience.
3. Contextual controls: show only tools relevant to the selected clip, text, audio, or canvas.
4. Non-destructive editing: edits are stored as project decisions; source media is never overwritten.
5. Safe by default: autosave, undo/redo, clear export status, and recovery after process death.
6. Progressive complexity: essential editing is easy to find; advanced controls do not crowd the default UI.
7. Honest capability: disable or explain options unsupported by the device, codec, source media, or current build.

## 2. Information architecture

### Primary destinations
- Home: recent projects, New project, Quick edit, drafts and helpful empty states.
- Projects: all projects, sort, search, rename, duplicate, archive and delete.
- Templates: optional curated starting points; never block manual editing.
- Settings: export defaults, appearance, storage/cache, performance, privacy, help and app information.

### Navigation rules
- Use compact bottom navigation on Home-level screens only.
- Hide bottom navigation inside the full-screen editor.
- Keep editor back action explicit: return to project list only after saving or confirming unsaved changes.
- Preserve the last selected Home tab and project sorting preference.
- Do not use a hamburger drawer for core actions.

## 3. Design system

### Visual identity
- Base: neutral charcoal surfaces, not pure black everywhere.
- Primary accent: restrained blue-violet.
- Secondary accent: cool cyan only for selected/highlighted states.
- Use colour to communicate state, not as decoration.
- Avoid sci-fi HUD lines, glowing borders, excessive gradients and tiny technical labels.

### Design tokens
| Token | Recommended value | Use |
|---|---:|---|
| Background | #101216 | App background |
| Surface 1 | #191D24 | Cards and panels |
| Surface 2 | #222833 | Elevated controls |
| Surface 3 | #2B3340 | Selected/pressed surfaces |
| Text primary | #F4F6FA | Main text |
| Text secondary | #A8B0BE | Supporting text |
| Text muted | #737D8D | Disabled/hint text |
| Accent | #7775F5 | Primary action and selection |
| Accent soft | #29294A | Selected backgrounds |
| Success | #36B887 | Completed/saved |
| Warning | #E6AD55 | Caution |
| Error | #E36D75 | Failure/destructive feedback |
| Divider | #303744 | Separators |

- Spacing scale: 4, 8, 12, 16, 20, 24, 32 dp.
- Corner radius: 8 dp compact controls, 12 dp cards, 16 dp sheets, 20 dp large panels.
- Touch targets: at least 48 × 48 dp, including icon-only actions.
- Typography: 12sp metadata, 14sp controls, 16sp body, 20sp section title, 24–28sp page title.
- Icons: consistent 20–24 dp outline set; pair unfamiliar icons with labels.
- Motion: 120–220 ms for small transitions; subtle easing, no distracting looping animation.
- Respect Android font scaling, display cutouts, system bars, and edge-to-edge insets.

## 4. Screen specifications

### 4.1 Home
Header: NEXORA Studio wordmark, profile/settings shortcut only if implemented.

Main actions:
- Large New project button.
- Secondary Quick edit action.
- Recent projects list with thumbnail, title, last edited time and duration.
- Empty state: one sentence explaining how to start, plus New project action.

Project card actions: open, rename, duplicate, export, archive, delete. Destructive actions require confirmation. Long-press must not be the only way to discover actions.

States: loading skeleton; first-run empty; no recent projects; storage permission unavailable; media provider unavailable; project list error with retry.

### 4.2 Media import
- Use Android Photo Picker first; use Storage Access Framework for supported files/folders when required.
- Tabs or filters: Videos, Photos, Audio, Files (only show supported categories).
- Thumbnail grid with clear selected state and selected-item count.
- Multi-select, preview before adding, sort by recent/name/duration, and cancel.
- Show unsupported/corrupt media with a useful reason; never silently skip.
- Keep granted URI permissions where supported; copy media into managed storage only when necessary and explain storage impact.
- Provide import progress and cancel action for long operations.

### 4.3 Editor workspace

Top bar:
- Back/project title with rename.
- Undo and redo with disabled states.
- Save indicator (Saving / Saved / Local).
- Export button as the visually strongest top-level action.

Preview:
- Centre video preview in a stable aspect-ratio frame.
- Fit/Fill toggle, play/pause, current time and total duration.
- Neutral preview background; avoid decorative chrome.
- Canvas selection handles appear only for transformable layers.
- Pinch to zoom preview; drag to reposition selected overlay; reset transform available.

Timeline:
- Horizontal, scrollable timeline with visible time ruler.
- Video track and separate audio, text, overlay tracks as supported.
- Clip thumbnails with readable boundaries and selected outline.
- Playhead remains visually fixed while timeline scrolls.
- Drag handles for trim; split at playhead; move clips only when drag starts on clip body.
- Snap feedback at clip edges and playhead.
- Zoom timeline with pinch and accessible plus/minus controls.
- Keep selected clip visible after operations.
- Timeline horizontal scrolling must not steal vertical gestures from tool panels.

Contextual tool dock:
- Nothing selected: Add media, Audio, Text, Overlay, Canvas.
- Video selected: Trim, Split, Speed, Crop, Volume, Adjust, Replace, Delete.
- Audio selected: Volume, Fade, Trim, Split, Noise reduction (only if implemented), Delete.
- Text selected: Edit text, Font, Style, Animation, Duration, Delete.
- Overlay selected: Transform, Opacity, Blend (only if implemented), Animation, Delete.
- Use a horizontally scrollable labelled tool row; keep primary actions visible.

Editor interaction rules:
- Single tap selects; second tap on text opens text editing.
- Long-press clip opens a compact action menu, but all actions also exist in the contextual dock.
- Undo/redo applies to editing operations, not preview playback.
- Show snackbar after split, duplicate, delete and successful save.
- Provide an undo opportunity after deletion.
- Do not trigger destructive operations from a single accidental swipe.

### 4.4 Tool panels
All panels use the same structure: title, close/back, main control, numeric value where meaningful, reset, and Apply/Done only when staged changes are necessary.

- Trim: start/end handles, duration readout, frame-accurate step where supported.
- Split: split at current playhead; disabled if playhead is outside selected clip.
- Speed: presets plus precise slider; show resulting clip duration; preserve audio pitch only if supported.
- Crop/Canvas: Original, 1:1, 4:5, 9:16, 16:9; fit/fill and position reset.
- Volume: slider, mute, numeric percentage, fade in/out if implemented.
- Adjust: brightness, contrast, saturation, temperature and highlights/shadows only when render pipeline supports them; reset each control and reset all.
- Text: input field, font family, size, colour, background, alignment, stroke/shadow only if supported; keyboard-safe layout.
- Audio: import, waveform when available, trim, volume and fades.
- Transitions/effects: show only implemented effects; duration control; preview before commit.
- Keyframes: visible keyframe markers and clear add/remove controls; never display a fake feature before engine support exists.

### 4.5 Export
- Export sheet includes resolution, frame rate, quality/bitrate preset, estimated file size when reliable, destination and available storage.
- Default to source-compatible settings when possible.
- Offer 720p / 1080p / higher resolutions only when device and pipeline support them.
- Do not promise 4K, 60 fps, HDR or a codec unless verified on device.
- Show clear progress, percentage, cancel action and background behavior.
- Prevent duplicate export taps while rendering.
- On success: show saved location, preview/open, share and return to editor.
- On failure: retain project, show actionable reason, allow retry with safe settings.
- Never report success until output file exists and can be opened/validated.

### 4.6 Projects and recovery
- Store project metadata, timeline edits, asset references, canvas settings and export preferences separately from original media.
- Use Room for structured project metadata and a versioned serializable project document for timeline state.
- Autosave after meaningful edits with debounce; flush on lifecycle pause and before export.
- Keep a recovery checkpoint before risky migration or project rewrite.
- Handle missing media with Relink, Remove from project and Cancel options.
- Project migration must be versioned and tested with older project fixtures.
- Deleting a project must not delete source media unless the user explicitly chooses that behavior.
- Include duplicate-project workflow and safe archive/delete confirmations.

### 4.7 Settings
- Export defaults: resolution, FPS and quality.
- Performance: Auto / Battery saver / Performance, with clear explanation.
- Storage: cache size, clear cache, project storage and media locations.
- Appearance: system / light / dark.
- Haptics and sound feedback.
- Privacy: explain local processing and network access accurately.
- About: app version, licences, help and user-initiated diagnostics export.

## 5. Component library
Create reusable Compose components with consistent states:
- NexoraTopBar
- PrimaryActionButton, SecondaryActionButton, IconActionButton
- ProjectCard, RecentProjectRow, EmptyState, ErrorState, LoadingSkeleton
- MediaGridItem, MediaSelectionBar, ImportProgressRow
- PreviewCanvas, PreviewControls, AspectRatioFrame
- TimelineRuler, TimelineTrack, TimelineClip, TimelinePlayhead, TrimHandle
- ContextToolDock, ToolPanelScaffold, ValueSlider, PresetChip
- ExportSettingsSheet, ExportProgressView, ExportResultView
- ConfirmActionDialog, UndoSnackbar, PermissionExplainer

Components expose state and callbacks rather than owning project business logic. Keep visual components previewable in isolation.

## 6. UI state and architecture
Recommended separation:
- UI: Jetpack Compose screens and reusable components.
- Presentation: ViewModels, immutable UI state and one-shot UI effects.
- Domain: project, clip, track, transform, export and editing use cases.
- Data: Room repositories, project serializer, media URI resolver and export repository.
- Engine boundary: media operations behind interfaces so UI does not depend on a specific renderer.

Rules:
- Use unidirectional data flow: state down, events up.
- Represent loading, content, empty and error states explicitly.
- Keep long-running work off the main thread.
- Do not store Activity, View or Context in persistent project models.
- Use stable IDs for projects, clips and tracks.
- Make timeline edits deterministic and serializable.
- Use a single source of truth for playhead and selected item.
- Keep playback state separate from edit history.
- Add unit tests for reducers/use cases and UI tests for key flows.

## 7. Accessibility and localization
- All controls have meaningful content descriptions.
- Provide labels for icon-only actions and announce export progress.
- Do not communicate selection or errors by colour alone.
- TalkBack focus order: top bar → preview → timeline → tool dock.
- Support large text without clipping; allow panels to scroll.
- Respect reduced-motion preferences where practical.
- Use string resources for every visible label and error.
- Malay and English wording must be natural, consistent and concise.
- Avoid hard-coded text in composables.

## 8. Performance and reliability
- Use lazy lists/grids for project and media collections.
- Generate thumbnails asynchronously and cache them with bounded memory.
- Avoid decoding full-resolution frames for timeline thumbnails.
- Keep timeline rendering efficient for long projects.
- Release player/codec resources on lifecycle transitions.
- Adapt preview quality under thermal or memory pressure without silently changing export quality.
- Handle rotation, process death, low storage, permission revocation, corrupt media and unsupported codecs.
- Never block UI while scanning media or rendering.
- Add diagnostics for failures without collecting private media content.

## 9. UX acceptance checklist

### Navigation
- [ ] New project and Quick edit are discoverable from Home.
- [ ] Back navigation never silently discards edits.
- [ ] Editor has no distracting Home navigation.

### Editing
- [ ] Import supports multi-select and clear failure states.
- [ ] Preview aspect ratio is stable.
- [ ] Timeline gestures are predictable and do not conflict.
- [ ] Trim, split, move, delete and undo behave consistently.
- [ ] Tool dock changes based on selected item.
- [ ] Unsupported tools are hidden or clearly marked unavailable.

### Persistence
- [ ] Project survives app close/reopen.
- [ ] Autosave status is visible.
- [ ] Process death recovery restores last checkpoint.
- [ ] Missing source media is recoverable.
- [ ] Deleting a project does not unexpectedly delete original media.

### Export
- [ ] Settings reflect actual device capability.
- [ ] Progress and cancellation work.
- [ ] Success is verified against a real output file.
- [ ] Failure leaves the project intact.

### Quality
- [ ] No clipped text at common phone sizes and large font scales.
- [ ] All touch targets meet minimum size.
- [ ] TalkBack can navigate core flows.
- [ ] No placeholder action looks like a working feature.
- [ ] UI tests cover Home → Import → Editor → Save → Export.

## 10. Implementation order
1. Design tokens, navigation shell and reusable component library.
2. Home, Projects, empty/loading/error states.
3. Media import and permission handling.
4. Editor shell, preview and timeline interaction.
5. Contextual tool dock and implemented editing operations.
6. Project persistence, autosave, undo/redo and recovery.
7. Export settings, progress, validation and share.
8. Accessibility, localization, performance and regression testing.

## 11. Definition of done
A screen is not complete merely because it renders. It is complete when:
- all visible controls have real behavior or are clearly disabled;
- loading, empty, error and success states are designed;
- state survives relevant lifecycle changes;
- accessibility labels and string resources exist;
- the screen works on narrow and large Android phones;
- automated tests pass for critical interactions;
- the actual build is verified.

**Important:** This specification defines the target experience. It does not imply that editing-engine features, export, or an APK are implemented until source code and CI/build results verify them.
