# EDSX CHANGELOG

Last updated: 20261209

---

## Released in 20261209

### Added: the Copperhead
- An EDOMH Copperhead resolves to EDSY's `MediumSmuggler01`, and EDOMH's names for the Emissions Sink Stabiliser and the FSD Destabiliser Mine Launcher resolve to EDSY's. The Manifest Scan Neutraliser, Scanner Scrambler and size 5 Mk II Cargo Rack resolve on their own names. A cached EDSY database from before the update needs `--refresh-data`.

### Changed: local builds
- `scripts/build_local.sh` names the binary in `dist/` for the release, `EDSX-<version>-linux-x86_64` or `EDSX-<version>-windows.exe`, after the archive and checksum are made.
- The release workflow reads this file's `## Released in <version>` sections for the release notes.
- `.gitignore` covers key material, logs and editor files.

## Released in 20261106

### Changed
- The release workflow publishes with the `gh` CLI instead of a
  third-party action, which the `indevlin` organisation does not permit.
- Comments and docstrings trimmed throughout.

## Released in 20260903a

### Fixed
- Slot names are taken from EDSY's `slotnames` overrides where a hull has
  them, instead of always being generated from the slot sizes. Hulls with
  bays named for their purpose rather than numbered — the Panther Mk II's
  `Cargo01`/`Cargo02`, the Lynx's `Passenger01`-`Passenger03`, the
  Type-11's `FighterBay01` and `LimpetController01` — were placing those
  modules in numbered slots and shifting every slot after them. Also
  affected hulls whose ordinary slots number with gaps (Type-10 Defender,
  Anaconda, Type-9, Type-7, Vulture, Asp Scout, Keelback, Federation
  Dropship) and hardpoint naming on the Type-8, Type-11 and Caspian.
- Two engineering modifiers were written under EDSY's display name or an
  inbound-only alias rather than the attribute's `fdattr`, so EDSY
  discarded them on import: damage falloff start is `FalloffRange`, not
  `DamageFalloffRange`, and typical emission range is `Range`, not
  `TypicalEmission`.

### Added
- `--selftest` covers slot-name overrides and the two corrected modifier
  labels.

## Released in 20260903

Initial public release.

### Added
- Convert EDOMH ship share links to EDSY SLEF JSON.
- `--version` and an offline `--selftest` covering reference parsing,
  module resolution, slot naming and engineering lookup.
- Previously decoded `.edomh.json` payloads are accepted as input, so a
  conversion can be retried without re-fetching.
- Single-file binaries for Linux, Windows and macOS.
