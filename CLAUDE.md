# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Axiom2d is an LLM-optimized 2D game engine written in Rust. The engine is complete (10 engine crates + `axiom2d` facade + `demo`, 1100+ tests). A physics-based card game has been built on top (`card_game` + `card_game_bin` crates, 530+ tests). The full architectural vision is documented in `docs/Axiom_Blueprint.md`. Completed implementation milestones are in `docs/Completed_Milestones.md`. The active work backlog lives in `docs/BACKLOG.md`. Design principles are codified in `docs/architecture_bible.md`.

## Current Focus: Card Game

The card game's core implementation (Phases A–H2) is **complete** — physics drag-and-drop, flip animation, hand inventory, stash grid with pages/hover preview, camera drag, visual feedback, and the `CardGamePlugin` are all done.

**Next steps** are tracked in `docs/BACKLOG.md`. The archived roadmap and debt audit are in `docs/archive/` for historical context.

### Working on new features

1. **Wire new systems into `card_game_bin/src/main.rs`**. Every new ECS system must be registered in the `setup()` function with the correct `Phase` and ordering constraints (`.after()`, `.chain()`). A system that only exists in the library crate with tests but is never added to a schedule in the binary **does not exist in the game**. Always verify with `cargo build -p card_game_bin`.
2. Update the memory file if new public types/traits/systems were added.
3. Run `cargo fmt --all`.
4. If new workspace dependencies were added, mention them in the Development Environment section.

### Before committing

Generated build output is bounded by policy: default dev/test and release profiles disable incremental caches, dependencies keep no debug information, and ordinary release output is stripped. Local UI smoke reuses `target/ui-smoke-local`; CI uses `target/ui-smoke-ci/run-<run>-<attempt>` and retains uploaded evidence for 14 days. Coverage overwrites `quality/coverage/` and retains its uploaded report for 14 days. Run `pwsh -NoProfile -File .\scripts\check-build-artifact-policy.ps1` to detect drift. Do not run `cargo clean` while retained UI or diagnostic failure evidence still needs review; it removes all `target/` output.

### Engine changes

When modifying engine crates (e.g. `engine_physics`), keep the engine's test suite passing.

## Development Environment

This project is developed with **RustRover on Windows**. **Claude Code also runs on Windows natively** (PowerShell). The repo lives at `C:\Users\siriu\RustroverProjects\Axiom2d`.

**Rust toolchain**: stable-x86_64-pc-windows-msvc. Standard cargo commands:

```powershell
cargo build              # Build the library
cargo test               # Run all tests
cargo test <test_name>   # Run a single test by name
cargo clippy             # Lint (pedantic, workspace-configured)
cargo fmt --all          # Format all crates
```

The project uses Rust edition 2024. Dependencies are declared at the workspace level: `glam` (math), `thiserror` (errors), `winit` (windowing), `wgpu` (GPU rendering), `pollster` (async blocking), `bytemuck` (safe type casting for GPU buffers), `bevy_ecs` (standalone ECS), `guillotiere` (2D texture atlas rect packing), `image` (PNG decoding for embedded assets), `lyon` (2D vector path tessellation), `fundsp` (audio DSP graph synthesis), `rapier2d` (2D physics engine), `proptest` (property-based testing, dev-dep across 7 crates), `insta` (snapshot testing with RON feature, dev-dep across 3 crates), `image-compare` (SSIM visual regression comparison, optional dep in engine_render behind `testing` feature + dev-dep), `ttf-parser` (TTF font outline parsing for vector text rendering), `rand` + `rand_chacha` (seeded RNG for card signature generation), `quick-xml` (XML/TSX parsing for Tiled tileset files, used by `tiled-to-shapes`).

### Windows Environment Notes

- **File locking**: Both RustRover and Claude Code access the same files. Avoid concurrent builds — they share the same `target/` directory and lock file.
- **Target triple**: The toolchain compiles for `x86_64-pc-windows-msvc` by default. Any platform-specific code or dependencies should target Windows.
- **Line endings**: Git and editors should be configured for consistent line endings. RustRover may default to CRLF; ensure `.gitattributes` or git config handles this.
- **Snapshot testing (insta)**: To accept new snapshots, use `cargo insta accept` or rename `.snap.new` → `.snap` manually.

### Clippy Configuration

Workspace-level clippy lints are configured in the root `Cargo.toml` under `[workspace.lints.clippy]`. All crates inherit via `[lints] workspace = true`. The `pedantic` group is enabled as warnings with selective allows for noisy lints (cast lints, `module_name_repetitions`, `must_use_candidate`, etc.). `unwrap_used` is promoted to warn — use `.expect("reason")` in production code. Test files in `tests/` directories use `#![allow(clippy::unwrap_used)]` at the crate level.

### CI Workflows

Three GitHub Actions workflows in `.github/workflows/`:
- **`ci.yml`** (pushes to `master` and PRs to `master`): check-only formatting, Clippy, build, tests, audit, actionlint, and visual regression — it never writes or pushes fixes.
- **`codeql.yml`** (pushes to `master`, PRs to `master`, and weekly): CodeQL Rust analysis.
- **`quality.yml`** (daily at 06:00 UTC + manual `workflow_dispatch`): Clippy, audit, docs, coverage, udeps, shader validation, dead code, duplicate detection, **soft-gate ratchet check**, and micro-mutations — expensive checks run on a schedule to conserve Actions minutes.

### Quality Gate

A 3-tier ratcheting gate enforces that code quality only improves over time. Full design: `docs/QUALITY_GATE.md`. Baseline thresholds: `docs/QUALITY_BASELINE.ron`.

- **Hard gates** (must be zero): clippy warnings, CVEs, unused deps, doc warnings, dead code, WGSL errors
- **Soft ratchets** (cannot regress): test count, smell markers (TODO/FIXME/HACK), unsafe blocks, unwrap() in prod
- **Trend advisories** (warn only): magic literals, function length, nesting depth, file length

**Local check**: `./scripts/quality-gate-check.sh [--diff|--soft|--hard|--update|--install-hooks]`
**Git hooks**: `./scripts/quality-gate-check.sh --install-hooks` sets up `pre-commit` (soft ratchets, <1s). Hooks live in tracked `.githooks/` configured via `core.hooksPath`. Hard gates run in CI only — no pre-push hook (commit+push always paired, pre-commit sufficient).

When quality improves (e.g., test count increases), run `--update` locally and review the resulting baseline change. Intentional regressions require an override entry in the baseline RON file with a reason.

Mutation testing (`cargo-mutants`) is run locally via the `/mutant-hunt` skill in Claude Code — too slow for CI. A **micro-mutation** job runs daily in `quality.yml` (1 random source file, stochastic coverage over time). Results are tracked in `quality/MICRO_MUTATIONS.md`, updated by `scripts/micro-mutations.sh`, and uploaded as an artifact; CI does not commit or push them.

## GitHub Delivery Workflow

- Ideas enter the linked `All Repositories` Project through `/add-backlog-idea` as Backlog issues.
- `/refine-backlog-item` prepares an issue as a Todo PBI.
- `/next-ticket` implements and pushes one issue branch; `/submit-draft-pr` creates its draft pull request.
- A reviewer agent runs the review on its own and posts its findings, and the finding cap stays as it is. Then one fix pass checks each finding against the current code and applies the ones that hold up. Use `/complete-pr` to merge once the required checks pass. The owner does not need to accept the findings first.
- `/complete-pr` alone marks work ready, merges, confirms the linked issue, and deletes the branch.

## Architecture

The engine follows a **Bevy-inspired archetypal ECS** pattern optimized for LLM code generation. Key design principles:

- **Archetypal ECS**: Entities with identical component sets stored together. Systems are plain functions with typed parameters (e.g., `Query<(&mut Position, &Velocity)>`). Uses `bevy_ecs` as a standalone crate, wrapped by `engine_ecs`.
- **Code-defined assets**: All assets (sprites, audio, shaders, tilemaps) are expressed as Rust code or RON data — no binary asset files. Uses `lyon` for vector graphics, `fundsp` for audio synthesis, WGSL for shaders. **Terrain assets** are generated at build time: `card_game/build.rs` reads TSX tileset files from `assets/terrain/`, runs them through `tiled-to-shapes`, and writes `OUT_DIR/terrain.rs`; `card_game/src/terrain/mod.rs` includes this via `include!(concat!(env!("OUT_DIR"), "/terrain.rs"))`. If `assets/terrain/` is empty the build script emits a stub with an empty tileset.
- **Trait-abstracted hardware**: Every hardware-dependent subsystem (renderer, audio, input) hides behind a trait with null/mock implementations for testing. Canonical test pattern: `World` + `Schedule` without touching hardware.
- **Flat workspace of crates**: Layout under `crates/` — `engine_core`, `engine_render`, `engine_app`, `engine_ecs`, `engine_input`, `engine_scene`, `engine_audio`, `engine_physics`, `engine_assets`, `engine_ui`, `axiom2d` (facade + DefaultPlugins), `card_game` (game logic library), `card_game_bin` (binary entry point), `demo` (solar system smoke test), and `particle_poc` (standalone GPU particle-simulation proof-of-concept — PBD compute-shader solver in WGSL + Rapier2D machine physics, see `docs/ParticleIdle.md`). Standalone tools live under `tools/` — `living-docs` (doc generator), `img-to-shape` (image-to-vector-shape conversion library + codegen for card art `.rs` files), `img-to-shape-gui` (egui desktop app for interactive image-to-shape conversion), `tiled-to-shapes` (Tiled TSX tileset → Rust terrain shape codegen; used as a `[build-dependencies]` entry in `card_game` to emit `OUT_DIR/terrain.rs` at compile time). Virtual manifest at root. A Flutter GPS companion app lives under `mobile/gps_companion/` (separate Dart project, not part of the Cargo workspace).

### Scheduling Phases

`Startup → OnEnable → FixedUpdate → AsyncFixedUpdate → OnCollision → Input → Update → Async → Animate → LateUpdate → OnBecameVisible → Render → PostRender → AsyncEndOfFrame → OnPause → OnDisable → OnDestroy → WaitForVBlank` — 18 phases implemented as `engine_ecs::schedule::Phase` enum with `ScheduleLabel` derive. The sequence is frozen with an enforcement test. `Startup` runs once on the first frame (gated by `App::startup_executed`). `FixedUpdate` runs N times per frame based on the `FixedTimestep` accumulator. All other phases run exactly once per frame.

### Render Pipeline

`Clear → Atlas Upload → Camera Prepare → Splash Camera → Sprite Pass → Shape Pass → Post-Process → Present`

**Do NOT create separate render passes for different draw types** (e.g., a separate text pass). Draw types that need to participate in the same `(RenderLayer, SortOrder)` ordering must be interleaved in a single sorted pass. The card game uses `unified_render_system` (in `engine_ui`) which draws shapes and text together in sort order, preventing text from rendering on top of shapes that should occlude it. Vector text rendering uses `ttf-parser` + lyon tessellation through the existing shape pipeline — no separate GPU pipeline needed.

## API Design Conventions

- Components use `#[derive(Component)]` — no manual registration
- Configs use plain structs with `Default` — LLMs handle `..Default::default()` reliably
- NewType wrappers for type safety (e.g., `Pixels(f32)`, `Seconds(f32)`, `TextureId(u32)`)
- Enums over magic numbers for constrained states (e.g., `BlendMode`, `RenderLayer`)
- Limit trait indirection to 2 levels max
- Each crate exports a `prelude` module
- Events use `EventBus<T>` (generic, in `engine_core`) — implement the `Event` marker trait on a struct, insert `EventBus::<MyEvent>` as a resource. Do NOT create per-type buffer structs (e.g., `FooEventBuffer`); the generic bus replaced all of those.

## Testing Strategy

- Test naming: `when_action_then_outcome` hybrid style (skip `given_` when precondition is obvious)
- Test body structure: `// Arrange` / `// Act` / `// Assert` section markers
- **`/// @doc:` annotations**: Every test function should have a `/// @doc:` doc-comment describing what behavior it verifies. These are consumed by the `living-docs` tool to generate a test index. Keep them one line, present tense, focused on the contract being tested.
- **Single-binary test consolidation**: Tests live in crate-level `tests/suite/` directories, not inline `#[cfg(test)]` modules. Each crate has a single `tests/main.rs` entry point that declares `mod suite;`, and `tests/suite/mod.rs` lists all test modules. This compiles one test binary per crate instead of one per file, cutting `target/` size by ~50% and eliminating hundreds of duplicate link steps. Each test module is named with underscored source paths: `src/card/interaction/pick.rs` → `tests/suite/card_interaction_pick.rs`. Tests only access `pub` API — do not test private/`pub(crate)` items. When adding new test files, add them to `tests/suite/` and register them in `tests/suite/mod.rs`. Crates with only one test file (e.g., `engine_ecs`, `engine_assets`) keep the file directly in `tests/` without the `suite/` indirection.
- Deterministic game loop: fixed timestep, injectable mock time, seeded RNG (`ChaCha8Rng`)
- Use `BTreeMap` or fixed-seed `ahash` instead of `HashMap` where iteration order matters
- Property-based testing with `proptest` for physics invariants, serialization roundtrips, ECS invariants
- Visual regression via wgpu headless mode with SSIM comparison (0.99 threshold)
- Snapshot testing with `insta`
- Target: `cargo-nextest` as test runner for parallel execution

### What NOT to test

Only test **behavior you wrote**, not language or framework guarantees. The following test categories are banned:

- **Prelude/re-export tests**: Don't test that `use crate::prelude::*` makes types available. Real usage catches missing re-exports at compile time.
- **Derive tests**: Don't test that `Clone`, `Copy`, `PartialEq`, `Debug`, `Hash` derives work. Rust's derive macros are not broken.
- **Struct construction tests**: Don't test that `Foo { x: 1 }.x == 1`. Rust structs store their fields.
- **Resource insertion tests**: Don't test that `world.insert_resource(X); world.get_resource::<X>().is_some()`. The `#[derive(Resource)]` macro from bevy_ecs works.
- **Component spawn tests**: Don't test that `world.spawn(C)` makes `C` queryable. Same reasoning as Resource insertion.
- **Trivial default tests**: Don't test that `Default` returns the value written in `impl Default`. If the default matters for correctness, test it through the system that depends on it.
- **Boxing/trait-object tests**: Don't test that `Box::new(X) as Box<dyn Trait>` compiles. Compilation is the test.
- **Serde roundtrip tests on derived impls**: Don't test that `Serialize`/`Deserialize` roundtrips work on types that only use `#[derive(Serialize, Deserialize)]`. Serde's derive macros are not broken. Only test serialization when there is a custom `Serialize`/`Deserialize` impl or when the serialized format is part of a public contract (e.g., save files, network protocol).
- **PartialEq tests on derived impls**: Don't test that `PartialEq` correctly distinguishes enum variants or struct fields when using `#[derive(PartialEq)]`. Rust's derive macros are not broken.
- **Constructor-echo tests**: Don't test that `Foo::new(10, 10, 3)` produces `width=10, height=10, pages=3`. If the constructor stores its arguments, that's a language guarantee. Only test constructors that compute or validate.
- **Compile-fail tests**: Don't add tests or doctests that are expected to fail compilation, including `compile_fail` examples. We are not testing the compiler.
- **Panic-guard tests**: Don't write tests whose only assertion is "does not panic" (named `*_does_not_panic`, `*_no_panic`, or equivalent). A test that runs code and asserts nothing about state proves nothing about behavior — the function signature already guarantees it won't panic at the type level, and if it can panic the fix is to add a real behavioral assertion.
- **Structural invariant tests**: Don't test properties that are guaranteed by construction or math — e.g., "axis values are within bounds" when the constructor enforces it, or "rarity is one of the five enum variants" when the function's return type is that enum. These tests cannot fail unless Rust's type system breaks.
- **Null-path tests**: Don't test that a system leaves state unchanged when it has no entities or input to act on (e.g., `when_no_camera_entity_then_system_does_not_panic`, `when_zero_scroll_delta_then_zoom_unchanged`). If the system body is `for x in query { … }` and the query is empty, the loop body never runs — the assertion is trivially true by construction.

**Do test**: Custom logic (arithmetic operators, conversion functions like `from_u8`), system behavior (clear_system, time_system, input_system), non-trivial algorithms (FixedTimestep.tick accumulator math), and design constraints (no-clamping on Rect values).

### Required test categories

Every roadmap step or feature PR must include at least one **behavioral test** — a test that exercises the outcome a player would observe, not the internal method calls made to achieve it. Good behavioral tests:
- Assert on game state (card is in hand, card has no physics body) not on spy logs (remove_body was called)
- Don't care about implementation order — they survive refactors
- For system chains, test through the real schedule when the interaction between systems is the thing that matters

Spy-based tests (SpyRenderer, SpyPhysicsBackend captures) are acceptable for verifying rendering output and physics API usage, but the primary assertion should always be on the resulting game state.

## Workflow Efficiency

**Aggressively streamline.** When a session hits a dead end, backtracks, or discovers the "real" fix after trying alternatives, record the lesson in a memory file so future sessions skip straight to the solution.

### Rules

1. **First attempt wins or gets documented.** If you try approach A, it fails, and approach B works — write a memory note explaining why B is correct and why A fails. Next session should never repeat A.
2. **Record environment-specific gotchas immediately.** Windows environment issues, cargo quirks, bevy_ecs version-specific API differences, clippy false positives — anything that cost time to figure out goes into memory the moment it's resolved.
3. **No re-discovery.** Before starting any non-trivial task, check memory for prior solutions. If a memory exists, use it. Don't re-derive from first principles what a previous session already learned.
4. **Compact lessons, not journals.** Memory entries should be actionable: "X doesn't work because Y — do Z instead." Not a narrative of the debugging session.
5. **Update stale lessons.** If a previously recorded workaround is no longer needed (e.g., a dependency updated), delete or update the memory entry rather than leaving it to confuse future sessions.
