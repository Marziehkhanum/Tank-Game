# 3D Tanks Game — Technical Project Report

## Overview

3D Tanks Game is a two-player, round-based arena shooter developed in Unity. The project demonstrates core game-development concepts: input handling, physics-based movement, projectile systems, health and damage, UI, audio mixing, and game-state management through coroutines.

The implementation is derived from the Unity Learn **Tanks Tutorial** and organized into modular scripts under `Assets/Scripts/`.

## Repository Layout

```
3D-Tanks-Game-Unity/
├── Assets/
│   ├── Animators/          # Environment animation controllers
│   ├── AudioClips/         # Engine, weapon, and explosion sounds
│   ├── AudioMixers/        # MainMix — grouped audio routing
│   ├── Editor/             # Editor-only utilities
│   ├── Fonts/              # UI typography (Bowlby One)
│   ├── Materials/          # Tank, terrain, and building materials
│   ├── Models/             # FBX environment and tank meshes
│   ├── Prefabs/            # Reusable game objects
│   ├── Profiles/           # Post-processing profile
│   ├── Scenes/             # Main.unity — primary playable scene
│   ├── Scripts/            # C# gameplay code (see below)
│   └── Sprites/            # UI sprites (aim arrow, health wheel)
├── Documentation/          # This report
├── Packages/               # Unity package manifest
├── ProjectSettings/        # Editor and player configuration
├── Screenshots/            # Repository imagery
└── Trailer/                # Promotional video assets
```

## Script Architecture

### Managers (`Assets/Scripts/Managers/`)

| Script | Responsibility |
|--------|----------------|
| `GameManager.cs` | Orchestrates the match loop (round start → play → end), spawns tanks, tracks round/game winners, and reloads the scene when a player reaches the win threshold. |
| `TankManager.cs` | Per-player configuration: spawn point, color tinting, win count, and enabling/disabling tank control between phases. |

`GameManager` drives gameplay through a coroutine chain:

1. **RoundStarting** — reset tanks, disable input, position camera, show round number.
2. **RoundPlaying** — enable tank control until one tank remains.
3. **RoundEnding** — disable input, tally scores, display round or game winner.

### Tank (`Assets/Scripts/Tank/`)

| Script | Responsibility |
|--------|----------------|
| `TankMovement.cs` | Reads axis input (`VerticalN` / `HorizontalN`), moves and rotates the Rigidbody, and cross-fades engine idle/driving audio. |
| `TankShooting.cs` | Charge-and-release firing using `FireN` input; spawns shell prefabs with variable launch force; updates aim slider UI. |
| `TankHealth.cs` | Tracks health, updates the on-tank health slider, and triggers explosion VFX/audio on death. |

### Shell (`Assets/Scripts/Shell/`)

| Script | Responsibility |
|--------|----------------|
| `ShellExplosion.cs` | On impact, applies explosion force and distance-based damage to tanks within radius, then plays particle/audio effects. |

### Camera (`Assets/Scripts/Camera/`)

| Script | Responsibility |
|--------|----------------|
| `CameraControl.cs` | Orthographic follow camera that averages active tank positions, dynamically zooms to keep all tanks in frame, and snaps at round start. |

### UI (`Assets/Scripts/UI/`)

| Script | Responsibility |
|--------|----------------|
| `UIDirectionControl.cs` | Keeps world-space UI elements (health wheel, aim arrow) aligned correctly relative to the camera. |

## Key Features

### Round-Based Match Flow

- Configurable rounds-to-win (`m_NumRoundsToWin`, default 5).
- Start and end delays between phases for readability.
- Draw detection when both tanks are eliminated in the same round.

### Tank Combat

- Physics movement via `Rigidbody.MovePosition` / `MoveRotation`.
- Charge mechanic: minimum and maximum launch force with audio feedback.
- Falloff damage from shell explosions based on proximity.

### Audio

- Separate audio sources for movement and shooting per tank.
- `MainMix.mixer` groups gameplay audio for level balancing.
- Background music, engine loops, charging/fire clips, and explosion sounds.

### Visual Feedback

- Per-player color tinting on tank meshes.
- Health wheel UI with color gradient (green → red).
- Particle systems for shell and tank explosions.
- Dust trail prefab for movement feedback.

## Scene and Prefabs

**Primary scene:** `Assets/Scenes/Main.unity`

| Prefab | Purpose |
|--------|---------|
| `Tank.prefab` | Player-controlled tank with movement, shooting, health, and UI |
| `Shell.prefab` | Projectile with explosion trigger |
| `ShellExplosion.prefab` | Impact VFX and audio |
| `TankExplosion.prefab` | Death VFX when health reaches zero |
| `LevelArt.prefab` | Environment props (buildings, terrain features) |
| `PumpJack.prefab` | Animated environment element |
| `DustTrail.prefab` | Movement particle trail |

## Input Configuration

Input axes are defined in `ProjectSettings/InputManager.asset`:

- Player 1: `Vertical1`, `Horizontal1`, `Fire1` (WASD + Left Ctrl)
- Player 2: `Vertical2`, `Horizontal2`, `Fire2` (Arrow keys + Right Ctrl)

## Build Configuration

- **Editor version:** Unity 2022.1.24f1
- **Build scene:** `Assets/Scenes/Main.unity` (configured in `EditorBuildSettings.asset`)
- **Render pipeline:** Built-in render pipeline with post-processing profile

## Development Notes

- Tutorial reference assets (`_Completed-Assets/`, `_Complete-Game.unity`) were removed during repository cleanup to avoid duplicate scripts and prefabs alongside the active implementation in `Assets/Scripts/` and `Assets/Prefabs/`.
- Generated Unity folders (`Library/`, `Temp/`, `Logs/`, `UserSettings/`) are excluded via `.gitignore`.
- The `TutorialInfo/` folder remains from the original Unity project template and provides in-editor readme support.

## Future Improvements

- Add a main menu and pause screen.
- Support gamepad input for each player.
- Add AI opponent for single-player mode.
- Replace placeholder trailer folder with a recorded gameplay video.
