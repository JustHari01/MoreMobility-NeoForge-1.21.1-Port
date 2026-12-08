# MoreMobility (UNOFFICIAL) — NeoForge 1.21.1

An unofficial NeoForge port of [MoreMobility by BlueShapes](https://github.com/BlueShapes/MoreMobility), an addon for [Automobility](https://modrinth.com/mod/automobility). This project is independently maintained and is not affiliated with or endorsed by the original authors.

## Features

- Netherite engine.
- Silver and race shopping cart automobile frames.
- Advanced Crop Harvester front attachment with a wider harvesting area.
- Configurable off-road speed reduction; off-road wheels receive a smaller reduction.
- Auto Mechanic Table recipes visible in EMI and JEI when either recipe viewer is installed.

## Requirements

- Minecraft 1.21.1.
- NeoForge 21.1 or newer.
- Automobility NeoForge 0.5.0.h or newer for Minecraft 1.21.1.

EMI and JEI integrations are optional and activate when the respective mod is installed.

## Build

Use Java 21 and the included Gradle wrapper:

```text
gradlew build
```

The built mod JAR is written to `build/libs/`.

## Verification

A clean build from this public source produced a JAR byte-identical to the prepared release (SHA-256 F30B7916E9893586F4E7FA04EED977575075CD87F49C8E03EAA869163503649B). An isolated Minecraft 1.21.1 dedicated server on NeoForge 21.1.265 loaded this port with Automobility 0.5.0.h, created a fresh world, and saved all dimensions on clean shutdown.

This smoke test checks server startup and world initialization only. The Automobility dependency logged two nonfatal missing-refmap warnings. Client vehicle rendering, driving and item interactions, recipe usability, and crop-harvester behavior have not been tested. The release is Alpha.

## Credits and license

The port is based on BlueShapes's MIT-licensed MoreMobility project. The original MIT license and required attribution are retained in `LICENSE`. The upstream `.editorconfig` is also preserved; MoreMobility credits [FabPose](https://github.com/YukkuriLaboratory/FabPose) for that file. See `THIRD-PARTY-NOTICES.md` for the FabPose MIT notice. The Netherite engine model and texture are the original MoreMobility assets. Automobility is a required separate mod and is not bundled here.

This unofficial port's code and release materials were prepared with AI assistance.
