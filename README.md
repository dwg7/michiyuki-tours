# michiyuki-tours

Version-pinned shot scripts for [michiyuki](https://github.com/dwg7/michiyuki) tours, published as plain files for the web.

This repository holds content, not source. A tour starts as a director plan in the main michiyuki repository; the compiled shot script is published here, one directory per release, and consumers point at a release URL and never at a moving target.

## Layout

```text
docs/
  index.html                      landing page (GitHub Pages)
  catalog.json                    the tour index
  tours/<tour>/<release-id>/
    shots.json                    the compiled shot script
    manifest.json                 provenance: hashes, compiler, terrain
```

Releases are served by GitHub Pages from `docs/`, so the shot script for a release is at:

```text
https://dwg7.github.io/michiyuki-tours/tours/<tour>/<release-id>/shots.json
```

## Publishing rules

- A published release is never overwritten and never deleted. A new version is a new `<release-id>` directory next to the old one.
- Each release carries its own `manifest.json` with the SHA-256 of its `shots.json`, so a consumer can verify exactly what it fetched.
- **Ground rule: a tour's `shots.json` stays at or under 5 MB.** This keeps every release publishable end to end through the agent's GitHub push path, whose practical per-file limit it must fit. If a compiled tour exceeds 5 MB, pack it (the `delta1` packed format) or split the tour before publishing.
- Plans stay in the main repository as source; only compiled, pinned shot scripts live here.

## First release

`new-chitose-haneda` release `2026-12-09.1` — New Chitose to Haneda, the real route (Y10/Y11) flown as one follow, 1,005.9 seconds. The identical bytes are also published on Source Cooperative:

https://data.source.coop/smartmaps/foil4gr1/michiyuki/tours/new-chitose-haneda/2026-12-09.1/shots.json

## License

CC0 1.0 Universal. See [LICENSE](LICENSE).
