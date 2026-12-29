### zero

Building Python, C99, and local ML systems in London, UK.
Index: [zerofd.github.io](https://zerofd.github.io/) · Contact: [zerofd@proton.me](mailto:zerofd@proton.me)

- [seatbox](https://github.com/zerofd/seatbox) — Wayland/wlroots computer-use daemon in C99 ([`native/seatbox_wl.c`](https://github.com/zerofd/seatbox/blob/main/native/seatbox_wl.c)) and Python with an MCP server ([writeup](https://zerofd.github.io/seatbox/)).
- [voxbox-core](https://github.com/zerofd/voxbox-core) — CPU-only voice assistant with local streaming STT/TTS, barge-in handling, SQLite memory, and CLI/web/Android clients ([audio demo](https://zerofd.github.io/voxbox-demo/)).
- [geo-rails](https://github.com/zerofd/geo-rails) — Image geolocation without EXIF, gating vision proposals with LightGlue/XFeat street-view matching and pose resection.
- [tfl-replay](https://github.com/zerofd/tfl-replay) — Replay CLI, live scheduled archive (on an orphan `data` branch), and browsable explorer for Transport for London disruption feeds ([explorer](https://zerofd.github.io/tfl-replay/)).

#### Upstream

- Merged: [`nalgeon/sqlean#180`](https://github.com/nalgeon/sqlean/pull/180) — C fix preserving `+Inf` in `var_remove()` when `m2` overflows instead of turning into `NaN`/`NULL`.
- Reviewed: [`asg017/sqlite-vec#398`](https://github.com/asg017/sqlite-vec/pull/398) — C `vec0` fix closing SQLite blob handles and propagating write errors in `vec0_write_metadata_value()`.
