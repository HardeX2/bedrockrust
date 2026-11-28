# Bedrock compatibility reference

As of 28 November 2026, the newest Bedrock release identified for this project is **Minecraft Bedrock 26.66**, published 18 November 2026. The Mojang Bedrock protocol documentation release identifies network protocol **2225** for 1.26.66.

This is a compatibility target/reference only. Harde Rust Bedrock currently inherits Starling's Rust implementation of Minecraft Java Edition. A Bedrock-inspired HUD, touch controls or inventory does not make the client Bedrock-compatible. Actual Bedrock multiplayer requires implementing and testing the Bedrock network protocol (RakNet transport, login/authentication, packet serialization, world/player state and version-specific behavior). Bedrock world/save compatibility is a separate project.

Do not advertise 26.66 server support until a real Bedrock server connection and gameplay test suite pass.
