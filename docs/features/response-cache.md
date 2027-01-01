# Response cache and offline replay

## Goal

Stop paying for identical searches and make agent retries cheap. X Search bills per
fetched post and does not deduplicate across requests; agents routinely re-run the same
query while iterating.

## Scope

- Cache successful results (including zero-post results) on disk.
- Cache key: schema/prompt version, base URL, normalized query, model, effort,
  `max_turns`, `limit`, filters, image/video flags.
- Default: read + write, 15 minute TTL.
- Cache hits work without `XAI_API_KEY`.
- Flags:
  - `--cache <on|off|refresh>` (default `on`)
  - `--no-cache` (alias for `--cache off`)
  - `--refresh` (alias for `--cache refresh`)
  - `--cache-ttl <duration>` such as `15m`, `1h`, `7d`
  - `--cache-dir <path>`
  - `--replay <file>` to render a raw response or cache entry offline
- Environment: `XAVIER_CACHE_DIR`, otherwise XDG cache (`~/Library/Caches/xavier` on
  macOS, `%LOCALAPPDATA%\xavier\cache` on Windows). Keep the Windows parent
  directory when clearing the cache because it contains the spend ledger.
- Output: add `meta.cache = {hit, age_seconds, saved_usd}`; Markdown gets `cache=hit`.
- Ignore corrupt or expired entries. Use a buffered writer and one atomic rename.
  Create files with `0600` permissions on Unix.
- On a miss, lock the request key and check again with a fresh timestamp. Hold
  the lock through storage. Refreshes also take the lock and skip both reads.
- `--raw` runs may read a cache entry but do not write one. Raw replay bypasses
  structured result validation so incomplete responses can be inspected offline.

## Extract cited links offline

The optional [verified-links filter](../../scripts/verified-links/) reads one
`xavier --jsonl` result (schema v1, up to 16 MiB). It prints one
`https://x.com/i/status/<id>` per post marked `verified: true`, in input order.
It trusts Xavier's verification flag and uses only the numeric ID. It makes no
network requests. A result with no cited posts produces no output.

Build the filter with [Blood v0.0.30](https://github.com/anomalyco/blood/releases/tag/v0.0.30).
On non-Windows ARM64 targets, use Clang 18+ or Apple Clang 17+. Other targets
require Clang 16+. Try the included fixture from the repository root.

```sh
(cd scripts/verified-links && blood test && blood build -o verified-links)
cargo run --locked --quiet -- --replay tests/fixtures/response.json --jsonl |
  scripts/verified-links/verified-links
```

The fixture produces links for IDs `111` and `222`. Run the filter without
arguments to read stdin, or use `-h` or `--help` to see usage without reading input.

The filter checks the header and each post's type, ID and verification flag
before printing any links. If a check fails, it exits nonzero with no partial
output. Xavier itself builds without Blood.

## Implementation sketch

- New `src/cache.rs`: key hashing (`sha2`), path resolution, load/store, replay parser.
- `src/types.rs`: `CacheMeta` and `Option<CacheMeta>` on `Meta`.
- `src/args.rs`: `CacheMode`, new flags, duration parsing.
- `src/cli.rs`: resolve base URL early; replay; cache lookup before auth; store after
  `build_result`; verbose diagnostics.
- `src/output.rs`: cache metadata in Markdown and JSON.
- `src/dates.rs`: `parse_duration_seconds`.
- README: cache semantics, privacy, flags, architecture entry.

## Tests

- Unit: key changes with query/filter/base URL; TTL parsing; store/load round trip;
  expired entries removed; refresh/off skip reads; replay cache entry.
- Integration: second run hits cache and needs no key; `--refresh` bypasses; `--cache off`
  bypasses; `--replay` makes no request; `--raw` can read a cached payload.

## Out of scope

- Cache pruning/`xavier cache` subcommand.
- Cross-model or cross-backend sharing.
- Encrypting cached post text at rest.
