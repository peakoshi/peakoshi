<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/header-light.png">
  <img alt="victor / peakoshi" src="assets/header-light.png" width="100%">
</picture>

[Break a stone bridge, rewind it, and hit it again.](https://github.com/peakoshi/fracture-graph#stone-bridge-demo) The same two spans fall. The replay ends with the same state hash.

I build Rust and TypeScript tools for game developers. My projects check things a successful build can miss, from a flipped triangle to a backup with no orders in it.

[peakoshi.com](https://peakoshi.com) · [X](https://x.com/peakoshi) · [crates.io](https://crates.io/users/peakoshi) · [Peak Bench](https://peakoshi.com/bench)

### Products and starter kits

- **[Peak Bench](https://peakoshi.com/bench)** is a public benchmark where frontier models get one creative coding brief and one attempt under a strict byte cap, scored by hand.
- **[GameDeck](https://gamedeck.gg)** is a game library for logging what you play, importing from Steam or CSV ([CSV checker](https://gamedeck.gg/check-csv)), and sharing public lists.
- **[CourseKit](https://coursekit.tools)** checks Canvas courses in your browser without uploading files.
- **[Civil 3D AI Starter](https://github.com/peakoshi/civil3d-ai-starter)** lets you build and reload C# commands inside Autodesk Civil 3D (2024 to 2027) after a one-time setup, without restarting.

### Libraries and command-line tools

Find my Rust crates on [crates.io](https://crates.io/users/peakoshi) or [browse them by use case](https://peakoshi.com/crates). Each Node.js project has an install command in its README and a package on GitHub Releases.

| Area | Repository | What it does |
|---|---|---|
| Visual & replay | [fracture-graph](https://github.com/peakoshi/fracture-graph) | Breaks authored 3D support graphs deterministically and rewinds them with bit-identical BLAKE3 replay. |
| | [ldr-flip](https://github.com/peakoshi/ldr-flip) | Pure Rust port of NVIDIA LDR FLIP for perceptual screenshot diffs and Magma error heatmaps. |
| | [glb-parity](https://github.com/peakoshi/glb-parity) | Node.js · Compares GLB geometry and materials. Accepts reordered vertices and catches flipped triangles. |
| | [link-rehearsal](https://github.com/peakoshi/link-rehearsal) | Replays seeded multi-peer packet loss, jitter, and reordering for caller-owned datagrams on a virtual clock. |
| | [mapsample](https://github.com/peakoshi/mapsample) | Captures call stacks around Windows x64 framerate hitches with a rolling stall recorder and MSVC `/MAP` symbolizer. |
| Archives, DB & CI | [latest-yml-check](https://github.com/peakoshi/latest-yml-check) | Node.js · Checks Electron update feeds against GitHub release files. Catches renamed installers and verifies hashes with `--download`. |
| | [macos-floor](https://github.com/peakoshi/macos-floor) | Finds helpers and libraries that raise a Mac app's minimum OS version. Checks each architecture on Linux, Windows or macOS. |
| | [zip-splice](https://github.com/peakoshi/zip-splice) | Node.js · Edits ZIP files while preserving untouched local records byte for byte. |
| | [sqlite-backup-drill](https://github.com/peakoshi/sqlite-backup-drill) | Node.js · Restores a SQLite snapshot in scratch space and checks it against your own SQL rules. |
| | [shader-abi-diff](https://github.com/peakoshi/shader-abi-diff) | Flags changed SPIR-V buffer layouts, descriptor bindings, and specialization defaults in CI. |
| | [spirv-validate](https://github.com/peakoshi/spirv-validate) | Dependency-free `no_std` validator for a defined Vulkan 1.2 / 1.3 SPIR-V subset. |
| Audio & systems | [atrac9](https://github.com/peakoshi/atrac9) | Safe, allocation-free ATRAC9 audio decoder in pure Rust, verified against C LibAtrac9 on generated test streams. |
| | [loop-resample](https://github.com/peakoshi/loop-resample) | Resamples looping PCM game audio by wrapping windowed-sinc filter taps across loop boundaries. |
| | [shortroom](https://github.com/peakoshi/shortroom) | Host-routed P2P QUIC game rooms over iroh with short join codes and version-gated admission. |
| | [iso9660-joliet](https://github.com/peakoshi/iso9660-joliet) | Bounded, read-only `no_std` ISO 9660 and Joliet disc-image reader. |
| | [amd-pm4](https://github.com/peakoshi/amd-pm4) | Decodes, builds, walks indirect buffers, and tracks register state for AMD gfx7 (Sea Islands) PM4 streams. |

### Selected upstream fixes

- [delta #2452](https://github.com/dandavison/delta/pull/2452) restores every-N line numbers in Git blame output.
- [bat #4254](https://github.com/sharkdp/bat/pull/4254) removes a stray bottom border when an empty file is printed with `--show-all`.
- [zlib-rs #648](https://github.com/trifectatechfoundation/zlib-rs/pull/648) makes `inflateMark` report the end of a block correctly after fast decompression.
- [Rust MCP SDK #1594](https://github.com/modelcontextprotocol/rust-sdk/pull/1594) stops prompting for input after the last allowed retry.
- **[pingdotgg/t3code](https://github.com/pingdotgg/t3code/pulls?q=is%3Apr+is%3Amerged+author%3Apeakoshi)** includes my fixes for Markdown parsing, search, locale formatting, worktrees, and voice dictation.

[More merged contributions](https://github.com/search?q=is%3Apr+is%3Amerged+author%3Apeakoshi+-user%3Apeakoshi&type=pullrequests) · [Selected fixes with context](https://peakoshi.com/upstream)
