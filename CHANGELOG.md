# Changelog

## 0.30.1 — 2026-12-16

### 🐛 Fixes

- Opening a review whose last snapshot is many commits behind no longer hangs on "Computing delta…". Landed commits are scanned only when some comment still needs handing off to them, and only for that comment's files.

**Installation:** platform certificates/notarization are not included. If macOS blocks the downloaded app, use **System Settings → Privacy & Security → Open Anyway** after the first launch attempt. Windows may show SmartScreen; use **More info → Run anyway** if you trust this release. In-app updater packages are separately signed and verified.

## 0.30.0 — 2026-11-25

### 🚀 New Features

- **Comments on lines that aren't adjacent** — while a comment's editor is open in a file, `+` and drags there add their lines to that comment instead of starting another, and deleted lines join it as well. The editor stays under the lowest selected line. Pressing `+` on a selected line takes it back out; taking out the last line asks before deleting a comment that has text.
- **Sort repositories by dragging, or automatically** — a sort menu beside "Add repo" in the launcher and the ⌘K palette, mirrored by "Sort repos by" in Settings → General. Manual order is the default: drag a repo header to move its group; the order is shared by every window. Recent activity and Name are the automatic alternatives, and a drag in either of them switches to Manual. In the ⌘K frame the current review's repository stays first.
- **Main worktree on top of its repository group** — outside search, the main checkout leads its group instead of drifting among the worktrees by recency.

### 🔧 Changes

- A comment can now name every selected run where it is handed to an agent: `path:1,5 (deleted: old side 9)`, followed by separate `deleted` and `current` snippet blocks. The comments list locates such a comment as `L1, 5 · old 9`.
- A drag from the gutter or `+` selects every row it passes, deleted lines included, instead of the lines of one side only.
- In the split view, the lines a multi-line comment covers are marked on added and deleted lines too.

### 🐛 Fixes

- An open comment editor keeps its text when its file scrolls out of view and back.
- Tooltips close as soon as the pointer leaves their trigger, and open on keyboard focus only when reached with Tab.
- The `+` button's tooltip no longer jumps to the corner while it fades out.
- Inside the Ignored group, folders no longer overlap after a tree refresh and no longer fold together with their twins in the main tree.

**Installation:** platform certificates/notarization are not included. If macOS blocks the downloaded app, use **System Settings → Privacy & Security → Open Anyway** after the first launch attempt. Windows may show SmartScreen; use **More info → Run anyway** if you trust this release. In-app updater packages are separately signed and verified.

## 0.29.0 — 2026-11-16

### 🚀 New Features

- **Embedded terminal** — open a resizable bottom panel with Ctrl+` and run a shell in the current review worktree. Hiding the panel keeps the session running; restarting or killing a running shell asks for confirmation.
- **Configurable terminal shell** — choose a shell in Settings → General (for example, `nu` or `pwsh`). Leave it blank to use PowerShell on Windows or your login shell elsewhere. The terminal follows the app theme and code font.

### 🐛 Fixes

- Terminal process trees are cleaned up when their review window closes or reloads, or the app exits, so child processes do not remain running after their session ends.
- Windows uses the system ConPTY instead of picking up a conflicting `conpty.dll` from PATH, avoiding slow shell startup with tools such as WezTerm installed.

**Installation:** platform certificates/notarization are not included. If macOS blocks the downloaded app, use **System Settings → Privacy & Security → Open Anyway** after the first launch attempt. Windows may show SmartScreen; use **More info → Run anyway** if you trust this release. In-app updater packages are separately signed and verified.

## 0.28.0 — 2026-11-16

### 🚀 New Features

- **Repository-grouped worktree picker** — worktrees are grouped by repository, with an option to narrow the picker to one repository and search within it.

### 🔧 Changes

- **Faster working-tree change detection** — changed paths are discovered through the Git CLI, and untracked directories are listed without enumerating every file so Git's untracked cache can apply.

### 🐛 Fixes

- Toggle groups retain their on/off state when wrapped in tooltips.
- Shell and JavaScript module scripts use LF line endings on checkout, including Windows builds.

**Installation:** platform certificates/notarization are not included. If macOS blocks the downloaded app, use **System Settings → Privacy & Security → Open Anyway** after the first launch attempt. Windows may show SmartScreen; use **More info → Run anyway** if you trust this release. In-app updater packages are separately signed and verified.

## 0.27.0 — 2026-11-08

### 🚀 New Features

- **Only test files** — choose All files, Exclude tests, or Only tests from one shared file-type filter in the toolbar and Settings → General. The choice applies to both panes, search, file counts, folder actions, and totals without changing saved viewed marks. Existing Hide tests preferences carry over automatically.

### 🔧 Changes

- **Compact, responsive review toolbar** — comparison mode and base-branch selection share one menu. File type stays visible; secondary actions, layout selection, editor, and Settings live under More actions. Refresh and Copy remain directly accessible, with existing keyboard shortcuts preserved.
- **Content-sized repository picker** — short repository names no longer stretch into a wide empty field. Branch names and Copy for agents remain visible at the minimum review-window width instead of hiding while space is available.

### 🐛 Fixes

- Opening Settings from More actions keeps keyboard focus inside the dialog. CLI installation actions support keyboard navigation and retain pending results and manual-install instructions when the menu closes.
- Empty filtered reviews explain what is hidden and offer a reset. Jumping from a comment reveals its file when the current file-type filter excludes it.

**Installation:** platform certificates/notarization are not included. If macOS blocks the downloaded app, use **System Settings → Privacy & Security → Open Anyway** after the first launch attempt. Windows may show SmartScreen; use **More info → Run anyway** if you trust this release. In-app updater packages are separately signed and verified.

## 0.26.0 — 2026-11-07

### 🚀 New Features

- **Hide test files** — a flask toggle in the review toolbar (also in Settings → General) hides conventional test filenames and files under `test/`, `tests/`, and `__tests__/`. Both panes, tree/list search, file and viewed counts, folder totals, and +/− totals update together; folder checkboxes act only on visible files. Viewed marks stay saved and return when tests are shown again. The choice persists and syncs between windows; a crossed-out flask indicates hidden tests without changing the existing active/inactive colors.

### 🔧 Changes

- **More compact Refresh button** — the pending-changes button no longer displays its shortcut badge. The tooltip and Cmd/Ctrl+R shortcuts still work.

### 🐛 Fixes

- **Keep the next changes visible after marking a file Viewed** — collapsing a large card keeps its header at the top with the next file below; hiding it reveals the next surviving file from its start. Scroll is captured before the browser clamps the shrinking pane, and virtualization updates immediately instead of leaving a blank area. Reviewing later code keeps its position, including when async measurements change other card heights at the same time.
- **Filtering a deeply scrolled file tree no longer leaves it blank** — the virtual window is clamped to the remaining rows immediately. Filtering every file keeps the sidebar header and search visible, with a clear empty state and a way to show tests again.

**Installation:** platform certificates/notarization are not included. If macOS blocks the downloaded app, use **System Settings → Privacy & Security → Open Anyway** after the first launch attempt. Windows may show SmartScreen; use **More info → Run anyway** if you trust this release. In-app updater packages are separately signed and verified.

## 0.25.0 — 2026-11-02

### 🐛 Fixes

- **Blank diff cards under fs-watcher storms** — a tool rewriting files inside a nested-ignored directory every second (Godot's `.godot/` cache is the known case) starved per-file diff loads until cards sat empty. Three layers were at play, all fixed: the watcher now applies every ignore rule git does (nested `.gitignore`s, `.git/info/exclude`, the global excludes file) via libgit2, so ignored churn never fires; concurrent fetches that pile onto a snapshot build invalidated mid-flight now share that build's result instead of each rebuilding the whole repo one at a time; and switching the compare base (`vs dev` → `vs main`) now refetches — the pane kept asking the old base, so files only in the new diff failed as "not in diff".
- **Failed diff cards show the error + Retry** — a fetch that rejected used to leave its card blank forever with no message and no retry. It now renders a fixed-height error row (the message, in the app log too) with a Retry button; Refresh and scrolling away-and-back retry as well.

### 🚀 New Features

- **Persistent app log** — the app writes `delta-review.log` to the OS log directory (`~/Library/Logs/com.snatvb.delta-review/` on macOS) with a `started vX.Y.Z` line at launch. Snapshot rebuilds, failed or slow per-file diff fetches (>2s), and frontend-only failures land there together, so "the card is empty again" is diagnosable after the fact.

## 0.24.0 — 2026-10-24

### 🚀 New Features

- **"Binaries & giant diffs last" setting** — the partition that moved binary and giant-diff files to the end of the diff pane is now an opt-in (Settings → General), not always-on. The new default is plain tree order: cards never reshuffle as summaries update, which used to make the pane's scroll jump mid-review. Turned on, readable diffs come first again — binaries and giants move to the end (still ahead of the ignored group), each group keeping tree order. The preference persists across reloads and syncs live between open windows.

### 🔧 Changes

- **The comments list is a floating panel now** — opening it no longer makes the diff pane resize: the index appears over the diff's right side as a rounded card with a border and soft shadow, inset 12px from the pane's edges. Open/close animates only opacity and position — compositor properties — so the virtualized diff underneath is never re-laid-out mid-animation; the old in-flow panel animated its width every frame, which read as lag on large reviews. Drag-to-resize and the persisted width are unchanged.

## 0.23.0 — 2026-10-20

### 🚀 New Features

- **Hide ignored files from the diff pane** — the tree's "Ignored (N)" group row carries an eye toggle at its right edge: on, the diff pane skips the ignored files' placeholder cards entirely, while the tree keeps the group (and the toggle), so what's hidden stays discoverable. The choice persists across reloads and newly opened review windows, and syncs live between open windows. A review where every file is ignored shows a centered note with a one-click "Show ignored files" instead of a blank pane.

## 0.22.1 — 2026-10-14

### 🐛 Fixes

- **Worktrees open correctly on Windows** — every path the app handles now passes through one canonicalizer (dunce: no `\\?\` verbatim prefix, no trailing separator, native separators) instead of a mix of libgit2's `workdir()` form, git's forward-slash worktree metadata, and Rust's verbatim `canonicalize` output. That mix is what made a Windows picker click on a worktree resolve to (or collide with) the main repository, and left registry-fed opens handing libgit2 paths its realpath layer doesn't accept.
- **A running app's picker stays live** — the backend now emits `registry:changed` whenever the registry is written (repo imported, review opened/saved/deleted), and every picker refetches on it. Previously the list only refreshed on webview focus events, which WebView2 on Windows doesn't reliably deliver on native window activation — so a freshly imported repo never appeared without an app restart.
- **Worktree rows resume their review** (all platforms) — the picker's review join compared paths as strings, but the stored review's path carries the trailing separator of libgit2's `workdir()` while the row's path doesn't, so a linked worktree's review (counts, resume, delete affordance) never joined its row; the join and the ⌘K palette's current-folder exclusion now compare folder identity. Duplicate registry entries for one repo no longer double every picker row.

## 0.22.0 — 2026-10-14

### 🚀 New Features

- **Comments on binary files + point pins on images** — binary compare cards now carry their comment threads (file scope, and one per image pin) instead of hiding notes no one ever saw. Images add point comments: pins anchored as x/y fractions of the side's natural dimensions, so they read identically at any preview scale or zoom; the lightbox gains a comment mode (arm it, click a spot), pins track pan/zoom across all compare modes, and the index and both agent exports carry the spot (`image x 30% y 62%`).

## 0.21.0 — 2026-10-02

### 🚀 New Features

- **Base-branch picker** — choose what a review diffs against. Every local and remote branch is listed with ahead/behind counts against HEAD, tip subject and recency, and the fork-point suggestion stays pinned at the top when detection has an answer. The choice becomes a repo-wide strategy (all worktrees), persisted in the registry: `auto` keeps fork-point detection, `branch` always compares against the picked branch.
- **Backend-owned self-updater** — the update check and download now live in the backend, so a download keeps transferring no matter which window closes, and every window sees the same live state. Settings gains an auto-download preference, and the About page shows update status. The automatic check runs at most once per app run; manual checks re-run freely.

### 🔧 Changes

- **Unviewed-only +/− totals** — the file panel header's counter can count only files not yet marked viewed (Settings → General → "Unviewed-only totals", off by default). Clicking the counter toggles the mode; a tooltip names what was excluded.
- **Folder +/− rollups** — folders sum the +/− of their reviewable descendants, with exact numbers in the tooltip; viewed files are skipped in unviewed-only mode.
- **Compacted counts** — counts ≥10,000 render as "17k" everywhere (header, rows, folders), with full precision kept in tooltips; the header no longer overflows on narrow panels.
- The Rust toolchain is fully green: `cargo clippy --all-targets` at zero warnings and the whole `src-tauri` crate rustfmt-formatted — both are gates from here on.

### 🐛 Fixes

- Folders lost their checkbox and +/− rollup entirely when ignored files shared their path — the Ignored group's replay of folder paths overwrote the real subtree aggregates.

## 0.20.0 — 2026-10-01

### 🚀 New Features

- **Full-window image lightbox** — click an image preview (or its expand button) in a binary compare to open a full-window viewer with no second fetch: cursor-anchored wheel/pinch zoom, fit/100% on double click, drag pan, `+`/`-`/`0`/`1` keys, Esc/back/stage-click to close. Two-sided changes get compare modes — 2-up on a shared scale, swipe divider, onion-skin opacity, pixel-difference blend — plus checker/dark/light backdrops and captions with natural dimensions and byte sizes.

### 🔧 Changes

- **The app is now "Delta Review"** — the spaced name shows everywhere the user looks: the macOS bundle name (menu bar, About, ⌘-Tab), window titles, the launcher wordmark, the Settings About page, and the Windows installer strings; DMG/installer artifacts are named accordingly. Identifiers are deliberately unchanged (bundle id `com.snatvb.delta-review`, the `DeltaReview` binary, the `dr` CLI), so settings, reviews, and recents carry over as-is.
- **Moving from ≤0.19.0:** the in-app updater replaces the app in place, so an updated install keeps its old `delta-review.app` folder name while working identically — install fresh from the DMG for the new name in Finder, and re-point the `dr` symlink if you installed the CLI (its path changed with the bundle).
- Release plumbing survives spaces in artifact names: updater URLs in `latest.json` percent-encode them, and the build's artifact collector no longer word-splits glob patterns.

### 🐛 Fixes

- **Traffic lights sit where they were configured** — the macOS window buttons were silently reset to system defaults by the first AppKit titlebar relayout, leaving them visibly off-center above the toolbar. Every window now re-applies the inset itself: the 14pt buttons center exactly in the 48px toolbar, and the close button's left edge aligns with the file-tree content inset, surviving resizes and fullscreen.

## 0.19.0 — 2026-09-30

### 🚀 New Features

- **SVN repositories (v1: uncommitted reviews)** — open an SVN checkout and review uncommitted changes, fully offline: change lists, old sides from BASE, deleted directories expanded, binary BASE sides pinned into served snapshots. Requires the `svn` CLI — when the app can't find it, the error lists every PATH entry scanned plus the Homebrew/MacPorts defaults. Detection prefers `.git` (git-svn checkouts open as git); rules and v1 limits in [docs/svn.md](docs/svn.md).
- **Folder-level "viewed" checkboxes** — every folder row carries the standard tri-state checkbox: all/some/none viewed at a glance, and one click marks or clears the whole subtree.
- **Delta Ignore grows two layers** — a global ruleset that applies to every repository (the home for common offenders like codegen output) and per-checkout local rules in `.git/info/deltaignore` (git's `info/exclude` slot), on top of project `.deltaignore`. A bad line is now skipped instead of disabling every rule.

### 🔧 Changes

- **Settings is now a wide sidebar dialog** — near-full-width, with sections: General, Appearance (theme, code fonts), Delta Ignore, and a new About page (version, repo links, credits). The chosen section persists across opens, and the app version is injected at build time.
- The terminal CLI is now **`dr`** (short for delta-review; `dr-dev` for the debug build); installing from the app also removes a legacy `delta-review` shim symlink when it pointed at this app.
- **Analytics are dormant** — nothing is collected or sent, and the Settings toggle is gone. The pipeline stays in the tree behind a fork-owned build-time key so it can be revived later.
- Attribution: Andrei Avsenin is credited as fork co-author alongside upstream author Dario Ielardi (LICENSE, README).

### 🐛 Fixes

- **Image previews no longer queue behind the diff cache lock** — the first request after a watcher invalidate rebuilt the whole-repo snapshot while holding one global mutex (~2s on a 2540-file repo vs ~1.2ms hot). Snapshots now build off-lock, and an unchanged image keeps its URL across refreshes so it stays cached.
- **Windows MSI repaired** — 0.18.0 aborted the install with `Could not open key: UNKNOWN\Software\delta-review` (wixl passed WiX's HKMU through as an invalid registry hive; HKLM is correct for a per-machine install). Its shortcut also still pointed at the pre-rename `Delta.exe`.
- **Linux: the CLI works end-to-end** — a cold start used to fail with `could not launch delta-review` (it shelled out to the macOS-only `open -b`); it now relaunches the app binary detached, AppImages included. The socket moved to the XDG data dir, and a second GUI instance no longer steals the first one's socket.

## 0.18.0 — 2026-09-30

The fork gets its own identity: the app is now **delta-review** (identifier `com.snatvb.delta-review`, binary `DeltaReview`, CLI command `delta-review`). Up to and including 0.17.0 it still carried the upstream name and bundle ID (`Delta` / `com.darioielardi.delta`).

**Moving from 0.17.0:** your data (reviews, recents, settings, window state) migrates automatically on first launch — the old directory is copied, not moved, so rolling back stays possible. Install this release fresh from the DMG/installer and remove the old `Delta` app; don't rely on the in-app updater across the rename (a differently-named bundle replaces the old one). The CLI command is now `delta-review` — reinstall the shim from the app and remove the old `delta` symlink if you had one. The updater, its signatures, and the release feed are unchanged.

### 🚀 New Features

- **Copy a comment for an agent** — location (`path:line-range`), anchored snippet, and body, no headers — from the inline thread and the comments panel.
- Files: file-type icons; status moves to letters in the counts cluster.

## 0.17.0 — 2026-09-30

First release from the [snatvb/delta-review](https://github.com/snatvb/delta-review) fork. Packages are built locally, without CI: an **unsigned** macOS DMG (Apple silicon), **Windows x64** NSIS and MSI installers, and **Linux x86_64** `.deb` / `.AppImage` packages. The in-app updater now tracks this fork's releases.

Installing unsigned builds: on **macOS** right-click the app and choose *Open* the first time; on **Windows** pass SmartScreen via *More info → Run anyway*; on **Linux** install the `.deb` (`sudo apt install ./Delta_0.17.0_amd64.deb`) or `chmod +x` the `.AppImage` and run it.

### 🚀 New Features

- **Windows support**: the app builds and runs on Windows, opens review windows without deadlocking, and shows correct shortcut-modifier glyphs.
- Inline editing: edit a single line inline or the whole file in an overlay editor.
- Review flow: opening a review on the uncommitted changes is now the default, with progress feedback while a diff-mode switch computes.
- Picker: delete a recent review straight from its row; a repository that can't be opened now says why.
- Settings: toggle change detection (auto-refresh) and per-branch review windows; added an update-check toggle and a clearer per-branch setting description.
- `.deltaignore`: exclude generated files from reviews (like `.gitignore` syntax).
- Reviews: comments left on working-tree files are handed off to the commits that land those files.
- Diff: syntax highlighting for **GDScript** and **RON**; GDScript call sites are colored like Rust's invoke rule.
- Diff: render binary files with sizes and GitHub-style image compares; image previews stream over a URI scheme instead of base64 and are capped at 16 MiB.
- Diff: the `+` button now supports drag ranges, and a line never gets duplicate comments; selected text highlights its same-file occurrences.

### 🔧 Changes

- Diff: binaries and giant diffs are ordered after readable files.
- Workspace: a manual refresh is always offered, and the Refresh spinner spins through the whole reload.
- Performance: much faster review open on large repos; files of 2 MB or more are hidden.
- Performance: the commit list is paged instead of loading the whole branch.
- Performance: image previews load only near the viewport.

### 🐛 Fixes

- CRLF working-tree normalization and untracked-file line counts (Windows).
- Viewed marks are baselined against the snapshot the user actually saw.
- Acting on comments from the index works again; stale threads stay read-only.
- Binary cards are served from the cached snapshot.
- The window header is inset for traffic lights only on macOS.
- UI: wheel scroll no longer sticks on clipped elements; controls show a pointer cursor and visible hover/press states.
- Theme: dark-mode strings have their own color; the `propertyName` token is themed so RON files read as highlighted; loading spinners keep running under `prefers-reduced-motion`.

## 0.16.6 and earlier

See the [upstream releases](https://github.com/darioielardi/delta/releases) of [darioielardi/delta](https://github.com/darioielardi/delta).
