# ytsumrizer v2.17.1

The converter pin release. The menu, keys, settings schema (18 keys), Rust code, payloads (yt-dlp, ffmpeg, srtstripper) and packaged selftest (186 checks) are the same as v2.17.0 apart from the bundled md converter and the agent-skill summary rules below.

## What changed vs v2.17.0

- **The bundled md converter moves to v1.10.2 on every platform.** foton-md-html-converter v1.10.2 replaces v1.9.0 in every bundle, each platform carrying its own build: Windows x64, Windows arm64, Linux x64, Linux arm64 and macOS arm64 (the Linux builds are static, so the musl bundles carry the same x64 and arm64 builds). `bundles.yml` downloads all five builds against pinned sha256 digests, stages each under its platform file name in `resources/` beside the two README images (copied from `docs/`), and run-proves each build on a markdown fixture in its bundle job. No converter binary is tracked in the repository. An install updated in place keeps its old `resources/` until the bundle is reinstalled over it; `--update` still does not refresh `resources/`.
- **The agent skill's summary writing rules gain four rules.** `agent-skill/SKILL.md` now asks the summary writer to read through caption noise such as missing punctuation or an obviously misheard word using the context and the description copy without guessing a name, a number or a claim the text does not support; to open with one or two sentences naming the video's main topic and purpose after the source block; to follow the video's own order with short headings or bullet points for a long talk and plain paragraphs for a short video; and to end with a closing takeaway only when the video makes one. Timestamps are not requested because the text strip removes timecodes.

## What is in this release

| file | size | contains |
|---|---|---|
| `ytsumrizer-v2.17.1-windows.zip` | 43.5 MB | Windows x86_64: ytsumrizer.exe, the yt-dlp onedir tree, ffmpeg (shaka-project 8.1.2 static x64 build), the statically linked srtstripper, the bundled md converter and the README images. Nothing else to install. |
| `ytsumrizer-v2.17.1-windows-setup.exe` | 35.4 MB | Windows installer carrying the same x86_64 tree: per-user install, no admin prompt, `ytsumrizer` on PATH, with an uninstaller. |
| `ytsumrizer-v2.17.1-windows-arm64.zip` | 46.7 MB | Windows on arm64: the arm64 ytsumrizer.exe, the arm64 yt-dlp onedir tree, the arm64 static srtstripper, the x64 ffmpeg and the arm64 md converter under Windows 11. Unpack and run; both exe files are statically linked. |
| `ytsumrizer-v2.17.1-linux.tar.gz` | 63.5 MB | Linux x86_64: ytsumrizer, the yt-dlp onedir tree, ffmpeg (the same pinned build, static x64), the srtstripper, the md converter and the README images. Nothing else to install. |
| `ytsumrizer-v2.17.1-linux-arm64.tar.gz` | 61.7 MB | Linux arm64: the arm64 ytsumrizer, the arm64 yt-dlp onedir tree, the arm64 ffmpeg, the arm64 srtstripper, the md converter and the README images. Nothing else to install. |
| `ytsumrizer-v2.17.1-linux-musl.tar.gz` | 3.5 MB | Alpine and other musl systems on x86_64: the cli, the static musl srtstripper, the static md converter and the README images. Get the download runtime with `apk add yt-dlp`; that package pulls ffmpeg and the JS runtime with it. |
| `ytsumrizer-v2.17.1-linux-arm64-musl.tar.gz` | 3.2 MB | Alpine and other musl systems on arm64: the arm64 cli, the static arm64 musl srtstripper, the static arm64 md converter and the README images. Get the download runtime with `apk add yt-dlp`. |
| `ytsumrizer-v2.17.1-macos-arm64.pkg` | 71.5 MB | macOS installer for Apple silicon: ytsumrizer, the yt-dlp onedir tree, ffmpeg (shaka-project 8.1.2 static arm64 build), the srtstripper, the md converter and the README images. Nothing else to install. |

The six products with third-party binaries carry GPL-2.0.txt and GPL-3.0.txt inside. THIRD-PARTY-NOTICES.md in every artifact names the exact asset and digest of every bundled binary, the per-platform md converters included. The two musl bundles ship no yt-dlp or ffmpeg; their converter is the static linux build named there.

## Checksums

```
7c799a14b124c61a796c7706767e04ecf52744c4bc4a1b8465c1df490cc386c8  ytsumrizer-v2.17.1-linux-arm64-musl.tar.gz
2ab0120c9bcfc94c4ec1028b1b7a270cc8a41fc464d8a674ce2176b0b0b08c2a  ytsumrizer-v2.17.1-linux-arm64.tar.gz
0331b1b09df678b1b6973d2e4da30f526d95a9653f97293cf00f4a2850691d3c  ytsumrizer-v2.17.1-linux-musl.tar.gz
3353d0e6831b619175c8fde29030a7bf4e23b18ee1c7023534e53c9d129df038  ytsumrizer-v2.17.1-linux.tar.gz
b056037fd3eed1f4392df0910a2b056a551489309a00af284128e36fec55a8af  ytsumrizer-v2.17.1-macos-arm64.pkg
e043804b957db31c235e6590b8f47d682a24a346224337dc287a1dbb0b5d4258  ytsumrizer-v2.17.1-windows-arm64.zip
af8a8a896cbd74cfecbc702d63c95674106f38021c234c76320962558c26af81  ytsumrizer-v2.17.1-windows-setup.exe
33aad81d7bc35ffc3d3b334da6331fd7fbc39e446eedba0321a7105089336df6  ytsumrizer-v2.17.1-windows.zip
```

No release since v2.1.1 publishes a bare cli image: the updater lifts the cli out of the platform bundle instead.

## Verified

Built by bundles.yml run 50662439432 on 71214c0; all seven bundle jobs are green behind the rust-gate job: windows x64 bundle plus setup, windows arm64, linux x64, linux arm64, linux musl, linux arm64 musl and the macOS pkg. Each job downloaded its platform foton-md-html-converter v1.10.2 build against its pinned sha256 digest, staged it under the platform name in `resources/` beside the two `docs/` images, ran the packaged selftest 186/0 on its own native runner, asserted its payload digests and tree counts, and run-proved its platform converter build on a markdown fixture. Both windows jobs asserted the PE import tables of the cli and the srtstripper; the setup and pkg jobs installed, ran and uninstalled their products, the pkg job also asserting the converter's 11.0 deployment target under the 15.0 floor. rust.yml run 50662100074 on 71214c0 is green on windows, ubuntu and macos-15, including fmt, clippy with warnings denied, the unit tests, the three integration suites and the dependency audit.

Local proof from the CI bytes: every product hash-matches its SHA256SUMS row. The windows zip expands with 139 `_internal` files, both images and the x64 converter (68b71b7e...), answers selftest 186/0, reads FileVersion 2.17.1.0, and both its exe files pass the PE gate (the cli with 13 imports, the srtstripper with 3); its `--mdconvert` converted a fixture markdown. The windows arm64 zip carries 135 `_internal` files, both images and the arm64 converter (cc1bbcec..., no x64 converter), srtstripper 71ef1151... and the x64 ffmpeg 4044b392.... The linux tar carries 147 `_internal` files and both images, and its payloads hash to the pins (ffmpeg 9eac5b2b..., srtstripper 7cf020eb..., converter 916f844f...). The linux arm64 tar carries 145 `_internal` files and both images, and its payloads hash to the pins (ffmpeg 6e7b1d7d..., srtstripper 8320b0f4..., converter 4669e669...). The musl tar carries only bin/srtstripper (8e7010cb...) with the static converter (916f844f...). The arm64 musl tar carries only bin/srtstripper (ccca994e...) and the static arm64 converter (4669e669...). The bundles carry the README and both images of the build commit: README.md 7083bee2..., `resources/screenshot ytsumrizer.png` ac10c707... and `resources/archify flow ytsumrizer.png` 4dba2d13... equal the repository files.

The suite at this commit is 330 lib tests (328 passing, 2 ignored) and three integration suites, all green.

## Requirements

None beyond the bundle: no Python, no runtime, no redistributable. Both Windows binaries are statically linked. The musl bundles take their yt-dlp and ffmpeg from the system packages. macOS 15 or newer on Apple silicon, because the bundled ffmpeg sets that floor.

## License

The menu, the launchers and the defaults are MIT. The bundled md converter is MIT, copyright 2026 westercoder (see THIRD-PARTY-NOTICES.md). yt-dlp is Unlicense, and ffmpeg in the glibc bundles and the installers is GPL-2.0-or-later. The six artifacts that carry ffmpeg ship GPL-2.0.txt and GPL-3.0.txt; every artifact ships THIRD-PARTY-NOTICES.md.
