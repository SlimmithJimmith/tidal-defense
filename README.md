# Tidal Defense

![Tidal Defense title artwork](game/assets/Title.png)

A 2D arcade game built with Java and libGDX as a school team project. Play as a lifeguard, move along the bottom of the screen, and clear waves of sea creatures before they reach you.

## Gameplay

- Fish and shark formations with increasing difficulty.
- An octopus boss every seventh level, with smaller enemies to dodge.
- Collectible power-ups that improve movement and projectile performance.
- Menus, background music, sound effects, and music volume controls.
- A local top-ten leaderboard that saves scores between sessions.

## Controls

| Action | Input |
| --- | --- |
| Move left | **A** or **Left Arrow** |
| Move right | **D** or **Right Arrow** |
| Shoot | **Space** or **Left Mouse Button** |
| Select menu options | Mouse |

## Run locally

You need a **Java 17 JDK**, a desktop environment with graphics and audio support, and an internet connection for the first dependency download. The Gradle wrapper is included; a separate Gradle installation is not required.

### macOS or Linux

```bash
git clone https://github.com/SlimmithJimmith/tidal-defense.git
cd tidal-defense/game
./gradlew lwjgl3:run
```

### Windows PowerShell

```powershell
git clone https://github.com/SlimmithJimmith/tidal-defense.git
cd tidal-defense\game
.\gradlew.bat lwjgl3:run
```

For IDE development, open the `game` directory as a Gradle project.

## Build a JAR

From the `game` directory:

```bash
./gradlew lwjgl3:jar
```

On Windows, use `.\gradlew.bat lwjgl3:jar`. The configured output is `game/lwjgl3/build/libs/TidalDefense-1.0.0.jar`, relative to the repository root.

## Project structure

| Directory | Purpose |
| --- | --- |
| [`game/core`](game/core) | Game logic, enemies, player controls, menus, and leaderboard |
| [`game/lwjgl3`](game/lwjgl3) | Desktop launcher and packaging configuration |
| [`game/assets`](game/assets) | Images, fonts, interface assets, and audio |

The project uses libGDX 1.13.1 and the included Gradle 8.14.3 wrapper. Its Gradle daemon is configured for Java 17.

## Team

Developed collaboratively by **Brendan Boyko, Jimi Ruble, Mehdi Khazaal, and James Watson**.

James's contributions include [LibGDX setup](https://github.com/SlimmithJimmith/tidal-defense/commit/dad894c29ddfbd8c7c9260c45248c051ec72bf7b), [player firing](https://github.com/SlimmithJimmith/tidal-defense/commit/a6bff6eb39b83b106b42c0af04add0bc95f16448), and [scorekeeping, leaderboard, and enemy movement](https://github.com/SlimmithJimmith/tidal-defense/commit/29156586164ac8cb0a5ab5ada79330f637d89f1e). This repository represents the team's combined work on an educational game prototype.
