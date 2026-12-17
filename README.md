# Hollowmere

A tiny browser action RPG prototype set in the Sunken Chapel. The first slice is focused on movement, close-range combat, dodging, and clearing a single room.

## Play

Open [index.html](index.html) in a modern desktop browser. It has no build step or external dependencies.

## Controls

- **WASD** or **arrow keys** — move
- **Space** or **J** — sword strike
- **Shift** or **K** — dodge
- **Enter** — begin or retry

The goal is to defeat all five skeletons. You have five hearts; dodge through attacks and use the stone pillars to navigate the room.

## Prototype notes

The game uses a small HTML canvas with deliberately low-resolution pixel rendering. Art, collision, enemy behavior, and UI are all contained in `index.html`, so it is easy to tweak while the project is taking shape.
