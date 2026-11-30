# Captrain project
Author: Nitish

Source of truth: PLAN.md with Nitish's 14 October reference and requested screenshot workflow corrections below. Windows 11 x64, Tauri 2, React and TypeScript, Rust native ownership. Screenshots, saved web links and local video recording.

## Recording architecture and recovery

Rust owns the recording transaction and process lifetime. A Windows x64 .NET Framework 4.8 helper uses pinned MIT-licensed ScreenRecorderLib 7.0.1: Windows Graphics Capture, D3D11 texture composition and scaling, WASAPI audio and Media Foundation H.264/MP4 encoding. The helper exists only while enumerating devices or recording. React receives configuration and bounded status messages, never video frames. The app does not loop the screenshot CPU/PNG path for recording. The helper requests hardware encoding and retains encoder throttling. **Actual hardware transform selection is not verified; Windows may choose software.** Frame pacing, memory, encoder choice, text quality, HDR/SDR behavior, camera/audio synchronization and sustained 1080p60/1440p60/4K performance remain hardware acceptance checks. No zero-drop or universal no-lag guarantee is claimed.

If the helper fails before reporting that capture is active, Captrain can retry once with software H.264 encoding and the same recording settings. Each attempt uses its own MP4 path so a retry preserves any partial file. If both attempts fail, the recording controls show the errors and the paths to any partial files. Unexpected helper exits include the Windows exit code when available.

The hardware encoder request uses variable bitrate and leaves low-latency encoding off. At 1080p60 the Standard, High and Maximum presets target about 12, 25 and 40 Mbps, respectively. High and Maximum can produce larger files. The software retry uses quality-based encoding with a separate quality level for each preset.

Recordings write fragmented MP4 directly into the private recordings directory. Only successful finalization commits library metadata. Failure, timeout, crash or metadata-write failure retains partial/unindexed files and reports their location; startup reports unindexed recordings without deleting or silently importing them. Fragmented files may still require manual repair after a crash. Export streams to a temporary file and atomically replaces the chosen destination; automatic exports use unique exclusive names. Neither export path buffers the entire video. All playback/export/delete requests resolve owned IDs in Rust.

The installer build first builds the helper and bundles its pinned recorder dependency, license and app-local Microsoft VC runtime DLLs. The helper uses the Windows-provided .NET Framework 4.8; no separate .NET runtime is shipped. Source development requires `npm run recorder:build` before recording. App/installer builds are run by Nitish or existing release CI, never implicitly by the agent.

## Native invariants

Dismissing the missing-capture-files warning persists locally across app restarts. Missing-file metadata remains preserved and unavailable captures stay hidden; other startup warnings are still reported.

Rust owns the shelf state machine and its single replaceable dismissal deadline, native placement/focus, capture transaction, shortcuts and serialized persistence. This consolidates dismissal with native focus and capture events rather than duplicating timers in React. Pure Rust state tests cover the same deterministic transition contract proposed for src/shelf/state.ts in PLAN.md. Temporary reveal uses show-without-activation and arms dismissal after frontend ready; manual open explicitly activates. Hover and holds pause dismissal; stale deadlines cannot close newer/manual state. Native deactivation collapses manual mode. Capture cancellation restores prior mode; capture completion never promotes temporary to manual. Tight native window bounds leave no large invisible click-catching surface.

One native transaction freezes a clean display after hiding app surfaces and synchronizing the compositor. Region selection uses physical pixels over the frozen display. Window selection uses eligible window rectangles and Windows Graphics Capture of the selected native window, never a desktop crop. PNGs and thumbnails commit before the atomic index replacement and notification. All file commands accept owned capture IDs. The frontend receives data URLs only for the visible page/preview. Export uses a native Save dialog and preserves the original.

Owned originals, thumbnails, metadata and settings stay in per-user local app data. Optional auto-saved copies use unique names and exclusive file creation in the native-selected Windows directory. A failed auto-save reports the error while retaining the committed library capture. The index migrates legacy flat history on its next mutation and atomically persists folder metadata and memberships together. Malformed metadata/settings are preserved and reported. No silent purge. Shortcut changes register new bindings transactionally and retain old bindings on conflict. Single-instance and tray reopen/exit are required.

## GitHub releases and updates

Release notes render GitHub-flavored Markdown in Settings. Raw HTML, embedded images and links outside HTTP/HTTPS are blocked in this remote content.

Match FB_rea's Windows release flow: every push to main/master builds a Windows x64 NSIS installer, assigns the base patch plus GitHub run number, and publishes a GitHub Release with generated notes. Upload the installer, signature and latest.json to a draft; validate the updater assets before publishing. Keep npm, Tauri, Cargo and both lockfile package versions synchronized in CI without committing version bumps.

Installed release apps check the public NitishMPD/Captrain GitHub feed 10 seconds after launch and every six hours. Settings provide status, release notes, progress, manual check, explicit download and explicit restart/install; the shelf shows an available/ready update notice. Development never fetches updates. Tauri's updater owns HTTPS, version comparison and signature verification. Only the shelf may invoke update commands. Installation shares capture/viewer exclusion and waits for active persistence; captures and local data survive application replacement. Store the signing private key outside the checkout and in the GitHub Actions secret, with only its public key in app configuration. No Windows Authenticode certificate is configured.

## Verification boundary

Folder-link validation rejects file-URL syntax violations before URL normalization can discard a host and reinterpret the target as a local drive. Canonical drive, UNC and localhost file URLs remain supported.

Development compilation and native tests authorized by Nitish for this implementation. Release builds, branches, pushes and deployment remain excluded. Native visual/focus/DPI/HDR and performance results must be recorded as measured or unverified, never inferred from browser checks.

## Google Drive cloud backup

Opt-in Google Drive backup uploads selected screenshots, web links and finalized videos directly to the connected user's private appDataFolder. No hosted Captrain service, separate account or remote web content. The app requires a Google Cloud Desktop OAuth client imported through a native picker; see docs/google-drive-setup.md and cloud/oauth-client.example.json. Each installation uses the same OAuth application and Google account to access the same backups.

Rust owns OAuth state/PKCE with a bounded loopback listener, Windows-user DPAPI credentials, serialized cloud operations, bounded resumable transfers, retry and additive restore. The shelf alone can invoke cloud commands. Network work and decode happen outside the library lock. Private local capture commits remain authoritative and independent of network availability. Background backup scans for selected changes every minute while the app runs; successful snapshots avoid redundant network scans until a library change, manual backup or restart. The persisted library is the retry source; transient errors do not mark a failed snapshot complete.

Screenshots and web links are selected by default, videos and existing history are opt-in. The upload cutoff is established at first connection when history is excluded; toggling history off establishes a new cutoff. Pause disables uploads. Uploaded records include an item's original bytes, sanitized metadata, optional organizational folder and SHA-256. Windows folder links, local paths/export state, PC folder memberships, credentials, device settings and thumbnails are excluded. Empty folders are not independently backed up. Thumbnails regenerate on restore. Credentials and cloud preferences never enter the cloud record.

Restore adds missing IDs and keeps existing items unchanged. Validate cloud IDs, timestamps, titles, filenames, folder references, web URLs, sizes, checksum and screenshot decode/dimensions before commit. Install same-volume staged originals without replacement, then atomically persist metadata; a failed index write removes only the new owned files. Never overwrite an unindexed file. Preserve completed restores if a later item fails, report the error and allow retry. Screenshot decoding is bounded to 256 MiB allocation and 32768 pixels per dimension. Corrupt local indexes block backup/restore without replacement.

Local deletion and disconnect retain cloud files. This is backup/restore, not full two-way sync, deletion propagation, version history or end-to-end encryption. Concurrent first uploads can produce duplicate cloud records; newest record metadata wins when restoring a missing ID. Conflicting bytes for one UUID fail rather than replacing either copy. Existing IDs are not updated automatically across PCs. Videos stream in 8 MiB chunks; interrupted requests query confirmed upload offsets, but sessions restart after app exit or a transfer exceeding token lifetime. Cancellation is cooperative between transfers/items. Crashed restore staging files are retained for manual inspection. Google quota, app testing/production policies and user revocation apply.

Cloud preferences and last successful backup live in cloud-settings.json; imported OAuth configuration and refresh tokens live in DPAPI-encrypted cloud-auth.bin under the private library root. Malformed cloud settings/credentials block cloud operations without blocking capture. Google setup and live acceptance steps are documented separately. No account was registered, connected or uploaded by source implementation.

### Cloud backup verification

Source checks passed: TypeScript typecheck; 9 focused cloud/backup tests including an interrupted-upload HTTP fixture; 15 library regression tests (2 overlap the cloud filter). Strict Clippy encounters existing unnecessary_map_or in shelf_window.rs, too_many_arguments in list_captures, and field_reassign_with_default in a shortcuts test. Clippy for library and tests passes with only those three lint categories excluded. No app, dev server, installer or release build was launched by the agent. Nitish's connected-account screenshot establishes successful Google sign-in; live item upload/download and cross-PC restore remain unverified. An Up to date message with existing history excluded does not prove that older captures uploaded. The redesigned cloud component passed typecheck and a browser layout check against the already-running development server with isolated sample status at 482px and 320px content widths; this does not verify native interactions or Google transfers.

## Public website

Captrain's public homepage is https://nitishmpd.github.io/captrain/, with privacy at /captrain/privacy/ and terms at /captrain/terms/. Static site source lives separately at D:\Nitish\Random\Code\Captrain-pages in NitishMPD/NitishMPD.github.io. The requested Sonnet 5.5 medium subagent published site commit 5db2815; public URLs returned HTTP 200. The site marks cloud backup as development functionality absent from the current installer. The website has no scripts or analytics. Google domain ownership and OAuth verification are separate from GitHub Pages publication. App source changes remain uncommitted and unpushed.

## Recording preferences and target countdown

Worker threads request the recording island and countdown windows so WebView2 creation can run outside synchronous UI callbacks.

Recording setup restores validated local preferences from recording-settings.json in the private library root. Changes are saved atomically and serialized; source type, display, quality, frame rate, resolution, cursor, countdown, enabled audio/camera devices and camera placement persist across setup sessions and app restarts. Native window handles are never persisted. Disconnected displays fall back to the shelf display or first available display. Unavailable remembered microphone/camera devices require choosing an available device or disabling that source; enumeration does not open capture devices.

The recording island is a separate content-protected `recording-island` webview. Rust creates it hidden, then shows it at the top centre of a display once the island reports its content size through `island_layout`. Rust owns which display it is on: `island_drag` follows the pointer and snaps to the release display, and `island_move` steps between displays in left-to-right order. The island may use the recording preference, target, device, state, start and control commands; the shelf and the island are the only callers. Window mode without a handle resolves the foreground-hook target in `start_recording`. Rust destroys the island only after a committed recording or an explicit close while idle. Every close goes through `dismiss_island`, which emits `island-leave` for the slide-out and destroys the window 260ms later.

Rust owns the three-second countdown. A capture-protected transparent window identifies and outlines the target display, including when the shelf is on another monitor. Window capture uses the display nearest the selected native window; Region uses its selected display. The countdown waits for its first rendered frame, supports Cancel/Escape, and is destroyed before compositor synchronization and recorder startup. Cancellation, failure and completion clean up the countdown window. Multi-monitor/DPI placement and actual capture exclusion require native acceptance checks.

Copy path resolves capture IDs in Rust and shares Show in Explorer's path selection: prefer an existing exported copy, otherwise the private original, rejecting missing files. This applies to screenshots, MP4s and saved .url shortcuts. Permanent PC folders copy their directory path by owned folder ID; organizational folders have no filesystem path.
