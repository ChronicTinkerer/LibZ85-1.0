# Changelog

All notable changes to LibZ85-1.0 are recorded here. Versions are sequential integer build numbers (one increment per `release.ps1` run).

The format is loosely based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## 1 — Initial release (2026-05-10)

### Added

- **First public release.** Standalone WoW library extracted from LibCodex-1.0's internal `Z85.lua`. LibStub-registered as `LibZ85-1.0`.
- **Public API.** `Z85.encode(s)`, `Z85.decode(s)`, `Z85.ALPHABET` (read-only diagnostics).
- **Five flavor TOCs.** Mainline (120005,120007), Mists (50503), TBC (20505), Vanilla (11508), XPTR (120007 — local-only, gitignored from published zip).
- **Embedding manifest** at `LibZ85-1.0.xml` for consumer addons that vendor LibZ85 inside their own `Libs/` folder.
- **MIT licensed.** See `LICENSE`.

### Notes

- Public API is identical to the prior internal `LibCodex-Z85-1.0` registration. Consumers migrating off the LibCodex-internal version only need to change the `LibStub("...")` string.
- No dependencies. ~145 lines of pure Lua; works on every WoW flavor LibStub does.
- Padding policy: `encode()` pads input to a 4-byte boundary with trailing zero bytes; `decode()` returns the full decoded buffer including padding. Callers emitting variable-length records must walk the buffer record-by-record and stop at a sentinel or minimum-record size.
