# Harde Rust Bedrock — Development Plan

## Product definition

Harde Rust Bedrock is a mobile-first Rust client based on the Starling fork. The initial compatibility target remains Minecraft: Java Edition. The product differentiator is a Bedrock-inspired Android experience, not a claim to contain or reproduce Microsoft's proprietary Bedrock engine.

## Non-negotiable engineering rules

1. Preserve working Starling/Horizon game logic, world formats, authentication, server connections and resource loading.
2. Do not replace systems with mock implementations or placeholder UI.
3. Make changes in small, reviewable commits and keep upstream attribution and third-party notices.
4. Measure performance before and after each optimization. Never promise a fixed FPS across devices.
5. Keep Android as the primary target; avoid regressions on other supported build targets.
6. Do not bundle Minecraft assets, game jars or proprietary Bedrock code. Players provide their own legally obtained game files.

## Current foundation

The inherited codebase already includes Android packaging, native Rust gameplay, editable touch layouts, Bedrock-style control modes, Bedrock inventory layout, controller/input support, shader/resource-pack handling, and Horizon's mod system. These are existing capabilities to verify and refine, not features to rewrite from scratch.

## Milestones

### M0 — Fork identity and build stability
- Establish Harde Rust Bedrock branding independently from upstream Starling.
- Keep application identifiers, signing keys, storage directories and update channels isolated from upstream builds before publishing APKs.
- Verify clean ARM64 Android builds and retain a reproducible build procedure.
- Keep upstream sync documented.

### M1 — Mobile UX audit
- Audit every screen at phone portrait and landscape sizes.
- Make touch control presets easy to select: Bedrock-like, joystick, D-pad and customizable.
- Ensure buttons can be moved, resized, hidden and rebound without breaking gameplay.
- Review inventory, crafting, pause, settings, chat and HUD for touch ergonomics.
- Preserve keyboard, mouse and gamepad behavior.

### M2 — Performance profiling
- Capture CPU, GPU, memory, frame-time and thermal baselines on representative Android devices.
- Profile chunk meshing/loading, render submission, texture uploads, entity rendering and UI.
- Add safe device presets and configurable render scale, FPS cap, simulation distance and particle density where supported.
- Prefer frame pacing and sustained performance over short peak-FPS claims.
- Test long sessions for thermal throttling, memory growth and lifecycle/resume crashes.

### M3 — Compatibility and content
- Keep Java Edition server/world compatibility as the first supported network and save target.
- Improve .hmod and resource-pack workflows using the inherited mod/content APIs.
- Treat Fabric .jar compatibility as a separate research project; it requires a Java/Fabric runtime or explicit porting and cannot be promised by a Rust fork alone.
- Investigate Bedrock protocol interoperability separately. It is not implied by Bedrock-like controls or UI.

### M4 — Release engineering
- Add CI checks for formatting, linting, tests and Android build artifacts.
- Use a distinct Harde package ID, app label, icon, update endpoint and signing key.
- Publish clear compatibility notes, known limitations and reproducible diagnostics.

## Definition of done

A change is complete only when it builds for its intended target, has relevant automated or manual tests, preserves existing behavior outside its scope, and includes measured evidence for performance claims.