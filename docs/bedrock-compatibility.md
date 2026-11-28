# Bedrock compatibility reference

## Target version

As of 28 November 2026, the latest stable Bedrock release identified here is Minecraft Bedrock 26.66, released 18 November 2026. Mojang's versioned protocol documentation lists network protocol 2225 for 1.26.66.

Official references:
- https://github.com/Mojang/bedrock-protocol-docs/releases
- https://mojang.github.io/bedrock-protocol-docs/changelog/

## Transport requirements

Do not build a new 26.66 client around RakNet alone. Bedrock Dedicated Server moved to NetherNet as its default transport in 26.50, and Bedrock 26.60 deprecated and removed client RakNet connectivity. A modern implementation must investigate and implement the supported NetherNet/WebRTC signaling and transport path. RakNet may only be retained for explicitly tested legacy endpoints where the client version and server still permit it.

## Current implementation status

StarBedrock currently inherits Starling/Horizon's Rust implementation of Minecraft Java Edition. It does not currently implement Bedrock 26.66 gameplay, Bedrock multiplayer transport, Bedrock authentication, or Bedrock world/save compatibility. A Bedrock-inspired HUD, touch controls, or inventory layout is not protocol compatibility.

## Required implementation layers

1. Bedrock transport: NetherNet/WebRTC signaling and connection lifecycle; legacy RakNet only if separately justified and tested.
2. Protocol 2225: versioned packet schemas, serialization, compression, encryption/session setup, login and play state.
3. Microsoft identity: supported OAuth flow, Xbox Live/XSTS and Minecraft services token exchange, with secure token storage and no password collection.
4. Game state: Bedrock world/chunk formats, block and item registries, entities, player movement, inventory transactions, interactions, dimensions, resource packs and UI.
5. Content/mod API: explicit versioned Rust ABI and sandbox boundaries for hmod and hnmod; define package format, permissions, dependency resolution and compatibility checks. Do not claim compatibility with Starling/Horizon mods without a real adapter.
6. Verification: tests against a local Bedrock Dedicated Server and at least one current public Bedrock server, with packet captures, login, spawn, movement, block interaction, inventory, disconnect/reconnect and resource-pack tests.

## Release policy

Do not advertise Bedrock 26.66 support until a real account login and real Bedrock server gameplay test suite pass. Until then, releases must clearly identify the inherited Java Edition compatibility and list Bedrock support as not implemented.
