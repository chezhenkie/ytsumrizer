# 00-overview.md - ytsumrizer

## Header

- Title: ytsumrizer - youtube summarizer downloader, a text-menu wrapper around yt-dlp.
- Purpose: one source of truth for what the product is and does, written and reviewed per specsheet-design-and-review-manual.md (the design and review manual, held outside this repo). Reading this file and the code should require no other conversation.
- Stakeholders: consumers of the public repo and the release bundles; yt-dlp and ffmpeg upstreams as read-only dependencies.
- Approvers: every gate is approved before it closes.
- Status: implemented and feature complete; the product is the native line in `rust-src/` - one self-contained binary per platform, shipped as v2.17.2. FR-1..FR-26 are shipped and no feature requirement is open; the remaining work is documentation and diagram maintenance. This spec describes the native product only.
- Related documents: README.md (published usage), CHANGELOG.md (user-facing change list), THIRD-PARTY-NOTICES.md (bundle licensing), LICENSE (MIT), .github/workflows/rust.yml + bundles.yml (CI).
- Evidence pin: cites in this spec name native source locations (files and functions under `rust-src/`); the dated decision trail lives in git history. Cites are written against the code state at the citing commit - re-pin at release time only, when the cited file changes.

## Short description

A desktop CLI that wraps standalone yt-dlp: open it, paste a url, press enter, and the download runs with saved defaults. The menu changes those defaults and every change persists immediately to config/settings.json beside the executable; menu item 1 collects several urls and downloads them in sequence. Windows (x64 and arm64), Linux (x64 and arm64, glibc and musl) and macOS arm64 are fully supported, with no hardcoded paths anywhere.

## Table of contents

This file is 00-overview.md; the parts are numbered in reading order (01-06) and each part's section range is listed below (section 4 spans parts 02 and 03), so citations such as "section 4", "FR-8" or "NFR-1" keep resolving across code, changelog and plan.

| part | sections | describes |
|---|---|---|
| [01-problem-goals.md](01-problem-goals.md) | 1-3 | problem, goals, non-goals; FR-1..FR-26 the functional requirements; NFR-1..NFR-8 the non-functional requirements |
| [02-architecture.md](02-architecture.md) | 4 | components and layers, capability map, crate policy, language gates, build matrix, data model, third-party licensing |
| [03-native-decisions.md](03-native-decisions.md) | 4 | section 4 continuation: the per-phase native decision record - binding decisions, recorded deviations, evidence method |
| [04-interfaces.md](04-interfaces.md) | 5-7 | IF-1..IF-7 argv, settings schema, subprocess contracts, endpoints, CI; startup journey, user flows, states, failure handling; implementation rules, observability, process hygiene |
| [05-data.md](05-data.md) | 8-10 | settings.json field table and boundary validation; documentation duties; requirement-to-verification map and the conformance map |
| [06-phases-and-gates.md](06-phases-and-gates.md) | 12 | phases and gates, native gate 0, G9 + G10 evidence, the cutover record |
