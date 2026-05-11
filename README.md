# LibZ85-1.0

A standalone Z85 (ZeroMQ base-85) encoder/decoder for World of Warcraft addons.

Z85 packs 4 binary bytes into 5 ASCII characters from a fixed 85-char alphabet. Every alphabet character is safe inside a Lua `"..."` string literal with no backslash escape, which makes Z85 ideal for embedding binary data (packed records, lookup tables, compressed payloads) directly inside Lua source you ship as part of an addon.

LibStub-registered as `LibZ85-1.0`. MIT licensed.

## Why Z85 over base64?

Base64 uses `+ / =` characters that produce different bytes when round-tripped through some text-handling code, and `=` padding is a hassle to detect in fixed-width record streams. Z85's alphabet is hand-picked to be string-safe in C, Lua, JSON, and most other source-text contexts. No characters need escaping. Output length is always a multiple of 5; input is padded to a multiple of 4. That makes it a clean fit for shipping pre-computed binary blobs as part of an addon's Lua source.

Reference: [RFC 32 — Z85 (ZeroMQ Base-85 encoding)](https://rfc.zeromq.org/spec/32/).

## Usage

```lua
local Z85 = LibStub("LibZ85-1.0")

-- Encode binary bytes to ASCII (safe to embed in Lua source)
local encoded = Z85.encode("\xAB\xCD\xEF\x01")   -- 4 bytes  -> 5 ASCII chars

-- Decode back to raw bytes
local bytes = Z85.decode("HelloWorld")           -- 10 chars -> 8 bytes
```

## API

### `Z85.encode(s)`

Encode a raw-byte string into Z85 ASCII. Input is padded to a 4-byte boundary with trailing zero bytes; output length is always a multiple of 5.

### `Z85.decode(s)`

Decode a Z85 ASCII string back to raw bytes. Input length must be a multiple of 5; raises an error otherwise (and also on any invalid character).

Returned buffer includes any zero-padding added at encode time. Callers emitting variable-length records must walk the decoded buffer record-by-record and stop at a sentinel or minimum-record size.

### `Z85.ALPHABET`

The 85-character alphabet, in canonical order. Exposed for diagnostics and cross-tool comparisons. Treat as read-only.

## Embedding in your addon

Standard WoW library pattern. Drop the `LibZ85-1.0/` folder inside your addon's `Libs/` directory, then include it from your `embeds.xml`:

```xml
<Include file="Libs\LibZ85-1.0\LibZ85-1.0.xml"/>
```

Or load it directly from your addon's `.toc`:

```
Libs\LibZ85-1.0\LibZ85-1.0.lua
```

Then in your Lua:

```lua
local Z85 = LibStub("LibZ85-1.0")
```

If you use the [BigWigs packager](https://github.com/BigWigsMods/packager), you can pull LibZ85 in via your `.pkgmeta` externals:

```yaml
externals:
  Libs/LibZ85-1.0:
    url: https://github.com/ChronicTinkerer/LibZ85-1.0
    tag: latest
```

## Flavor support

Five TOC variants ship in this repo:

- `LibZ85-1.0.toc` — Mainline (Retail, Interface 120005 + 120007)
- `LibZ85-1.0_Mists.toc` — MoP Classic (50503)
- `LibZ85-1.0_TBC.toc` — TBC Anniversary (20505)
- `LibZ85-1.0_Vanilla.toc` — Classic Era / Hardcore (11508)
- `LibZ85-1.0_XPTR.toc` — Experimental PTR (local-only, excluded from published zip)

The code is pure Lua with no flavor-specific dependencies. Any WoW client that loads LibStub can load LibZ85.

## License

MIT. See `LICENSE`.

## Credits

- Z85 spec: [Pieter Hintjens / ZeroMQ — RFC 32](https://rfc.zeromq.org/spec/32/).
- This implementation was extracted from LibCodex-1.0 where it powers the v2 compressed module format. The encoder/decoder is original work; nothing was copied from any other WoW addon library.
