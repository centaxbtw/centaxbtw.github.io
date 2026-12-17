# Hollowmere

A tiny browser action RPG prototype set in the Sunken Chapel. Fight through one room with mouse-aimed melee attacks, special abilities, and a procedural chiptune soundtrack.

<p align="center">
  <a href="https://centaxbtw.github.io/?v=170ee385ec65f116"><img src="https://img.shields.io/badge/▶%20PLAY%20HOLLOWMERE-Enter%20the%20Chapel-705b3d?style=for-the-badge" alt="Play Hollowmere"></a>
</p>

## Play

The **Play Hollowmere** button opens the game directly in your browser. Press Enter to begin; the music starts after that first input, as browsers require user interaction before playing audio. Use the **MUSIC ON/OFF** button to mute or resume it.

For offline play, open [index.html](index.html) in a modern desktop browser. There is no build step or external dependency.

## Controls

- **WASD** or **arrow keys** — move
- **Mouse** — aim
- **Left click**, **Space**, or **J** — sword strike
- **Right click** — Soul Pulse, a close-range burst
- **1** — Ember Arc, a forward sweep
- **2** — Frost Nova, damages and briefly freezes nearby enemies
- **3** — Shadowstep, dash in the aimed direction with brief invulnerability
- **4** — heal one heart
- **Shift** or **K** — dodge
- **Enter** — begin or retry
- **MUSIC ON/OFF** — toggle the soundtrack

The in-game action bar shows your health, regenerating mana, and ability cooldowns. Ability mana costs are: Soul Pulse 18, Ember Arc 22, Frost Nova 30, Shadowstep 24, and Heal 35. Mana regenerates over time. Defeat all five skeletons to clear the chapel.

## Prototype notes

The game uses a small HTML canvas with deliberately low-resolution pixel rendering. Art, collision, enemy behavior, abilities, music, and UI are all contained in `index.html`, so it is easy to tweak while the project is taking shape.
