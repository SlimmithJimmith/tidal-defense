# Tidal Defense game module

See the [main README](../README.md) for the game overview, controls, setup instructions, and team credits.

This directory is the Gradle project root. Open it when importing the project into an IDE.

## Development commands

Run these commands from this directory:

| Command | Purpose |
| --- | --- |
| `./gradlew lwjgl3:run` | Launch the desktop game |
| `./gradlew lwjgl3:jar` | Build the application JAR in `lwjgl3/build/libs` |
| `./gradlew clean` | Remove generated build output |

On Windows, replace `./gradlew` with `.\gradlew.bat`.

## Modules

- `core`: Gameplay, menus, entities, and score persistence.
- `lwjgl3`: Desktop launcher and distribution tasks.
- `assets`: Game resources included in the desktop build.

The project was initially generated with [gdx-liftoff](https://github.com/libgdx/gdx-liftoff).
