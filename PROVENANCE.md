# Provenance

This repository is a **hard copy**, not a GitHub fork, of:

https://github.com/maximmasiutin/Dos-Navigator

taken at upstream commit `b268678fad8a9ccb3fd6a9463e1e341ac73985ec` (1999-04-19,
the commit date on the original source drop) and committed here as a single
clean snapshot with no inherited commit history.

## What this is

**Dos Navigator 1.51** (RIT Research Labs, 1991-99) — a full-featured DOS
orthodox file manager: editor, archiver, disk tools, terminal emulator,
calculator, even a Tetris easter egg, all in one program. Real, sizeable
Turbo Pascal source: 99 `.pas` files (~2.7MB) plus `.asm`/`.inc` files
(~103KB assembly) and the original `BUILD.BAT` build script. Targets
Borland Pascal 7.0 + Turbo Vision, with heavy use of overlays, units, and
inline assembly — idiomatic era-correct DOS-era Pascal, not a toy sample.

## Why a hard copy instead of a fork

This repo exists as a **test/eval corpus** — real-world Turbo Pascal code
used to benchmark code-intelligence tooling. Not tied to any one consumer;
any tool needing a labeled Turbo Pascal corpus can use it. A GitHub fork
would carry the full upstream commit history forward and stay linked in
GitHub's fork network, neither of which is wanted for a corpus repo that
should stay small and self-contained.

## License / redistribution

A 4-clause BSD-style license from RIT Research Labs, stated in full in
`README.TXT` (copyright notice retention + an advertising-acknowledgement
clause: "Based on Dos Navigator by RIT Research Labs."). Not an
SPDX-recognized license string, but unambiguous and redistribution-friendly.
Carried forward verbatim.

## Updating

There's nothing to track or merge — this is a single historical source
drop, not an actively maintained project. If a mistake is found in this
snapshot, re-clone the URL above and replace this repo's contents wholesale.
