### zero

Building Python, C99, and local ML systems in London, UK.
Index: [zerofd.github.io](https://zerofd.github.io/) · Contact: [zerofd@proton.me](mailto:zerofd@proton.me)

- [seatbox](https://github.com/zerofd/seatbox) — Skydive-style computer use for Linux. Your agent can click and type on its own Wayland desktop while you use yours. [Demo](https://github.com/zerofd/seatbox/blob/main/docs/media/seatbox-real-app-demo.gif) · [C99 daemon](https://github.com/zerofd/seatbox/blob/main/native/seatbox_wl.c) · [Writeup](https://zerofd.github.io/seatbox/)
- [tfl-replay](https://github.com/zerofd/tfl-replay) — Replay CLI, live scheduled archive (on an orphan `data` branch), and browsable explorer for Transport for London disruption feeds ([explorer](https://zerofd.github.io/tfl-replay/)).
- [voxbox-core](https://github.com/zerofd/voxbox-core) — CPU-only voice assistant with local streaming STT/TTS, barge-in handling, SQLite memory, and CLI/web/Android clients ([audio demo](https://zerofd.github.io/voxbox-demo/)).

#### Upstream

- Merged: [`labwc/labwc#3840`](https://github.com/labwc/labwc/pull/3840) — C fix preserving panel exclusive zones in XWayland `_NET_WORKAREA` on powered-off outputs and flushing immediately after updates.
- Merged: [`labwc/labwc#3839`](https://github.com/labwc/labwc/pull/3839) — C fix applying `server.title_fmt` (with `%o` expansion) to nested X11 output window titles via `wlr_x11_output_set_title()`.
- Merged: [`nalgeon/sqlean#180`](https://github.com/nalgeon/sqlean/pull/180) — C fix preserving `+Inf` in `var_remove()` when `m2` overflows instead of turning into `NaN`/`NULL`.
