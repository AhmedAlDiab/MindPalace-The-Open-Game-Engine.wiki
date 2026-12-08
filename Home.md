# MindPalace Wiki

Android-first deterministic 2D/3D Rust game engine and AI-native headless CLI.

## Live Renders

| Star Sweeper (`m2_arcade`) | Hybrid 3D (`m4_hybrid_3d`) |
|---|---|
| <img src="images/star-sweeper.png" width="240" alt="Star Sweeper 2D Arcade" /> | <img src="images/hybrid-3d.png" width="240" alt="M4 Hybrid 3D + 2D HUD" /> |
| 2D pooled arcade · `4,253,590 B` `arm64-v8a` APK · `0` hot-loop heap allocs | Lit rotating 3D cube (`Depth24Plus`) + 2D MSDF HUD · `3,973,382 B` `arm64-v8a` APK |

## Wiki Pages

- [Getting Started](Getting-Started) — Toolchain setup (`Rust 1.96+`, `NDK 28.2.13676358`, `Gradle 9.3.1`, `AGP 9.1.1`, `wgpu 31.0.0`), `mp doctor`, desktop preview, and Android APK/AAB builds.
- [CLI Reference](CLI-Reference) — All `mp` subcommands, `--json` and `--no-daemon` rules, exit codes `0–4`, and `mindpalace.toml` schema.
- [Architecture](Architecture) — Workspace crates (`mp_core` through `mp_android`), deterministic 60 Hz simulation, single-encoder `RenderPipeline` 3D+2D composition, zero-alloc gates, and Android lifecycle.
- [Android & Monetization](Android-and-Monetization) — 16 KB alignment (`0x4000` + `zipalign`), `< 5,000,000 B` base APK gate, feature-gated AdMob/LevelPlay/Billing/Play Games v2, event-driven `EngineShim` JNI, and `MessageId` table (`0x0001–0x003F`).
- [AI Agent Workflow](AI-Agent-Workflow) — Headless `validate` / `sim --expect` / `snap` / `build android` loop with machine-readable `--json` output and exit-code branching.

## Verified Metrics (2026-12-08)

| Gate / Metric | Verified Result |
|---|---|
| Workspace tests | `139 passed, 0 failed` |
| Zero-allocation suites | `5/5` passed (`0` heap allocations in `mp_audio`, `mp_render_2d`, `mp_render_3d`, `mp_runtime`, `m2_arcade`) |
| `m2_arcade` `arm64-v8a` APK / AAB | `4,253,590 B` APK · `8,339,038 B` AAB · hash `1781c3e031c5840f` (600 ticks, seed 42, `test-input.json`) |
| `m4_hybrid_3d` `arm64-v8a` APK | `3,973,382 B` (`4/4` `0x4000` alignment + `zipalign` PASS · 50/50 lock/unlock stress PASS) |
| `mp bench --quads 2000 --frames 600` | `avg_batch_build_ms 0.3118` · `max 0.9183` · `p95_frame_ms 0.7935` |
| Fresh `2d-arcade` scaffold | `600` ticks, seed `42` → `04f1d8d81584f121` |

## Repository Links

- [CHANGELOG](https://github.com/AhmedAlDiab/MindPalace-The-Open-Game-Engine/blob/main/CHANGELOG.md)
- [CONTRIBUTING](https://github.com/AhmedAlDiab/MindPalace-The-Open-Game-Engine/blob/main/CONTRIBUTING.md)
