# 3D Tanks Game

A local two-player tank battle built in Unity. Players fight across a desert arena in round-based matches until one tank wins enough rounds to claim victory.

This project follows the [Unity Tanks Tutorial](https://learn.unity.com/project/tanks-tutorial) (originally presented at Unite Boston 2015) and extends it into a complete playable game with managers, audio mixing, UI, and camera systems.

## Gameplay

- Two tanks spawn at opposite sides of the arena each round.
- Destroy the opposing tank to win the round.
- The first player to win **5 rounds** wins the game.
- Between rounds, tanks reset to their spawn points and a short countdown plays before combat resumes.
- Shell damage falls off with distance from the explosion, so positioning matters.

## Controls

Both players share one keyboard.

| Action | Player 1 | Player 2 |
|--------|----------|----------|
| Move forward / back | W / S | Up / Down arrow |
| Turn left / right | A / D | Left / Right arrow |
| Fire (hold to charge) | Left Ctrl | Right Ctrl |

Hold the fire key to charge shot power. Release to fire, or hold until maximum charge for the strongest shot.

## Requirements

- **Unity Editor:** 2022.1.24f1 (see `ProjectSettings/ProjectVersion.txt`)
- **Platform:** Windows, macOS, or Linux (editor); standalone builds target desktop platforms

## Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/Marziehkhanum/Tank-Game.git
   ```
2. Open the project folder in Unity Hub.
3. Select Unity **2022.1.24f1** when prompted.
4. Open `Assets/Scenes/Main.unity`.
5. Press **Play** to start a match.

## Project Structure

| Path | Description |
|------|-------------|
| `Assets/Scenes/` | Main game scene and lighting data |
| `Assets/Scripts/` | Gameplay, tank, camera, and manager scripts |
| `Assets/Prefabs/` | Tank, shell, explosion, and environment prefabs |
| `Assets/AudioMixers/` | Main audio mixer for gameplay sounds |
| `Documentation/` | Technical project report |
| `Screenshots/` | Gameplay and menu screenshots |
| `Trailer/` | Game trailer video (placeholder) |

## Screenshots

<p align="center">
  <img src="Screenshots/tanks.jpg" width="600" alt="Tanks arena overview">
  <br>
  <img src="Screenshots/playing.jpg" width="600" alt="Gameplay in progress">
  <br>
  <img src="Screenshots/winner_annoucement.jpg" width="600" alt="Round winner announcement">
</p>

## Credits

- Based on the official [Tanks Tutorial](https://learn.unity.com/project/tanks-tutorial) assets and curriculum.
- [Tanks Assets on the Asset Store](https://assetstore.unity.com/packages/essentials/tutorial-projects/tanks-tutorial-46209)
- Third-party notices: `Assets/Tanks!_Third-PartyNotice.txt`

## License

See third-party notices in the repository for asset licensing details.
