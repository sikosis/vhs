# Changelog

## v0.52

- Added `make hpkg` as the standard shortcut for building and testing a native
  Haiku package candidate.

## v0.51

- Made Haiku Terminal's yellow title tab the default window bar in rendered
  frames. `Set WindowBar Colorful` retains the three coloured buttons; use
  `Set WindowBar None` for no bar.
- Updated the bundled PNG and animation examples to use square Haiku window
  corners.
- Added visible frame-rendering progress, detailed FFmpeg diagnostics, and a
  standard GIF encoder fallback for older FFmpeg packages.
- Added Hum-style interactive progress feedback while loading, running, writing,
  and rendering tapes.
- Added live frame counts during rendering and a separate encoding status for
  each animated output.

## v0.5 — release candidate

- Added the compatible tape parser, syntax checking, starter tapes, and manual.
- Added Haiku PTY execution, waits, source files, environment values, and text
  transcripts.
- Added the native VT/ANSI screen and Haiku PNG renderer.
- Added GIF, MP4, WebM, PNG-sequence, screenshot, and multiple-output support.
- Added timing, themes, window presentation, clipboard commands, and interactive
  tape recording.
- Added shell completions, manual-page installation, HPKG tooling, and a staged
  HaikuPorts recipe.

VHS for Haiku v0.5 is the first public release candidate.
