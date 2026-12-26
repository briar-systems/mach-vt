# mach-vt

A headless VT100/xterm terminal emulator and key encoder written in [Mach](https://machlang.org).

`mach-vt` depends only on `mach-std`, uses explicit caller-provided allocators,
and keeps zero global mutable state so independent `Vt` instances can be driven
concurrently across threads.

## Usage

Add `vt` to a Mach project:

```sh
mach dep add . vt --git https://github.com/briar-systems/mach-vt
```

Drive an emulator instance and inspect its screen or replies:

```mach
use A: std.allocator;
use std.allocator.page;
use std.collections.vector;
use std.collections.vector.Vector;
use std.types.string.str_len;
use vt.key;
use vt.screen;

fun example() {
    var alloc: A.Allocator;
    if (sel page.make(?alloc).err) { ret; }

    var term: screen.Vt;
    if (sel screen.init(?term, ?alloc, 24, 80, 1000).err) { ret; }
    fin { screen.dnit(?term); }

    val bytes: *u8 = "\x1b[32mhello\x1b[0m\r\nworld";
    val _ = screen.feed(?term, bytes, str_len(bytes));

    var text: Vector[u8] = vector.init[u8](?alloc);
    fin { vector.dnit[u8](?text); }
    val _ = screen.snapshot_text(?term, ?text);

    var encoded: Vector[u8] = vector.init[u8](?alloc);
    fin { vector.dnit[u8](?encoded); }
    val _ = screen.encode_key(?term, key.special(key.UP, 0), ?encoded);
}
```

## Modules

- `vt.color`: `Color` (`default`, `ansi`, `index`, `rgb`), `Rgb`, named ANSI constants, and 256-color palette conversion.
- `vt.cell`: `Style` (`fg`, `bg`, and bitflags `BOLD`, `DIM`, `ITALIC`, `UNDERLINE`, `BLINK`, `REVERSE`, `HIDDEN`, `STRIKE`) and `Glyph`.
- `vt.width`: Unicode 16.0.0 cell width and grapheme cluster segmentation (`cells`, `next`, `is_control`, `text`).
- `vt.key`: `KeyKind`, `Special` key constants (`UP`..`F12`), modifier flags (`SHIFT`, `ALT`, `CTRL`), and `Key`.
- `vt.screen`: `Vt`, per-instance `Graphemes` store, `init`/`dnit`, `feed`, `resize`, `at`, `history_len`, `history_row`, `cell_bytes`, `title`, `take_reply`, `clear_reply`, `snapshot_text`, `strip_ansi`, and `encode_key`.

## Build and Test

```sh
mach dep pull .
mach fmt --check .
mach build . --all
mach test . --all
```

## Workflow

`main` is the default and only long-lived branch. Work branches from it as
`feat/<issue>` or `fix/<issue>` and returns through a pull request.

Commits follow [Conventional Commits](https://www.conventionalcommits.org), with
the issue number as the scope: `fix(#12): reject a negative length`.

## License

MIT. See [LICENSE](LICENSE).
