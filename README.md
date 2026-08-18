### Hi, I'm Tarek

I build and run data platform teams: most recently at Equilibrium Energy (energy trading), before that Apple AI/ML and Stitch Fix. More at [tarekrached.net](https://tarekrached.net) and [LinkedIn](https://www.linkedin.com/in/tarekrached).

**Projects**

- [pbz](https://github.com/tarekrached/pbz): unofficial CLI and JS library for Pixelblaze LED controllers, so patterns can be compiled headless and kept in git instead of a browser tab
- [chartsam](https://github.com/tarekrached/chartsam): NOAA chart 18649 (Entrance to San Francisco Bay) as an offline PWA with live GPS position, for when I'm out on the water; built because the official PDF is big enough to reliably crash an iPhone viewer
- [eat-my-shorts](https://github.com/tarekrached/eat-my-shorts): when do I have to leave my desk to catch the train, and what time will I be home? Real-time BART departures as a home-screen PWA
- [hot-tub-time-machine](https://github.com/tarekrached/hot-tub-time-machine): water-chemistry tracker with a test wizard and dosing math
- [esphome-sram-axs](https://github.com/tarekrached/esphome-sram-axs): SRAM AXS (eTap) battery levels in Home Assistant, decoded on the ESP32; no pairing, no app

pbz and hot-tub-time-machine were built almost entirely with coding agents; the commit and PR histories show the process.

**Upstream**

- [pants #23246](https://github.com/pantsbuild/pants/pull/23246): fixed the sandboxer daemon inheriting its parent's stdin/stdout file descriptors
- [tmux #5024](https://github.com/tmux/tmux/issues/5024): diagnosed a server livelock in `tty_draw_line` under control-mode load; the report and instrumented reproductions led to the upstream fix
- [agent-deck](https://github.com/asheshgoplani/agent-deck): seven merged PRs across tmux internals, SQLite persistence, and concurrency, including [#1551](https://github.com/asheshgoplani/agent-deck/pull/1551) (upsert-only saves so a stale TUI snapshot can't delete concurrent sessions), [#1548](https://github.com/asheshgoplani/agent-deck/pull/1548) (don't block startup on a wedged netstat), and [#906](https://github.com/asheshgoplani/agent-deck/pull/906) (observability for tmux close-cascades)
- [peon-ping #485](https://github.com/PeonPing/peon-ping/pull/485): preserve sibling custom hooks on install/uninstall
- [obsidian-wiki #52](https://github.com/Ar9av/obsidian-wiki/pull/52): relative symlinks for in-repo skill mirrors
- [claudex #49](https://github.com/kunwar-shah/claudex/pull/49): incremental search indexing with archive-on-shrink preservation
- open: [skepsis #31](https://github.com/oxidecomputer/skepsis/pull/31) (line-number anchor deeplinks)