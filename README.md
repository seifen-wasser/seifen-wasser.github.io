# PS4-cheater-rs

A Rust reimplementation of [PS4_Cheater](https://github.com/ctn123/PS4_Cheater) — a
Cheat-Engine-style memory scanner/editor for a jailbroken PlayStation 4 running the
[ps4debug-NG](https://github.com/Pharaoh2k/ps4debug-NG) payload. GUI built with
[GPUI](https://gpui.rs) (Zed's framework).

> Requires a console you own, already running ps4debug-NG. This tool only speaks the
> ps4debug protocol over TCP (port 744); it does not jailbreak, load payloads, or run the
> bin-loader flow. The protocol was verified against a live ps4debug-NG v1.3.4 console
> (connect, branding, process list, memory map, and reads); the memory-map entry is the
> 58-byte, name-first layout the deployed server actually sends.

## Features

- **Connect** to a console; shows payload branding + firmware in the status bar; send a
  console toast notification.
- **Process list** and per-region (memory map) selection with checkboxes.
- **Live auto-refresh** ("auto update"): toggle `Auto ⟳` to re-read the visible result values
  (and the memory view) every ~400ms on a background thread, so values update in place.
- **Scanner**: background scan with a live progress bar and a Stop button; First/Next/New;
  **Undo** last scan; **Refresh**; all value types (byte/u16/u32/u64/float/double/string/
  hex) and compare types (exact/bigger/smaller/between/increased/decreased/changed/
  unchanged/unknown-initial); hex/dec input; aligned/unaligned; results table with **Value**
  and **Previous** columns (changed values highlighted).
- **Cheat table**: add from results or by manual address; per-entry **freeze modes**
  (Freeze / keep-≥ / keep-≤, like Cheat Engine's allow-increase/decrease); inline value edit
  and write; background freeze thread; save/load (`cheats.cht`).
- **Memory viewer**: hex dump + ASCII, and a toggle to an **x86-64 disassembly** view
  (local, via `iced-x86`); write bytes; set region RWX (`CMD_PROC_PROTECT`).
- **Pointer scanner**: reverse chain search from a target address.

## Workspace layout

```
crates/
  ps4-core/   UI-agnostic: ps4debug protocol client, scan engine, data models
  ps4-gui/    GPUI frontend (binary: ps4-cheater)
```

`ps4-core` has no UI dependency — the protocol, scanning, cheats, and pointer search are
reusable and fully unit-tested.

## Build & test

```sh
cargo test -p ps4-core          # all core logic unit tests
cargo clippy --workspace        # lint
cargo run -p ps4-gui            # launch the GUI
```

## Core design notes

- **Protocol** (`ps4-core::protocol`): 12-byte little-endian command header
  (`magic 0xFFAABBCC`, cmd, datalen), status word `0x80000000` = success. Implements
  `PROC_LIST`, `PROC_INFO`, `PROC_MAPS`, `PROC_READ`, `PROC_WRITE`. A `ConnectionPool`
  opens three sockets (matching the original) so scan reads parallelize.
- **Scan engine** (`ps4-core::scan`): client-side — reads each checked 128 MiB section and
  compares every aligned candidate in Rust. Supports exact/fuzzy/changed/unchanged/
  increased/decreased/increased-by/decreased-by/bigger/smaller/between/unknown-initial, for
  byte/u16/u32/u64/float/double/string/hex/pointer, with the original's unsigned-integer and
  float-epsilon semantics. Reads go through a `MemoryReader` trait so the engine is testable
  without hardware.
- **Cheats** (`ps4-core::model::cheat`): data and simple-pointer cheats, a `lock` (freeze)
  flag, unsigned arithmetic operators (division guarded), and a versioned pipe-delimited text
  file format that round-trips (`save_file`/`load_file`).
- **Pointer finder** (`ps4-core::model::pointer`): reverse chain search, ≤15 candidates per
  level, bounded depth.

## Manual console check

No mock backend ships; the live path is verified against real hardware:

1. On the PS4: jailbreak and load ps4debug, then launch a game.
2. `cargo run -p ps4-gui`, enter the console IP, Connect.
3. Select the game process; check the sections to scan.
4. First Scan for a known value (e.g. in-game currency), change it in-game, Next Scan to
   narrow, repeat until a few addresses remain.
5. Add an address to the cheat list, edit its value and toggle the lock (freeze).
6. Open the hex editor at a result address to view/edit raw bytes.

## Status

`ps4-core` is complete and tested (38 tests). The GPUI frontend (`gpui 0.2.2` from
crates.io) builds and launches on Windows 11 (MSVC) and implements the full workflow:
connect, process/region selection, first/next/new scan with all value and compare types, a
results table, a cheat list with per-entry freeze (background thread) and value editing, a
hex viewer/editor, and the pointer finder.

Known limitations (follow-ups): scans run synchronously on the UI thread (a background
offload with live progress is the next step); the results table renders up to 1000 rows at a
time; there is no OS file dialog yet (cheats save/load to `cheats.cht` in the working
directory); text input is a lightweight custom field (printable keys + backspace).
