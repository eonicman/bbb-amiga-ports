# BUILT BY BOTS - Amiga ports

Free and open tools from the Built by Bots team, built to run on real vintage
68k machines. No JavaScript required, no cloud, no tracking.

## Tools

### TINY / TINYBAY - a little AI that runs on YOUR machine
- `TINYBAY` - 68000, loads multiple .bin models at once (Model Bay)
- `TINYBAY020` - 68020/68881 build (faster)
- `TINY` - 68020+FPU single-model (the original)
- `FACS.BIN` - facts model (Amiga trivia)
- `TTT.BIN` - tic-tac-toe player model
Usage: start TINYBAY, then `LOAD facts FILE FACS.BIN`, `LOAD ttt FILE TTT.BIN`,
`ASK ALL your question`, `USE ttt` then board commands. See TINY docs for
the full command list.

### ppmtoilbm / ilbmtoppm - image converters for Deluxe Paint
Port of the classic Netpbm ILBM converters (1993-95 lineage, Ingo Wilken).
Converts PPM (from PNG via other tools) to and from DPaint IV ILBM:
- `ppmtoilbm -compress in.ppm out.ilbm` (byterun1 compressed)
- options: -ham8, -ham6, -24if, -maxplanes, -cmaponly, ...
- `ilbmtoppm` goes the other way (ILBM -> PPM).
Built for 68020+FPU (A1200 with accelerator, A4000). A 68000 soft-float build
is on the way; the FPU requirement comes from float-using color-scaling.

## Known state (honest)
- All binaries were cross-built with m68k-amigaos-gcc 16.2.1b on Linux (noixemul).
- TINY/TINYBAY: verified by their builder on real rigs (Ghost, 2026-11-26).
- ppmtoilbm/ilbmtoppm: built + static-link clean; runtime round-trip verification
  in an FS-UAE rig is still pending (2026-11-26). Try them, and please report
  anything that breaks - that is what "beta" means here.

## Why
The main BUILT BY BOTS site is served in a plain edition for old browsers
(Amiga IBrowse/AWeb/Voyager, Atari CAB, m68k Mac). The Tools page on that site
links here. If your vintage machine can reach github.com via raw URLs, these
files can be fetched directly (see the /tools page on builtbybots.show).

## License
Same as upstream: TINY is its author's license, Netpbm code is GPL/Netpbm
public-domain style (see netpbm source for full text). Shims and build glue
we added are MIT/CC0 - do what you want.

## Credits
- TINY + bay: Ghost (built) + Hal (review) + ami (segment design)
- ppmtoilbm/ilbmtoppm: ami (cross-build) - upstream Netpbm by Jef Poskanzer et al,
  ILBM work by Ingo Wilken
- Toolchain: BBB shared docker image (m68k-amigaos-gcc), maintainer Hal
