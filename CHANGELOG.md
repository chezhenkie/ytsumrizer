# Changelog

## Unreleased

### Changed

* The Rust toolchain channel switched from pinned 1.98.0 to stable in `rust-src/rust-toolchain.toml`, read by the CI workflows (rust.yml, bundles.yml).
* README.md and requirements.md now describe the toolchain as the stable channel.
* Documentation wording sweep repaired across README.md, agent-skill/SKILL.md and the specsheet files.

## 2.17.2

### Fixed

* Concurrent instances sharing an output folder no longer delete each other's partial downloads.
* Each run uses its own `<output folder>/.ytsumrizer-tmp-<pid>-<seq>` work folder and removes only that folder when it ends.
* The old shared `.ytsumrizer-tmp` was force-removed at every run end, so a second instance could fail with yt-dlp's `ERROR: unable to open for writing`.
* Two instances downloading the same URL at the same moment still race on the final output file.
* Menu, keys, settings schema (18 keys) and packaged selftest (186 checks) unchanged from v2.17.1.

## 2.17.1

### Changed

* Bundled md converter updated to foton-md-html-converter v1.10.2 on every platform.
* `bundles.yml` downloads all five per-platform builds, asserts their pinned digests and stages each under its platform name in `resources/` beside the two README images.
* The two README images now ship from `docs/` in the repository; the tracked Windows x64 converter was removed.
* An install updated in place keeps its old `resources/` until the bundle is reinstalled over it; `--update` still does not refresh `resources/`.
* Agent skill summary rules: read through caption noise without guessing unsupported names, numbers or claims; open with a one or two sentence overview after the source block.
* Agent skill summary rules: follow the video's own order with headings or bullets for long talks and plain paragraphs for short videos; end with a closing takeaway only when the video makes one.
* Menu, keys, settings schema (18 keys), Rust code and packaged selftest (186 checks) same as v2.17.0.

## 2.17.0

### Changed

* Post-audit hardening: the v2.16.1 audit fixes ship together with their documentation corrections.
* Ships subprocess deadlines and output caps, settings save hardening, terminal sanitisation, updater rollback, hermetic selftest with exact argv pins, pinned workflow actions and locked cargo, installer and install.sh hardening.
* Menu, settings schema (18 keys) and packaged selftest (186 checks) unchanged.
* Stage lines stay inside the frame: no title line is painted in any pass, the live label is cut to the console width so the stage row never wraps, and every verdict freezes to the same "..." frame.
* The done line keeps its size while its name is cut with an ellipsis inside the frame.

## 2.16.1

### Changed

* Per-platform converter pin: every bundle carries its platform foton-md-html-converter v1.9.0 build in `resources/`.
* Windows arm64 gets the native build instead of the x64 build under emulation; Linux and macOS bundles carry their own builds, and the static linux builds are in the musl bundles, so `--mdconvert` works on every platform.
* Menu, settings schema (18 keys) and packaged selftest (186 checks) unchanged.
* An install updated in place keeps its old `resources/` until the bundle is reinstalled over it; `--update` still does not refresh `resources/`.

## 2.16.0

### Added

* Agent-skill modes (FR-26). `ytsumrizer -s --copy-to <folder> <urls...>` downloads and strips the subtitles for each link and copies the alpha text and the description text into the folder.
* `ytsumrizer --mdconvert <markdown paths...>` (shorthand `-md`) converts each file to html beside it with the converter bundled in the Windows bundles.
* `ytsumrizer --convertok <paths...>` deletes the run's subtitle, alpha and description files inside the downloads folder and nothing else.
* Repository ships `agent-skill/SKILL.md`, the skill an agent follows to run the three calls, write one summary markdown per video and clean up.
* The converter is the Windows x86_64 build during development, so only the Windows bundles carry it; Linux and macOS bundles report the converter not found until per-platform builds land.
* `--update` does not refresh `resources/`, so the converter changes only when a bundle is reinstalled.

### Changed

* Menu, keys, settings schema (18 keys) and packaged selftest (186 checks) unchanged.

## 2.15.3

### Fixed

* A failed subtitle pass prints one line, `subtitles - could not download (video kept)`, instead of the old verdict plus a classified reason or the "yt-dlp wording not recognized" note.
* A pass that keeps subtitle files still lists the codes and the classified reason.

## 2.15.2

### Fixed

* The url list instructions state the split rule: spaces or commas separate links.
* The batch screen line fits the box width, and the notice under the box names the same separators.
* A clipboard list repaints the menu before each link like menu row 1, so finished runs no longer stack up and scroll the screen away.
* Long links in the list and the `url i of n` header are cut to the box width.

## 2.15.1

### Changed

* Windows: the srtstripper is the 1.6.6 build linked against the static C runtime, so the strip step no longer needs the Visual C++ runtime; both Windows bundle jobs assert its import table.
* Release documents are gated before the archive is built: THIRD-PARTY-NOTICES.md names the five yt-dlp zips with their sha256.
* README and the setup's after-install text point at Settings > Apps or unins000.exe instead of a Start Menu uninstaller.
* Menu, keys, settings schema (18 keys) and argument set unchanged; yt-dlp and ffmpeg payloads unchanged; srtstripper moves to 1.6.6.

### Fixed

* The updater takes the tree update whenever the resolved yt-dlp binary is the bundled one, even when a saved path names it.
* A failed daily check records its stamp instead of retrying on every menu start.
* Download and summary passes: an absolute filename template sends its part files to the work folder, so an escape removes them.
* Download and summary passes: only descriptions written by the run are renamed; a stripper that exits 0 without its PASS line counts as a failure.
* Download and summary passes: Ctrl+C during the offered-track probe ends with rc -1; a fresh subtitle is never reported as the saved file.
* A pasted url is cut at the first control character before it reaches a painted row or the yt-dlp arguments.
* `install.sh` refuses to replace a foreign `~/.local/bin/ytsumrizer`: it prints one line and exits 1 before the install tree is touched; the uninstall path keeps the same test.
* Smaller fixes: a failed settings save leaves no settings.tmp; the Windows escape watcher is inert when stdin is not a terminal.
* Smaller fixes: the `--check` and `--update` help lines match what they do; the HTTP user agent is `ytsumrizer`.
* Smaller fixes: a selftest failure shows one pair of quotes; the printable table is pinned by a digest test.

## 2.15.0

### Changed

* The app is ytsumrizer. The binary, release bundles, install folders, downloads folder and repository carry the new name; download behavior is unchanged.
* An existing install takes the next release from the release page once, because the old updater asks for the old asset names.

## 2.14.1

### Changed

* A summary that finds no subtitle file leaves the alpha text in place: `<title>.<lang> - alpha.txt`, holding one line, `no subtitles available`.
* The file takes the name the stripper would have written, so a reading agent can take the outcome from the file instead of the console.

### Fixed

* The summary prompt fits a narrow console: it read 68 columns and wrapped below 68; it now reads `no download possible - audio only for transcribing? y/n:` at 59 columns.
* The summary prompt accepts `yes` and `no`, not only `y` and `n`.

## 2.14.0

### Changed

* The menu key block is barless: the grey side bars are gone from every row, the header title line and the escape line.
* A light blue centered line, `press for direct download from clipboard:`, opens the block above `s`, and a grey rule copied from the box bottom closes it between `0` and row 1.
* The `0` row reads `press zero '0' for video and subtitles` and the `a` row `press 'a' for audio only`.
* The summary asks before it downloads sound. When the subtitle pass leaves no text, `s` asks `no download possible - download audio only for transcribing? y/n:`.
* `y` runs the audio-only pass; `n` or enter ends with no download. The automatic fallback is gone, and the `a` key remains the direct audio route.
* README shows the new menu; the specsheet records the barless rows, the blue clipboard line, the copied grey rule and the summary question.

## 2.13.1

### Fixed

* The updater's release page line fits the window: the full URL ran to 69 columns and left the box; it now prints `github.com/chezhenkie/ytdlp-cli-youtube-downloader/releases` without the scheme.
* The line is 61 columns with its indent, and a browser opens it as https.
* The saved-file line names the media, not the info field: the newest-file report now skips the `.description` and `.txt` sidecars, so a description (0 MB) is not picked when it shares the media's mtime.

## 2.13.0

### Changed

* The `s` summary saves the video description: every summary pass writes the info field as a `.txt` beside the text, whatever the stored info field setting says, and reports `summary - info field saved`.
* The description carries the context and links the text refers to.

### Fixed

* A long video title stays on one line: the title line above the progress wrapped at the console width and the next frame cleared only its last row; the line is now cut to the window width with an ellipsis.

## 2.12.0

### Changed

* The download stage names the file it fetches: the resolved name (the video title, or the output template's name) prints once above the progress line.
* The line drops the media extension and the `.fNNN` stream suffix of a merged download, and a repeated name prints once.
* Item 1's mode question takes two lines inside the box: the four choices on the first line and the prompt on the second.
* requirements.md at the root lists what a machine needs to run a release bundle: supported systems, runtime payloads, disk and network.

## 2.11.1

### Changed

* The Pages site serves the 17-node process flow the repository carries instead of the earlier 16-node render.

### Fixed

* A url list counts only the subtitle files its own pass wrote: the pass compares the output folder with a snapshot taken before the run.
* Previously a later link could start inside the previous item's two-second file window, strip the previous subtitle file and report the text as ready without fetching its own.
* `-a` without a url no longer lands in the saved settings; settings.json no longer gains a key it does not own and the `0` key no longer downloads audio only for the rest of the session.
* Command-line overrides now apply only to a run that takes a url.
* Ctrl+C ends a clipboard or batch list instead of starting the next link, and an interrupted batch url prompt ends the menu like every other prompt.
* Windows arm64: the zip runs without the Visual C++ redistributable; the arm64 cli previously imported `VCRUNTIME140.dll` and the api-ms-win-crt set, and the static CRT flag now covers both Windows targets.
* Windows arm64: the bundle proof asserts the import table, and the bundled yt-dlp updates again through `yt-dlp_win_arm64.zip` and its `yt-dlp_arm64.exe` member instead of answering "no published yt-dlp tree for windows/aarch64".
* Linux arm64: the bundled yt-dlp updates again; the tree updater names `yt-dlp_linux_aarch64.zip` and its launcher instead of answering "no published yt-dlp tree for linux/aarch64".

## 2.11.0

### Changed

* The README inside every bundle describes the release it belongs to: the download table names the files by pattern (`ytdlp-cli-<ver>-windows.zip`) and points at the release notes for sizes and digests.
* The same text is now correct in every bundle instead of listing the previous release's files.
* The menu capture and the process-flow image now ship inside every bundle under `resources/`, so both images resolve when the README is read from the installed folder.

## 2.10.1

### Fixed

* The blue notice under the box fits the box: it now reads `direct downloads 's' 'a' 'v' '0' take several urls` and `from the clipboard, separated by commas or zeroes.`, 52 columns each.
* Previously its first line ran to 76 columns in a 66-column frame and a terminal wrapped it onto an extra line; the box width is asserted by the crate test and the packaged check.

## 2.10.0

### Added

* Menu item 1 asks for the mode first - `0` video with sound, `a` audio only, `v` video only, `s` the stripped summary - then takes the url list and runs every entry in that mode.
* A url line and the clipboard may carry several links: commas, standalone `0`s and line breaks separate them; a `0` inside a link stays part of it.
* The four direct keys download every link on the clipboard in order, and escape stops the rest of the list.
* The box carries a blue notice under it naming the four direct keys and the list rule.
* arm64 bundles: the release adds a Windows arm64 zip, a Linux arm64 tar and a Linux arm64 musl tar.
* The Windows arm64 zip carries the native arm64 yt-dlp tree and srtstripper plus the x64 ffmpeg, which Windows 11 runs under emulation (the pinned provider publishes no arm64 Windows build).
* The Linux arm64 bundle carries native arm64 builds of all three payloads; the arm64 musl bundle is the cli plus the musl srtstripper, with yt-dlp and ffmpeg from apk.
* `install.sh` and the cli self-update pick the arm64 asset on an aarch64 host.

## 2.9.3

### Changed

* The media mode is picked per run by a key, not stored: `0` video with sound, `a` audio only, `v` video with no sound, `s` the stripped summary; all four take the link on the clipboard.
* `settings.json` no longer carries `type`; a `type` left by an older build is ignored on load and dropped on the next save. One-shot `-a` still selects audio only for that run.
* The menu is 14 rows. Row 1 opens the multiple-url list and is plain white, the `video/audio` row is gone, and reset, update, auto update and quit are 11 to 14.
* Above row 1 sit four key rows: `s` summary in the dark amber, `a` audio only and `v` video only in the brighter amber, and `0` quick paste.
* New icon: six horizontal bands of sky, dark blue at the top to light blue at the bottom, behind the orange download mark.

## 2.9.2

### Fixed

* A selected language that YouTube refuses no longer ends with no subtitles while the video offers a servable track.
* Subtitle fallback walks the offered tracks: after a pass writes nothing, one extraction reads the video language and the native and automatic track keys, then the cli retries.
* Retry order: the native track in the video language, the video language itself, the native tracks in the requested language, the other native tracks, and finally the code the pass already tried, at most four tries.
* Generated translations are not tried (they answer 429 by design).
* The walk is automatic and prints one notice per try: `subtitle fallback - video language <code>` or `subtitle fallback - offered track <code>`.
* No question is asked, and escape during a try still ends the run with rc 130.

## 2.9.1

### Fixed

* Subtitle language fallback: a configured language that writes no subtitle file is retried once in the video's own language (`%(language)s`, primary subtag).
* This gives a video whose requested track is a refused YouTube translation the track the service actually serves; the fallback is skipped when the video language was already requested by name.
* The report prints `subtitle fallback - video language <code>`, and the verdict names the codes that landed.
* Subtitle verdicts follow the files on disk: a pass that printed `Writing video subtitles to:` then failed with HTTP 429 reports `not fetched` and can fall back, because the empty file is gone.
* A pass that keeps files after a nonzero exit still reports and strips them.

## 2.9.0

### Changed

* One bundle per platform, ffmpeg included: the windows zip, setup.exe and linux glibc tar carry yt-dlp, ffmpeg and the srtstripper, so merge, audio conversion and srt subtitles work with nothing else installed.
* The lean and portable variants are gone; the release drops from seven products to five.
* The on-demand ffmpeg download is removed: the cli no longer offers to fetch ffmpeg when missing or writes into `bin/` on a download run.
* It uses the bundled binary, a system ffmpeg on PATH, or the single-file fallback with one frozen preflight line.
* The bundled ffmpeg is the shaka-project/static-ffmpeg-binaries n8.1.2-1 build on every platform, digest-checked at build time against the release API's per-asset sha256; the dated BtbN pin and gyan.dev windows pin are gone.
* The cli self-update reads the platform bundle under its new name (`-windows.zip`, `-linux.tar.gz`); the musl asset name is unchanged.
* A build older than v2.9.0 still asks for the retired lean asset, so v2.8.6 and older reinstall from the release page once and update through item 13 from v2.9.0 on.
* `install.sh` takes `--version` and `--uninstall`; `--portable` and `--lean` are accepted as ignored with one line on stderr.

## 2.8.6

### Fixed

* Subtitle language matching selects native tracks only: a plain code like `en` matches `en`, `en-GB` and `en-US`, and no longer matches translated keys (`en-de`, `en-de-DE`) whose requests answer HTTP 429 and fail the whole subtitle pass.
* A subtitle pass that exits nonzero after writing files keeps and strips those files, listing the languages that landed plus the classified error line instead of reporting `subtitles - not fetched` and dropping usable subtitles.

## 2.8.5

### Fixed

* Sizes at the GiB edge print in one unit: from 0.95 GiB up the stage line shows GiB with one decimal (`1.0GiB`, `1.1GiB`), so an estimate around the boundary no longer alternates with a four-digit MiB count.
* The progress percent keeps a high-water mark on the stage line: a revised total estimate that lowers the source percentage no longer moves the painted counter back.

## 2.8.4

### Fixed

* Windows: the setup.exe keeps a single PATH entry; the install-once guard compared the literal `{app}` text, so every installer run appended the directory again.
* Windows: the entry is now written from setup code against the expanded directory, normalizing quotes, trailing slashes and case on both sides.
* Windows: a reinstall keeps one entry, earlier duplicates collapse to one, and uninstall removes every copy.

## 2.8.3

### Fixed

* The menu hint block carries the download-folder pointer and the resolved folder only; the paste prompt, the "enter number" line and the summary-order line are gone, so the block is two grey lines instead of five.

## 2.8.2

### Fixed

* The spinner beside the download line keeps its own pace again: animation frames run on the stage tick instead of once per `[download]` chunk, so a fast transfer no longer spins the animation faster.
* Progress numbers repaint after a whole percent step, no more than four times a second, so chunk arrival cannot make the counters jump.
* Progress numbers print whole: the percentage, downloaded size and speed drop their decimals, and so do the ffmpeg byte counter and saved-file size; the line reads `45% of 198MiB at 2MiB/s ETA 01:12`.

## 2.8.1

### Fixed

* The shipped binaries are about a quarter smaller with unchanged startup timing: thin link-time optimization, one codegen unit, symbols stripped, overflow checks kept.
* A metadata response that would exceed 8 MiB is refused with `response exceeds the 8 MiB cap` instead of being buffered without a limit; a declared longer length is refused before anything is read.
* An unset HOME resolves the home from the passwd entry instead of leaving output-folder candidates relative to the working directory and failing `--check`.
* `--selftest` removes the info-field section's fixture folder like every other one, so a selftest run leaves no temp folder behind.

## 2.8.0

### Added

* A new `s` key row above the `0` row starts a summary grab of the clipboard link.
* It downloads the subtitles first and runs them through the srt stripper in text mode, so the result is plain text; only when no subtitle text can be produced does it download the sound.
* The menu hint block states that order, and the key also answers when typed. The stored type, playlist and stripper settings are left as they are.

## 2.7.0

### Added

* Default and fallback downloads land in a `ytdlp-cli-downloads` folder inside the resolved base (Desktop, Downloads, or the program folder), so the base stays free of media files; a saved output folder is used unchanged.
* Subtitles download before the video: the subtitle pass runs first and the video starts after it; a subtitle failure is still reported and never blocks the media pass.
* Escape during the subtitle pass stops the download.

### Fixed

* The grey hint line about downloading several urls at once is gone; menu item 11 still takes the batch.

## 2.6.2

### Fixed

* Windows and Linux: the pre-install selftest gate no longer dumps its 190-line report into the update screen; the gate still runs on the staged build and only the outcome prints.

## 2.6.1

### Fixed

* Windows and Linux: menu item 13 updates the cli itself; it reads the newest release, verifies the platform lean bundle against the published digest and lifts the cli out of the archive.
* Windows and Linux: it installs the cli after the new build passes `--selftest`; the musl build takes the musl bundle.
* macOS: menu item 13 keeps the release page path and now says so.
* The ui shows versions only: the update report prints the state (`yt-dlp updated`, `yt-dlp is current`), `--check` prints `yt-dlp check : ok`, and the preflight prints `yt-dlp, ytdlp-cli, ffmpeg are all present` when everything resolves.
* yt-dlp numbers its releases by date, so yt-dlp's own `-U` output is suppressed and no upstream date reaches the screen.

## 2.6.0

### Added

* Windows, Linux and macOS: the bundled yt-dlp payload is now the official onedir build, with the launcher and its `_internal` runtime tree in `bin/`.
* Windows, Linux and macOS: it replaces a onefile exe that unpacked itself into the temp folder on every launch (thousands of writes per run); downloads start without that unpack step.
* Windows, Linux and macOS: menu item 13 updates the bundled payload as a tree: reads the newest yt-dlp release, verifies the platform zip against the published digest, extracts it beside the launcher and swaps the binary and `_internal` in.
* Windows, Linux and macOS: a failed step rolls back.
* Windows, Linux and macOS: an existing onefile install moves to the tree on its first update; a user-set `yt_dlp_path` or a yt-dlp found on PATH keeps `yt-dlp -U`.

## 2.5.3

### Fixed

* Downloads keep their media extension in every mode: a video without audio has no merge step, so yt-dlp kept the bare output template and the file finished without a suffix; the cli now appends `"%(ext)s"` to a template that names no extension.
* Stored templates and the menu presets are unchanged.

## 2.5.2

### Fixed

* The download info field (menu item 9) now writes the description as a `"<name>.txt"` text file; yt-dlp names its own `.description` suffix, and the cli renames the file right after a successful download.

## 2.5.1

### Added

* Added menu item 9 "download info field" (off by default): turning it on makes every video download also write the description below the video as a `"<name>.description"` text file next to the media.
* The menu now has 15 items; playlist moved to item 10, multiple urls to item 11, reset to item 12, update to item 13, auto update to item 14, quit to item 15.

## 2.5.0

### Fixed

* Updated the bundled srtstripper to 1.6.4 and followed its renamed mode flags (`--timecode`, `--numbered`).
* The menu offers three modes now - text, timecode, numbered - and stored values keep their meaning (alpha reads as text, timecodes as timecode, numbered-only as numbered).
* The stripper's old counter-prefix mode no longer exists; numbered writes a number line per text block.
* Windows: the stripper no longer opens a console window while a download runs.

## 2.4.0

### Added

* Added the srt timecode stripper (menu item 8): with subtitles enabled, every download writes a timecode-stripped copy of each subtitle file next to it.
* The menu row shows on/off plus the active mode; turning it on asks for the mode (alpha, timecodes, numbered, numbered-only).
* The bundles now ship the matching srtstripper binary in bin/ on every platform, so the feature works out of the box.

## 2.3.0

### Added

* Linux (musl): added a bundle for Alpine and other musl x86_64 systems: the cli built for x86_64-unknown-linux-musl, statically linked.
* Linux (musl): it carries no yt-dlp and no ffmpeg (none published for musl); install the download runtime with `apk add yt-dlp`, which pulls ffmpeg and the JS runtime with it.
* Linux (musl): the install script detects musl systems and picks the musl bundle automatically; `--lean` and `--portable` are refused there.

## 2.2.0

### Added

* Windows: added a per-user setup.exe installer: installs without an admin prompt, puts `ytdlp` on PATH, adds a Start Menu entry, an optional desktop shortcut and a registered uninstaller.
* macOS: replaced the portable tar bundle with a pkg installer for Apple silicon: installs to /usr/local/ytdlp-cli, puts `ytdlp` on PATH and ships an uninstall script.
* macOS: the pkg is unsigned; the first open is allowed once in System Settings > Privacy & Security (Open Anyway).

## 2.1.1

### Fixed

* Removed the bare updater images from the release page; the in-app cli self-update now reports "no published cli build for <platform>" (yt-dlp updates are unchanged).
* Fixed the trailing period in the amber hint line.
* Menu item 12's notice now states what auto update off means: "auto update off - no startup check".

## 2.1.0

### Added

* macOS: added macOS support: an arm64 portable bundle for Apple silicon.
* macOS: the macOS bundle can download ffmpeg (the shaka-project static build), since macOS ships no ffmpeg.

### Fixed

* Windows: changed the exe's Windows file description to the bare "ytdlp"; Windows surfaces that field as the app name in Explorer and the Task Manager.

## 2.0.4

### Added

* Windows: added the app icon to the exe: Explorer, the taskbar and terminal tabs show it.

## 2.0.3

### Fixed

* Fixed a hung yt-dlp probe leaving a running yt-dlp process behind: the probe timeout now removes the whole process tree.
* Pressing 0 at the prompt now fires the quick paste at the keypress (no Enter needed); 0 then Enter still works in scripts and pipes.

## 2.0.2

### Added

* Added the quick-paste row: press 0 to paste the first link from the clipboard and start the download.

## 2.0.1

### Added

* The Rust build is now the shipped product; the final Python release (v1.5.0) remains on its release page.

### Changed

* Windows: changed the Windows ffmpeg download source to the BtbN builds (the previous source was slow).

### Fixed

* Fixed the daily update check never firing at startup.
* Fixed a cancelled download (Ctrl+C) keeping the temporary work folder; every run now ends with it removed.

## 2.0.0

### Added

* Rewrote the program in Rust: one static binary per platform, no Python and no runtime dependencies. The v1.5.0 bundles remain on the v1.5.0 page.
* Bundles assemble on their own CI runners from digest-checked payloads; every release publishes a checksums file.

## 1.5.0

### Fixed

* Fixed the output folder flickering with hundreds of fragment files during HLS/DASH downloads: intermediates now live in a hidden work folder and only the final file lands in the output folder.

## 1.4.2

### Fixed

* Subtitle parse misses are now reported on screen instead of failing silently.

## 1.4.1

### Fixed

* Subtitles now default to on (English); resetting the menu keeps them on.

## 1.4

### Added

* Added a download spinner with stable stage lines.
* Added the cli self-update, the ffmpeg download offer and the auto-update toggle.

### Fixed

* Linux: fixed exec permissions in the Linux bundles.

## 1.3

### Added

* First public release.
* Added a subtitle menu: the full IANA language list with typed-code validation.
* Added GPL license notices to the portable bundles.

### Fixed

* Linux: fixed the launcher to work under sh and dash.
* Fixed menu repaint issues.

## 1.2

### Added

* Added batch downloads (menu item 9).

### Changed

* The default output folder is now the desktop.
* Removed the thumbnail and metadata options and the bundled ffprobe.exe (unused).
* Shortened the menu labels.

### Fixed

* Fixed settings.json being rewritten on every start; it is now written only when a value changes, with LF line endings.

## 1.1

### Added

* The menu is now a single input line that accepts a url or a menu number.
* Rebuilt the navigation keys with arrow-key history.

## 1.0

### Added

* Initial release: the text-menu download wrapper, the selftest harness, release zips and docs.
