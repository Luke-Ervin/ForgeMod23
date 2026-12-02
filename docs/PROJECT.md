# ForgeMod23

A Minecraft mod built on Forge. Right now the project is the unmodified Forge
starter template (the MDK). No custom content has been added yet.

## Versions

| Setting | Value |
|---|---|
| Minecraft | 1.21.10 |
| Forge | 60.0.10 |
| Mappings | official, 1.21.10 |

These live in `gradle.properties`.

## Current mod identity

The template's placeholder names are still in place:

| Setting | Value |
|---|---|
| Mod ID | `examplemod` |
| Mod name | Example Mod |
| Version | 1.0.0 |
| Package | `com.example.examplemod` |

Renaming the mod means changing these in `gradle.properties` and moving the
Java package under `src/main/java` to match.

## Layout

- `src/main/java/com/example/examplemod/ExampleMod.java`: the mod's entry point
- `src/main/java/com/example/examplemod/Config.java`: the mod's config options
- `src/main/resources/META-INF/mods.toml`: mod metadata Forge reads at load time
- `src/main/resources/pack.mcmeta`: resource pack metadata

## Building and running

```bash
./gradlew build
```

The built jar ends up in `build/libs/`. To launch a test game with the mod
loaded:

```bash
./gradlew runClient
```

See `README.txt` for Forge's own setup notes.
