<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/header-light.png">
  <img alt="victor / peakoshi" src="assets/header-light.png" width="100%">
</picture>

Break a stone bridge, rewind it, and hit it again. [The same two spans come loose](https://github.com/peakoshi/fracture-graph#stone-bridge-demo).

I build Rust and TypeScript tools for game developers and small verification libraries that catch visual, audio, archive, and replay bugs.

[peakoshi.com](https://peakoshi.com) · [X](https://x.com/peakoshi) · [crates.io](https://crates.io/users/peakoshi) · [Peak Bench](https://peakoshi.com/bench)

### Products and starter kits

- **[Peak Bench](https://peakoshi.com/bench)**: Public AI benchmark where frontier models get one creative coding brief and one attempt under a strict byte cap, scored by hand.
- **[GameDeck](https://gamedeck.gg)**: Game library for logging what you play, importing from Steam or CSV ([CSV checker](https://gamedeck.gg/check-csv)), and sharing public lists.
- **[CourseKit](https://coursekit.tools)**: Free, browser-local Canvas course review tools with zero uploads.
- **[Civil 3D AI Starter](https://github.com/peakoshi/civil3d-ai-starter)**: Build and reload C# commands inside Autodesk Civil 3D (2024 to 2027) after a one-time setup, without restarting.

### Open-source libraries

11 Rust crates on [crates.io](https://crates.io/users/peakoshi) ([plain-English guide](https://peakoshi.com/crates)) and 3 zero-runtime-dependency Node/TypeScript packages:

| Area | Repository | What it does |
|---|---|---|
| Visual & replay | [fracture-graph](https://github.com/peakoshi/fracture-graph) | Breaks authored 3D support graphs deterministically and rewinds them with bit-identical BLAKE3 replay. |
| | [ldr-flip](https://github.com/peakoshi/ldr-flip) | Pure Rust port of NVIDIA LDR FLIP for perceptual screenshot diffs and Magma error heatmaps. |
| | [glb-parity](https://github.com/peakoshi/glb-parity) | Compares geometry, winding, and materials of two static GLB 2.0 files even when vertex order changes. |
| | [link-rehearsal](https://github.com/peakoshi/link-rehearsal) | Replays seeded multi-peer packet loss, jitter, and reordering for caller-owned datagrams on a virtual clock. |
| | [mapsample](https://github.com/peakoshi/mapsample) | Captures call stacks around Windows x64 framerate hitches with a rolling stall recorder and MSVC `/MAP` symbolizer. |
| Archives, DB & CI | [zip-splice](https://github.com/peakoshi/zip-splice) | Patches ZIP archives in Node/TypeScript while preserving untouched local records byte for byte. |
| | [sqlite-backup-drill](https://github.com/peakoshi/sqlite-backup-drill) | Snapshots SQLite databases with `VACUUM INTO` and rehearses restores in scratch space with SQL rules. |
| | [shader-abi-diff](https://github.com/peakoshi/shader-abi-diff) | Flags changed SPIR-V buffer layouts, descriptor bindings, and specialization defaults in CI. |
| | [spirv-validate](https://github.com/peakoshi/spirv-validate) | Dependency-free `no_std` validator for a defined Vulkan 1.2 / 1.3 SPIR-V subset. |
| Audio & systems | [atrac9](https://github.com/peakoshi/atrac9) | Safe, allocation-free ATRAC9 audio decoder in pure Rust, verified against C LibAtrac9 on generated test streams. |
| | [loop-resample](https://github.com/peakoshi/loop-resample) | Resamples looping PCM game audio by wrapping windowed-sinc filter taps across loop boundaries. |
| | [shortroom](https://github.com/peakoshi/shortroom) | Host-routed P2P QUIC game rooms over iroh with short join codes and version-gated admission. |
| | [iso9660-joliet](https://github.com/peakoshi/iso9660-joliet) | Bounded, read-only `no_std` ISO 9660 and Joliet disc-image reader. |
| | [amd-pm4](https://github.com/peakoshi/amd-pm4) | Decodes, builds, walks indirect buffers, and tracks register state for AMD gfx7 (Sea Islands) PM4 streams. |

### Upstream open source

- **[pingdotgg/t3code](https://github.com/pingdotgg/t3code/pulls?q=is%3Apr+is%3Amerged+author%3Apeakoshi)**: Merged fixes across web UI, Markdown parsing, search, locale formatting, worktrees, and voice dictation (68 merged as of Dec 2026).
- **[modelcontextprotocol/rust-sdk](https://github.com/modelcontextprotocol/rust-sdk/pulls?q=is%3Apr+is%3Amerged+author%3Apeakoshi)**, **[trifectatechfoundation/zlib-rs](https://github.com/trifectatechfoundation/zlib-rs/pulls?q=is%3Apr+is%3Amerged+author%3Apeakoshi)**, **[mitsuhiko/minijinja](https://github.com/mitsuhiko/minijinja/pulls?q=is%3Apr+is%3Amerged+author%3Apeakoshi)**, **[servo/rust-url](https://github.com/servo/rust-url/pulls?q=is%3Apr+is%3Amerged+author%3Apeakoshi)**, **[markedjs/marked](https://github.com/markedjs/marked/pulls?q=is%3Apr+is%3Amerged+author%3Apeakoshi)**, and **[odysseus-dev/odysseus](https://github.com/odysseus-dev/odysseus/pulls?q=is%3Apr+is%3Amerged+author%3Apeakoshi)**: Merged bug fixes with regression tests.
- **[t3-antigravity-winter](https://github.com/peakoshi/t3-antigravity-winter)**: Paired dark and light winter theme for T3 Code.
- Selected contributions log at [peakoshi.com/upstream](https://peakoshi.com/upstream).
