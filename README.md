# Hollowmere

A tiny browser action RPG prototype set in the Sunken Chapel. Fight through one room with mouse-aimed melee attacks, special abilities, and a procedural chiptune soundtrack.

<p align="center">
  <a href="https://centaxbtw.github.io/?v=4c7b91e6ae2cfe94"><img src="https://img.shields.io/badge/▶%20PLAY%20HOLLOWMERE-Enter%20the%20Chapel-705b3d?style=for-the-badge" alt="Play Hollowmere"></a>
</p>

## Play

Choose **Start Game** on the title screen or press **Enter** to enter the chapel. Open **Settings** to adjust music volume, screen shake, or reduced motion. Changes apply immediately and are saved in this browser when local storage is available.

During a fight, **Esc** or **Settings** pauses the game. Choose **Resume** or press **Esc** again to continue. You can also end the run and return to the title screen.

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
- **Esc** — open or close settings during combat, or return to the title screen after victory or defeat
- **MUSIC ON/OFF** — toggle the soundtrack

The in-game action bar shows your health, regenerating mana, and ability cooldowns. Soul Pulse costs 18 mana, Ember Arc 22, Frost Nova 30, Shadowstep 24, and Heal 35. Defeat all five skeletons to clear the chapel.

## Prototype notes

The game uses a small HTML canvas with deliberately low-resolution pixel rendering. Art, collision, enemy behavior, abilities, music, and UI are all contained in `index.html`, so it is easy to tweak while the project is taking shape.
