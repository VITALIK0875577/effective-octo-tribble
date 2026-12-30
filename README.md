# Realistic G-Class SUV — Forge 1.12.2

This repository contains the GitHub Actions build workflow for the standalone Forge 1.12.2 vehicle project.

## Add the source archive

Download `RealisticGClassMod-source.zip` from the ChatGPT conversation and upload it to the **root** of this repository, keeping that exact filename. Use **Add file → Upload files → Commit changes**. The workflow will then automatically:

1. Verify and extract the source archive.
2. Install Java 8 and Gradle 4.10.3.
3. Run `gradle clean build` for Forge 1.12.2.
4. Publish the resulting JAR as the `RealisticGClass-Forge-1.12.2` Actions artifact.

## Download the mod

After a successful run, open **Actions → Forge 1.12.2 build → latest successful run → Artifacts**, download `RealisticGClass-Forge-1.12.2`, extract it, and put the `.jar` in the Minecraft 1.12.2 `mods` folder.

## Verification status

The project archive was generated and its ZIP structure was checked locally. A GitHub Actions run could not complete its archive-verification step because the source file transfer into the repository was incomplete. No successful compile or in-game test is being claimed until a successful Actions run and a Forge test launch are completed.
