# Hollowmere

A tiny browser action RPG prototype set in the Sunken Chapel. The first slice is focused on movement, close-range combat, dodging, and clearing a single room, with a procedural chiptune soundtrack.

<p align="center">
  <a href="https://centaxbtw.github.io/Oh-god/"><img src="https://img.shields.io/badge/▶%20PLAY%20HOLLOWMERE-Enter%20the%20Chapel-705b3d?style=for-the-badge" alt="Play Hollowmere"></a>
</p>

## Play

The **Play Hollowmere** button opens the game directly in your browser. Press Enter to begin; the music starts after that first input, as browsers require user interaction before playing audio. Use the **MUSIC ON/OFF** button to mute or resume it.

For offline play, open [index.html](index.html) in a modern desktop browser. There is no build step or external dependency.

## Controls

- **WASD** or **arrow keys** — move
- **Space** or **J** — sword strike
- **Shift** or **K** — dodge
- **Enter** — begin or retry
- **MUSIC ON/OFF** — toggle the soundtrack

The goal is to defeat all five skeletons. You have five hearts; dodge through attacks and use the stone pillars to navigate the room.

## Prototype notes

The game uses a small HTML canvas with deliberately low-resolution pixel rendering. Art, collision, enemy behavior, music, and UI are all contained in `index.html`, so it is easy to tweak while the project is taking shape.
