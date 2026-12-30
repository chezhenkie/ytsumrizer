# ytsumrizer v2.17.2

The per-run work folder fix release. The menu, keys, settings schema (18 keys), payloads (yt-dlp, ffmpeg, srtstripper, md converter) and packaged selftest (186 checks) are the same as v2.17.1 apart from the work folder fix below.

## What changed vs v2.17.1

- **Concurrent instances sharing an output folder no longer delete each other's partial downloads.** Each run now uses its own `<output folder>/.ytsumrizer-tmp-<pid>-<seq>` work folder and removes only that folder when it ends. The previous fixed `.ytsumrizer-tmp` folder was force-removed at every run end, so a second instance's download could fail with yt-dlp's `ERROR: unable to open for writing`. Two instances downloading the same URL at the same moment still race on the final output file; that is user error, not a work-folder collision. The README and requirements describe the per-run work folder.

## What is in this release

| file | size | contains |
|---|---|---|
| `ytsumrizer-v2.17.2-windows.zip` | 43.6 MB | Windows x86_64: ytsumrizer.exe, the yt-dlp onedir tree, ffmpeg (shaka-project 8.1.2 static x64 build), the statically linked srtstripper, the bundled md converter and the README images. Nothing else to install. |
| `ytsumrizer-v2.17.2-windows-setup.exe` | 35.4 MB | Windows installer carrying the same x86_64 tree: per-user install, no admin prompt, `ytsumrizer` on PATH, with an uninstaller. |
| `ytsumrizer-v2.17.2-windows-arm64.zip` | 46.7 MB | Windows on arm64: the arm64 ytsumrizer.exe, the arm64 yt-dlp onedir tree, the arm64 static srtstripper, the x64 ffmpeg and the arm64 md converter under Windows 11. Unpack and run; both exe files are statically linked. |
| `ytsumrizer-v2.17.2-linux.tar.gz` | 63.5 MB | Linux x86_64: ytsumrizer, the yt-dlp onedir tree, ffmpeg (the same pinned build, static x64), the srtstripper, the md converter and the README images. Nothing else to install. |
| `ytsumrizer-v2.17.2-linux-arm64.tar.gz` | 61.7 MB | Linux arm64: the arm64 ytsumrizer, the arm64 yt-dlp onedir tree, the arm64 ffmpeg, the arm64 srtstripper, the md converter and the README images. Nothing else to install. |
| `ytsumrizer-v2.17.2-linux-musl.tar.gz` | 3.5 MB | Alpine and other musl systems on x86_64: the cli, the static musl srtstripper, the static md converter and the README images. Get the download runtime with `apk add yt-dlp`; that package pulls ffmpeg and the JS runtime with it. |
| `ytsumrizer-v2.17.2-linux-arm64-musl.tar.gz` | 3.2 MB | Alpine and other musl systems on arm64: the arm64 cli, the static arm64 musl srtstripper, the static arm64 md converter and the README images. Get the download runtime with `apk add yt-dlp`. |
| `ytsumrizer-v2.17.2-macos-arm64.pkg` | 71.5 MB | macOS installer for Apple silicon: ytsumrizer, the yt-dlp onedir tree, ffmpeg (shaka-project 8.1.2 static arm64 build), the srtstripper, the md converter and the README images. Nothing else to install. |

The six products with third-party binaries carry GPL-2.0.txt and GPL-3.0.txt inside. THIRD-PARTY-NOTICES.md in every artifact names the exact asset and digest of every bundled binary, the per-platform md converters included. The two musl bundles ship no yt-dlp or ffmpeg; their converter is the static linux build named there.

## Checksums

```
432afcb44efd5772150c27de24dbb10bf1a47ab9f0b6e6b2b21b1753ac61524c  ytsumrizer-v2.17.2-linux-arm64-musl.tar.gz
08895f2fbb8467b8259d3c905629a21cf7c2a81478422857fe8b22e97149ca34  ytsumrizer-v2.17.2-linux-arm64.tar.gz
3042835d7b2c0d38da08cf994d6e82af75a1ee9865d57df08aca976989d28470  ytsumrizer-v2.17.2-linux-musl.tar.gz
4a95756b103a1b8618120170466761fccb8fceb3f7a43a86d1c59a76382679cd  ytsumrizer-v2.17.2-linux.tar.gz
fba5b00046d6786f8eca2ecdc30ab97f711b55ff0bfa204e36550cafbcad856b  ytsumrizer-v2.17.2-macos-arm64.pkg
7f413fa70b52892629026956e918a905224b05976c18759212daf685dca5dddc  ytsumrizer-v2.17.2-windows-arm64.zip
1fa7697d0aa3c7b44b318dda5bb8b71e7679a837efe576144f28981286b81201  ytsumrizer-v2.17.2-windows-setup.exe
42d966e2bb6f2dd85a1d90bc522216167049f9daa54349702a0e438454a507ec  ytsumrizer-v2.17.2-windows.zip
```

No release since v2.1.1 publishes a bare cli image: the updater lifts the cli out of the platform bundle instead.

## Verified

Built by bundles.yml run 52682308047 on f5d051f; all seven bundle jobs are green behind the rust-gate job: windows x64 bundle plus setup, windows arm64, linux x64, linux arm64, linux musl, linux arm64 musl and the macOS pkg. Each job downloaded its platform foton-md-html-converter v1.10.2 build against its pinned sha256 digest, staged it under the platform name in `resources/` beside the two `docs/` images, ran the packaged selftest 186/0 on its own native runner, asserted its payload digests and tree counts, and run-proved its platform converter build on a markdown fixture. Both windows jobs asserted the PE import tables of the cli and the srtstripper; the setup and pkg jobs installed, ran and uninstalled their products, the pkg job also asserting the converter's 11.0 deployment target under the 15.0 floor. rust.yml run 52680055262 on f5d051f is green on windows, ubuntu and macos-15 (the macos-15 leg passed on rerun attempt 2 after a queued-runner cancel), including fmt, clippy with warnings denied, the unit tests, the three integration suites and the dependency audit.

Local proof from the CI bytes: every product hash-matches its SHA256SUMS row. The windows zip expands with 139 `_internal` files, both images and the x64 converter (68b71b7e...), answers selftest 186/0, reads FileVersion 2.17.2.0, and both its exe files pass the PE gate (the cli with 13 imports, the srtstripper with 3); its `--mdconvert` converted a fixture markdown. The windows arm64 zip carries 135 `_internal` files, both images and the arm64 converter (cc1bbcec..., no x64 converter), srtstripper 71ef1151... and the x64 ffmpeg 4044b392.... The linux tar carries 147 `_internal` files and both images, and its payloads hash to the pins (ffmpeg 9eac5b2b..., srtstripper 7cf020eb..., converter 916f844f...). The linux arm64 tar carries 145 `_internal` files and both images, and its payloads hash to the pins (ffmpeg 6e7b1d7d..., srtstripper 8320b0f4..., converter 4669e669...). The musl tar carries only bin/srtstripper (8e7010cb...) with the static converter (916f844f...). The arm64 musl tar carries only bin/srtstripper (ccca994e...) and the static arm64 converter (4669e669...). The bundles carry the README and both images of the build commit: README.md d33ff059..., `resources/screenshot ytsumrizer.png` ac10c707... and `resources/archify flow ytsumrizer.png` 4dba2d13... equal the repository files.

The suite at this commit is 332 lib tests (330 passing, 2 ignored) and three integration suites, all green.
