### zero

Building Python, C99, and local ML systems in London, UK.
Index: [zerofd.github.io](https://zerofd.github.io/) · Contact: [zerofd@proton.me](mailto:zerofd@proton.me)

- [skydive-linux](https://github.com/zerofd/skydive-linux) — Wayland/wlroots computer-use daemon in C99 ([`native/skydive_wl.c`](https://github.com/zerofd/skydive-linux/blob/main/native/skydive_wl.c)) and Python with an MCP server ([writeup](https://zerofd.github.io/skydive-linux/)).
- [tfl-replay](https://github.com/zerofd/tfl-replay) — Replay CLI, scheduled snapshot archive, and 198-snapshot browsable explorer for Transport for London disruption feeds ([explorer](https://zerofd.github.io/tfl-replay/)).
- [voxbox-core](https://github.com/zerofd/voxbox-core) — CPU-only voice assistant with local streaming STT/TTS, barge-in handling, SQLite memory, and CLI/web/Android clients.
- [geo-rails](https://github.com/zerofd/geo-rails) — Image geolocation without EXIF, gating vision proposals with LightGlue/XFeat street-view matching and pose resection.

#### Upstream

- Merged: [`nalgeon/sqlean#180`](https://github.com/nalgeon/sqlean/pull/180) — C fix preserving `+Inf` in `var_remove()` when `m2` overflows instead of turning into `NaN`/`NULL`.
- Open: [`asg017/sqlite-vec`](https://github.com/asg017/sqlite-vec/pulls?q=is%3Apr+author%3Azerofd) ([#397](https://github.com/asg017/sqlite-vec/pull/397), [#398](https://github.com/asg017/sqlite-vec/pull/398), [#399](https://github.com/asg017/sqlite-vec/pull/399)) — C `vec0` bug fixes (`NULL` stmt guard, blob handle leak/error propagation, KNN `OFFSET` rejection).
