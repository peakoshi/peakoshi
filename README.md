<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/header-light.png">
  <img alt="victor / peakoshi" src="assets/header-light.png" width="100%">
</picture>

**victor** · [peakoshi.com](https://peakoshi.com) · [X](https://x.com/peakoshi) · [LinkedIn](https://www.linkedin.com/in/victoriglesiascs/)

I build software and automated verification harnesses with AI coding agents, design online courses and learning tools at FIU Online, and publish reusable building blocks in Rust (a fast, memory-safe systems language).

### Live apps & tools

- **[GameDeck](https://gamedeck.gg)** ([case study](https://peakoshi.com/work/gamedeck)): Live game library for logging what you play, importing from Steam or CSV, and sharing public lists.
- **[CourseKit](https://coursekit.tools)** & **[CourseKit for Canvas](https://canvas.coursekit.tools)** ([case study](https://peakoshi.com/work/coursekit)): Free, browser-local Canvas course review tools mapped to all 44 Quality Matters standards with zero uploads.
- **[Civil 3D AI Starter](https://github.com/peakoshi/civil3d-ai-starter)** ([case study](https://peakoshi.com/work/civil3d)): Describe an Autodesk Civil 3D command in plain English and an AI agent writes and hot-loads the C# without restarting.
- **[Peak Bench](https://peakoshi.com/bench)**: Public benchmark where frontier AI models get one creative coding brief and one attempt, hand-scored against a published rubric.
- **[Instructional design](https://peakoshi.com/design)**: Seven years at FIU Online, master templates, Learning Compass, and People's Choice Golden Frame Award (2026).

### Reusable Rust building blocks

Eleven small, standalone libraries on [crates.io](https://crates.io/users/peakoshi) ([plain-English guide](https://peakoshi.com/crates)), extracted from my game engine and automated testing pipelines:

| Library | What it does | Area |
|---|---|---|
| [ldr-flip](https://github.com/peakoshi/ldr-flip) | Spots subtle visual bugs between two screenshots the way a human eye notices them. | Visual testing |
| [mapsample](https://github.com/peakoshi/mapsample) | Catches framerate hitches on Windows by pinpointing which function stalled. | Performance |
| [fracture-graph](https://github.com/peakoshi/fracture-graph) | Breaks 3D structures apart predictably and rewinds them cleanly for multiplayer games. | Game physics |
| [link-rehearsal](https://github.com/peakoshi/link-rehearsal) | Tests multiplayer netcode against packet loss and lag on a repeatable virtual clock. | Multiplayer QA |
| [shader-abi-diff](https://github.com/peakoshi/shader-abi-diff) | Catches mismatched graphics shader inputs in CI before they break a build. | Graphics CI |
| [spirv-validate](https://github.com/peakoshi/spirv-validate) | Validates Vulkan SPIR-V shaders cleanly in pure Rust with zero dependencies. | Graphics CI |
| [shortroom](https://github.com/peakoshi/shortroom) | Connects players directly in peer-to-peer game rooms using short join codes. | Networking |
| [atrac9](https://github.com/peakoshi/atrac9) | Decodes compressed game audio safely without pausing to allocate memory mid-frame. | Game audio |
| [loop-resample](https://github.com/peakoshi/loop-resample) | Resamples looping game audio cleanly without pops or seam clicks. | Game audio |
| [amd-pm4](https://github.com/peakoshi/amd-pm4) | Reads and validates low-level graphics card command streams safely in Rust. | GPU tools |
| [iso9660-joliet](https://github.com/peakoshi/iso9660-joliet) | Reads classic ISO 9660 and Joliet disk images safely with bounded parsing. | Filesystems |

### Open-source contributions

- **[pingdotgg/t3code](https://github.com/pingdotgg/t3code/pulls?q=is%3Apr+is%3Amerged+author%3Apeakoshi)**: 20+ merged fixes across web UI, Markdown parsing, search, locale formatting, worktrees, and voice dictation.
- **[odysseus-dev/odysseus](https://github.com/odysseus-dev/odysseus/pulls?q=is%3Apr+is%3Amerged+author%3Apeakoshi)**: 2 merged fixes for email port validation and test isolation.
- Full chronological record at [peakoshi.com/upstream](https://peakoshi.com/upstream).

### Earlier archived projects

- **[enfold](https://github.com/peakoshi/enfold)**: Local shared memory for AI agents with conflict resolution (SQLite + MCP, archived).
- **[enkeep](https://github.com/peakoshi/enkeep)**: Browser Markdown editor over plain files with graph view and MCP (archived).
