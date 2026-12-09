<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/header-light.png">
  <img alt="victor / peakoshi" src="assets/header-light.png" width="100%">
</picture>

[peakoshi.com](https://peakoshi.com) · [X](https://x.com/peakoshi) · [crates.io](https://crates.io/users/peakoshi)

I build software, games, and verification harnesses with AI coding agents, and publish small standalone libraries in Rust.

### Projects

- **[GameDeck](https://gamedeck.gg)**: Game library for logging what you play, importing from Steam or CSV, and sharing public lists.
- **[Peak Bench](https://peakoshi.com/bench)**: Public AI benchmark where frontier models get one creative coding brief and one attempt, scored by hand.
- **[CourseKit](https://coursekit.tools)**: Free, browser-local Canvas course review tools with zero uploads.
- **[Civil 3D AI Starter](https://github.com/peakoshi/civil3d-ai-starter)**: Describe an Autodesk Civil 3D command in plain English; an AI agent writes and hot-loads the C# without restarting.

### Rust libraries

11 standalone crates on [crates.io](https://crates.io/users/peakoshi) ([plain-English guide](https://peakoshi.com/crates)), extracted from my game engine and verification pipelines:

| Area | Crate | What it does |
|---|---|---|
| Testing & profiling | [ldr-flip](https://github.com/peakoshi/ldr-flip) | Spots subtle visual bugs between two screenshots the way a human eye notices them. |
| | [mapsample](https://github.com/peakoshi/mapsample) | Catches framerate hitches on Windows by pinpointing which function stalled. |
| | [link-rehearsal](https://github.com/peakoshi/link-rehearsal) | Tests multiplayer netcode against packet loss and lag on a repeatable virtual clock. |
| Graphics & shaders | [shader-abi-diff](https://github.com/peakoshi/shader-abi-diff) | Catches mismatched graphics shader inputs in CI before they break a build. |
| | [spirv-validate](https://github.com/peakoshi/spirv-validate) | Validates Vulkan SPIR-V shaders cleanly in pure Rust with zero dependencies. |
| | [amd-pm4](https://github.com/peakoshi/amd-pm4) | Reads and validates low-level graphics card command streams safely in Rust. |
| Game systems | [fracture-graph](https://github.com/peakoshi/fracture-graph) | Breaks 3D structures apart predictably and rewinds them cleanly for multiplayer games. |
| | [shortroom](https://github.com/peakoshi/shortroom) | Connects players directly in peer-to-peer game rooms using short join codes. |
| Audio & disk | [atrac9](https://github.com/peakoshi/atrac9) | Decodes compressed game audio safely without allocating memory mid-frame. |
| | [loop-resample](https://github.com/peakoshi/loop-resample) | Resamples looping game audio cleanly without pops or seam clicks. |
| | [iso9660-joliet](https://github.com/peakoshi/iso9660-joliet) | Reads classic ISO 9660 and Joliet disk images safely with bounded parsing. |

### Open source

- **[pingdotgg/t3code](https://github.com/pingdotgg/t3code/pulls?q=is%3Apr+is%3Amerged+author%3Apeakoshi)**: 30 merged fixes across web UI, Markdown parsing, search, locale formatting, worktrees, and voice dictation.
- **[odysseus-dev/odysseus](https://github.com/odysseus-dev/odysseus/pulls?q=is%3Apr+is%3Amerged+author%3Apeakoshi)** & **[servo/rust-url](https://github.com/servo/rust-url/pulls?q=is%3Apr+is%3Amerged+author%3Apeakoshi)**: Merged bug fixes with regression tests.
- **[t3-antigravity-winter](https://github.com/peakoshi/t3-antigravity-winter)**: Paired dark and light winter theme for T3 Code.
- Full upstream log at [peakoshi.com/upstream](https://peakoshi.com/upstream).
