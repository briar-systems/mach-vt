# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.1] - 2026-12-26

### Fixed

- Inserting before a wide character, by `CSI @` or as a character in insert mode grows, keeps it whole. Deleting with `CSI P` no longer blanks the character after a wide one (#3).

## [0.1.0] - 2026-12-26

### Added

- `vt.color`: `Color` (`default`, `ansi`, `index`, `rgb`), `Rgb`, named ANSI constants (`DEFAULT`, `BLACK`..`BRIGHT_WHITE`), `same`, and `palette_rgb` (#1).
- `vt.cell`: `Style` with `BOLD`, `DIM`, `ITALIC`, `UNDERLINE`, `BLINK`, `REVERSE`, `HIDDEN`, and `STRIKE` bitflags, plus `Glyph` encoding scalars, wide continuations, and interned graphemes (#1).
- `vt.width` and `vt.width.table`: Unicode 16.0.0 display width and grapheme cluster segmentation (`cells`, `next`, `is_control`, `text`), derived from `briar-systems/loom` (#1).
- `vt.key`: `KeyKind`, `Special` key constants (`UP`, `DOWN`, `LEFT`, `RIGHT`, `HOME`, `END`, `PAGE_UP`, `PAGE_DOWN`, `INSERT`, `DELETE`, `BACKSPACE`, `TAB`, `ENTER`, `ESCAPE`, `F1`..`F12`), and modifier flags (`SHIFT`, `ALT`, `CTRL`) (#1).
- `vt.screen`: headless `Vt` emulator with per-instance `Graphemes` store, incremental UTF-8/C0/ESC/CSI/OSC parser, SGR attributes and 16/256/RGB colors, cursor motion and save/restore, erase and insert/delete operations, `DECSTBM` scroll regions, alternate screen (`?47`/`?1047`/`?1049`), bounded scrollback ring, `DECCKM`, `DECAWM`, `IRM`, `?25`, `?2004`, OSC 0/2 window title, DSR/DA query replies (`vt.reply`, `take_reply`, `clear_reply`), `resize`, `snapshot_text`, `strip_ansi`, and `encode_key` (#1).
