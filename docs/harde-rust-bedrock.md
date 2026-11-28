# StarBedrock — Engineering Roadmap

## Product goal

Build a mobile-first Minecraft Bedrock client for Android, with Rust as the primary implementation language. StarBedrock is the product name; Starling is the inherited codebase and must not be presented as proof of Bedrock compatibility.

## Architecture boundary

Reuse only independently useful Android platform, rendering, input, diagnostics, asset-loading and performance components after reviewing their dependencies and licenses. Replace or isolate Java Edition-specific game rules, protocol, world formats, authentication and mod APIs. Do not keep Java as a required runtime or gameplay dependency in the final Bedrock client. Do not delete working upstream code until an equivalent replacement passes tests.

## Milestones

### A — Android package reliability
- Verify package ID, APK structure, ABI, native library presence, alignment and signing in CI.
- Test installation and launch on physical ARM64 Android devices.
- Keep one persistent release keystore; debug signing is for CI testing only.
- Add reproducible crash reports and installation diagnostics.

### B — Rust Bedrock networking
- Implement the transport required by current Bedrock, starting with NetherNet/WebRTC signaling and lifecycle.
- Treat RakNet as legacy only; Bedrock 26.60 deprecated and removed client RakNet connectivity.
- Pin the protocol schema to Bedrock 26.66 / protocol 2225 and generate or validate packet codecs from versioned schema data.
- Add packet-level fixtures and integration tests before connecting the game state.

### C — Microsoft account authentication
- Implement the supported Microsoft OAuth authorization flow and Xbox Live/XSTS/Minecraft services exchange.
- Store refresh/session tokens using Android secure storage.
- Never collect or store a Microsoft account password.

### D — Bedrock game implementation
- Implement login, resource-pack negotiation, player/world state, chunks, blocks, entities, inventory, movement, dimensions, chat and disconnect/reconnect.
- Implement Bedrock world formats separately from Java Anvil worlds.
- Validate each subsystem against a real Bedrock Dedicated Server.

### E — Rust mod system
- Define hmod and hnmod package specifications, versioned Rust interfaces, capabilities, permissions, dependency resolution and sandboxing.
- Build a compatibility checker and reject unsafe or incompatible native modules.
- Do not claim old Starling/Horizon mod compatibility without a tested adapter.

### F — Mobile experience and performance
- Audit portrait/landscape layouts, touch controls, keyboard, mouse and gamepad.
- Profile CPU, GPU, memory, frame pacing and thermal throttling on real Android devices.
- Optimize measured bottlenecks; do not promise fixed FPS.

### G — Automated releases
- Build and validate ARM64 APKs on every relevant push.
- Publish a GitHub Release automatically when a starbedrock-vMAJOR.MINOR.PATCH tag is pushed.
- Attach APK and SHA-256 checksum.
- Require a persistent signing key for update-compatible production releases.

## Definition of done

A milestone is complete only when source code exists, CI passes, and the feature passes its relevant device or Bedrock Dedicated Server integration tests. A roadmap, mock screen, protocol constant or successful APK build is not feature completion.
