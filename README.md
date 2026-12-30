# Realistic G-Class SUV — Forge 1.12.2

GitHub Actions project for a standalone Minecraft Forge 1.12.2 vehicle mod.

The complete editable Gradle project and resources are stored in `RealisticGClassMod-source.zip`. The workflow extracts that project, builds it with Java 8 and Gradle 4.10.3, and uploads the resulting mod JAR as an Actions artifact.

## Build

1. Open the **Actions** tab.
2. Select **Forge 1.12.2 build** and run it, or push a commit to trigger it automatically.
3. Open a successful run and download the **RealisticGClass-Forge-1.12.2** artifact.
4. Extract the artifact ZIP and put the `.jar` in the Minecraft 1.12.2 `mods` folder.

The code has not been compiled or run in Minecraft locally. Treat the first Actions result and a test launch in Forge as the build verification.
