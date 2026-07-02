# Combat HUD (Fabric, MC 1.21.1)

A client-side Fabric mod that adds a PVP combat HUD:

- **Target health bar** — shows above the crosshair when you're looking at a
  living entity (name, bar, exact HP).
- **Combo counter** — counts consecutive hits landed on a target; resets after
  ~3 seconds without a hit.
- **Attack cooldown bar** — small bar below the crosshair that fills up as
  your weapon's attack becomes ready (mirrors vanilla's attack indicator,
  but always visible and easy to restyle).

This is 100% client-side and only reads vanilla data (health, attack cooldown,
raycast target) — it doesn't automate clicking, aim, or anything that would
count as a cheat, so it's safe to use on servers that only ban actual hacks
(though **anti-cheat/mod policies vary by server — check the rules of any
server you plan to join**).

## Build it yourself

Requirements: JDK 21, and Gradle (the wrapper jar isn't included in this
download since it's a binary file — generate it once with a local Gradle
install, or just open the folder in IntelliJ IDEA, which sets it up
automatically when you open a Gradle project).

```bash
cd combathud
gradle wrapper --gradle-version 8.10.2   # one-time, only if ./gradlew is missing
./gradlew build
```

The compiled jar will be in `build/libs/combathud-1.0.0.jar`.
(First build downloads Minecraft/Fabric and generates mappings — it needs
internet access and will take a few minutes.)

## Install

1. Install [Fabric Loader](https://fabricmc.net/use/) for Minecraft 1.21.1.
2. Download and install [Fabric API](https://modrinth.com/mod/fabric-api) for 1.21.1.
3. Drop `combathud-1.0.0.jar` into your `.minecraft/mods` folder.
4. Launch the Fabric profile.

## Before you build: double-check versions

`gradle.properties` pins specific Minecraft/Yarn/Loader/Fabric API versions.
Fabric API in particular publishes new builds often. If the build fails on
dependency resolution, check https://fabricmc.net/develop/ for the current
recommended `fabric_version` for Minecraft 1.21.1 and update it there.

## Customizing

- Positions, sizes, and colors for each element live in
  `src/client/java/net/combathud/client/CombatHudRenderer.java`.
- Combo timeout (currently 60 ticks / 3 seconds) is set in
  `CombatTracker.COMBO_TIMEOUT_TICKS`.
- Want a settings screen (toggle elements, reposition via drag) instead of
  hardcoded values? That's a natural next step — ask and it can be added
  using Cloth Config or a simple custom options screen.
