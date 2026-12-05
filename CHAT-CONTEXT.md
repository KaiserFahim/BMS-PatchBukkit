# Related saved chats

## Build PatchBukkit for Minecraft

Chat ID: 01a04752-3198-75e0-8bab-ce5d7ea46d10

Built successfully with no repository changes.

Use this file:

[patchbukkit.dll](</G:/Github Repos/PatchBukkit/rust/target/release/patchbukkit.dll>)

- Platform: Windows x86-64
- Size: 131.48 MB
- SHA-256: `01CABB9D2E5A229AC311BBF263041828E0D2FC1E1A4737DA2BDFEAB3308978F9`
- Requires Java 25+
- Target: PumpkinMC/Minecraft 26.2
- Paper API: `26.2.build.117-stable`
- Pumpkin dependency: `26.2-26.40`

This checkout specifically declares 26.2 in [build.gradle.kts](</G:/Github Repos/PatchBukkit/java/patchbukkit/build.gradle.kts:50>) and [PatchBukkitServerBuildInfo.java](</G:/Github Repos/PatchBukkit/java/patchbukkit/src/main/java/org/patchbukkit/PatchBukkitServerBuildInfo.java:38>). Compatibility with 26.1 or versions newer than 26.2 is not guaranteed.

Copy only `patchbukkit.dll` into your PumpkinMC `plugins/` directory. Start PumpkinMC, then place Bukkit/Paper/Spigot plugin JARs in `patchbukkit/patchbukkit-plugins/`.

