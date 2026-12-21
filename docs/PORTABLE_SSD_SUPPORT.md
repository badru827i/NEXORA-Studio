# NEXORA Studio — Portable SSD / USB-C External Storage Support

## Goal
Support portable SSDs connected to Android phones through USB-C OTG/USB host mode. Treat external storage as a first-class media source and export destination, while keeping the app stable when a drive is slow, disconnected, or unsupported.

## User-facing features
- External Storage screen showing connected USB drives, volume label, filesystem when available, capacity, free space, read/write availability, and connection state.
- Import video, audio, image, subtitle, LUT, and project package directly from an SSD using Android Storage Access Framework (SAF).
- Edit source media in place where the editing pipeline can seek/read it reliably; do not silently copy full originals to internal storage.
- Optional proxy workflow: create lower-resolution proxies on SSD or internal cache, edit smoothly, and render from originals.
- Export final video directly to a user-selected SSD folder through SAF.
- Batch conversion and render queue with output destination per job.
- Save project packages/backups to SSD and reopen them later.
- Keep project metadata and recovery journal safely in app-private storage by default; support portable project packages with a manifest and media references. Avoid keeping a live SQLite database directly on removable media.
- Remember user-selected folders using persistable URI permissions where Android and the provider allow it.
- Relink missing media when a previously used SSD is reconnected; match by stored URI, relative path, file name, size and metadata, with user confirmation when ambiguous.
- Show a clear connected/disconnected state and a safe-eject reminder.

## Android implementation
- Use Android USB host detection and Storage Access Framework: ACTION_OPEN_DOCUMENT, ACTION_OPEN_DOCUMENT_TREE, ContentResolver, and persistable URI permissions. Do not assume a raw filesystem path.
- Work with content URIs and ParcelFileDescriptor / streams; do not assume all external drives expose normal filesystem paths.
- Check read/write capabilities before enabling operations.
- Support USB mass-storage volumes exposed by Android. Filesystem compatibility (exFAT, FAT32, ext4, NTFS) depends on Android version, device vendor/kernel, and installed filesystem support; detect actual mount/provider availability and never promise universal compatibility.
- FAT32 has a 4 GiB per-file limit; explain this when a user chooses a destination that cannot store a large export.
- Handle USB-C OTG adapter, cable, power and device host-mode limitations. Some SSDs may require more power than the phone can provide; show actionable troubleshooting.
- Keep I/O off the main thread. Use bounded buffers and random-access support where possible; media demuxers/decoders may need seekable descriptors.
- If a SAF provider cannot supply reliable seekable access for a codec pipeline, offer an explicit Copy to working storage option with estimated space and progress.
- Check free space before proxy generation, render and project packaging. Recheck during long operations.
- On disconnect, pause/cancel safely where possible, preserve project state, mark affected assets offline, and never report a successful export until the output is finalized and validated.
- Write output to a temporary file in the destination, finalize and validate it, then rename/publish where provider support allows. If atomic rename is unavailable, use a clearly named partial file and clean it after failure.
- Flush/close descriptors and provide eject guidance before the user unplugs the drive.

## Performance and reliability
- Add storage benchmark/read-write probe only as an optional, user-approved test; do not benchmark by writing large files without permission.
- Show measured read/write speed as approximate and do not guarantee editing performance from the USB specification alone.
- Use adaptive proxy resolution and preview quality based on measured throughput, decoder support, RAM and thermal state.
- Do not load whole source videos into RAM.
- Handle drive removal during import, playback, autosave, proxy generation, conversion and export.
- Avoid concurrent writes to the same destination file.
- Keep a small internal recovery record so unplugging the SSD does not corrupt the project database.
- Add logs that omit private media contents and sensitive filenames where possible.

## UI screens and states
1. Storage hub: Internal storage / Connected SSD / Recent drives.
2. Drive details: volume name, filesystem if known, capacity, used/free, read/write status.
3. Media browser: folders, sort, search, preview, multi-select import.
4. Project location: internal project with SSD media references, or portable project package.
5. Export destination picker: internal / SSD folder.
6. Drive unavailable dialog: reconnect, relink, choose another location, or work offline.
7. Low-space warning: required estimate, available space, free-up or choose another destination.
8. Safe removal guidance: finish/stop active operations, close handles, then disconnect.

## Acceptance tests
- Import large video from USB SSD without copying the original by default.
- Seek repeatedly through the source and preview timeline without corrupt reads.
- Save project metadata, close app, reconnect SSD, and relink assets.
- Export a long file directly to SSD and verify duration, resolution, stream count, audio sync and readability.
- Disconnect SSD during import and during export; app must fail safely and preserve project state.
- Test low storage, read-only drive, revoked SAF permission, unsupported filesystem and FAT32 file-size limit.
- Verify behavior on at least two Android device/OS combinations and multiple SSD enclosures/cables.
- Confirm the UI never claims SSD support is active when the device has not mounted or granted access to the drive.

## Definition of done
Portable SSD support is complete only after end-to-end tests on real Android phones and USB-C SSDs pass. A visible drive picker alone is not sufficient.