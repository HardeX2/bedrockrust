<p align="center">
  <img src="https://img.shields.io/badge/StarBedrock-Android-4A90E2" alt="StarBedrock Android">
  <img src="https://img.shields.io/badge/core-Rust-orange?logo=rust&logoColor=white" alt="Rust">
  <img src="https://img.shields.io/badge/target-Bedrock%2026.66-3B9C54" alt="Bedrock 26.66 target">
  <img src="https://img.shields.io/badge/status-early%20development-orange" alt="Early development">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-3B2F7E" alt="MIT license"></a>
</p>

# StarBedrock

**StarBedrock is an Android-first, Rust-focused Minecraft Bedrock client project.** It is being developed from the Starling/Horizon codebase, with the long-term goal of replacing Java Edition-specific game, network, authentication, world and mod layers with native Bedrock implementations.

> **Important — current build is not a Bedrock client yet.** The inherited game implementation is Minecraft Java Edition. Bedrock 26.66 / protocol 2225 is the development target, not currently supported gameplay. Do not use this project expecting to join Bedrock servers or open Bedrock worlds yet.

## Project goals
- Native Rust game and networking implementation; no Java runtime as the final gameplay engine.
- Current Bedrock transport and protocol, including NetherNet/WebRTC requirements.
- Microsoft account authentication through supported OAuth and Xbox/Minecraft services flows.
- Bedrock world, chunk, block, entity, inventory and resource-pack compatibility.
- Rust-native, versioned .hmod and .hnmod mod APIs.
- Mobile-first touch controls, keyboard/mouse/gamepad support and measured performance tuning.
- Automated ARM64 APK validation and tagged GitHub releases.

## Current state
| Area | Status |
|---|---|
| Android ARM64 APK build | CI build passed; physical installation still needs verification |
| App identity | Renamed to StarBedrock in the Android label and APK filename |
| Bedrock 26.66 protocol | Target only; not implemented |
| Bedrock multiplayer transport | Not implemented |
| Microsoft Bedrock account login | Not implemented |
| Bedrock worlds and gameplay | Not implemented |
| .hmod / .hnmod | New Rust mod API not implemented; inherited mod behavior is not Bedrock compatibility |
| Automatic GitHub releases | Workflow configured for starbedrock-vMAJOR.MINOR.PATCH tags; must pass CI on the updated branch |
| Production signing | Requires a persistent release keystore in GitHub Actions secrets |

See [the compatibility status](docs/bedrock-compatibility.md) and [engineering roadmap](docs/harde-rust-bedrock.md).

## Build artifacts and releases
Development pushes and pull requests build an ARM64 APK artifact in [GitHub Actions](https://github.com/HardeX2/bedrockrust/actions). Once the release workflow is merged and verified, pushing a tag such as starbedrock-v0.1.0 will build, validate and publish an APK plus SHA-256 checksum.

For update-compatible releases, configure these repository Actions secrets before publishing:
- HARDE_ANDROID_KEYSTORE_BASE64
- HARDE_ANDROID_KEY_ALIAS
- HARDE_ANDROID_STORE_PASSWORD
- HARDE_ANDROID_KEY_PASSWORD

Without a persistent keystore, CI uses a temporary debug key. Such builds are for testing only and are not suitable for installing future updates over the same app.

## Safety and compatibility
- Do not enter Microsoft passwords into StarBedrock. Authentication must use the official browser-based authorization flow.
- Do not install native mods from untrusted sources.
- Do not advertise Bedrock support until login and gameplay tests pass against a real Bedrock Dedicated Server.
- Preserve upstream attribution, licenses and third-party notices. StarBedrock is unofficial and is not associated with Mojang or Microsoft.

## Contributing
Contributions are welcome. Focus on small changes with tests and device/server evidence. The roadmap definition of done applies to every compatibility claim.

## License
See [LICENSE](LICENSE) and the third-party notices. Minecraft is a trademark of Mojang/Microsoft; this project is unofficial.