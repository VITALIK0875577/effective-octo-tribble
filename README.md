# Realistic G-Class SUV — Forge 1.12.2

The Forge 1.12.2 project is built by GitHub Actions with Java 8 and Gradle 4.10.3.

## Latest build

- Workflow: **Forge 1.12.2 build**
- Run: [#23 — successful build](https://github.com/VITALIK0875577/effective-octo-tribble/actions/runs/52760512589)
- Artifact: **RealisticGClass-Forge-1.12.2**
- Output JAR: `RealisticGClass-1.12.2-1.0.0.jar`
- Target: Minecraft 1.12.2, Forge 14.23.5.2847, Java 8.

The workflow restores the checked-in source archive payload, applies the MCP stable_39 API-name fixes, compiles the Forge mod, verifies the JAR contains `mcmod.info`, and uploads it to Actions Artifacts.

## Download and install

Open [Actions → successful run #23](https://github.com/VITALIK0875577/effective-octo-tribble/actions/runs/52760512589), download **RealisticGClass-Forge-1.12.2**, extract the artifact ZIP, and copy the contained `.jar` into `.minecraft/mods`. Start Minecraft 1.12.2 with Forge.

## Verification notes

The GitHub Actions job completed successfully, the artifact was downloaded, and the JAR archive passed an integrity check. Its mod metadata, main mod class, item icon texture, and sound registry file are present.

A launch inside the Minecraft client and a multiplayer/server test have **not** been performed. The current vehicle implementation is an initial playable build, not a fully validated simulation; some of the requested interactions, camera behavior, and detailed vehicle physics still need in-game testing and refinement.
