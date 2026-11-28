# Ruby Swarm

**[▶ Play in your browser](https://evgeniyzk.github.io/ruby-swarm/)**

![The Hive boss firing a ring of bullets at the player](screenshot.jpg)

You are a shard of cyan light trapped in a wine-dark arena. Wave after wave, a swarm of hunters closes in, and every one of them wants you gone. You fire automatically, so your job is to move, aim, dash and survive.

## How it plays

- **Auto-fire, manual skill.** Aim with the mouse and weave through the swarm. Dash straight through enemies: you can't be hit mid-dash, and the dash cuts down whatever is in your path.
- **Supernova.** Kills charge your meter. When it's full, release a shockwave that wipes the screen and erases every bullet in flight.
- **Build your run.** Defeated enemies drop experience shards. Each level offers three of twelve upgrades: spread shot, piercing rounds, chain explosions, arc lightning, orbiting blades, critical hits and more. No two runs play the same.
- **Combo multiplier.** Keep killing without getting hit and your score multiplier climbs to ×12.

## The swarm

- **Drones.** Fast chasers with an eye that tracks you.
- **Splitters.** Burst into three smaller hunters when destroyed.
- **Spitters.** Keep their distance and fire at you.
- **Lancers.** Show their attack line first, then charge.
- **Tanks.** Slow and heavy, and they release a ring of bullets when they die.
- **The Hive.** A boss that arrives every fifth wave with three attack patterns. It gets angrier at half health.

## Feel

Screen shake, slow motion when you're hit, a background grid that ripples with every explosion, and sound effects generated live in the browser. No audio files.

## Controls

| Action | Keyboard / mouse | Touch |
|---|---|---|
| Move | WASD / arrow keys | Left-thumb stick |
| Aim | Mouse | Automatic |
| Dash | Space / right click | Dash button |
| Supernova | Q or E | Nova button |
| Pause | P / Esc | Pause button |
| Mute | M | Sound button |

## Run it locally

Download `index.html` and open it in any modern browser. That's it.

## Tech

One self-contained `index.html`: vanilla JavaScript and the Canvas 2D API. Sound comes from the Web Audio API. No frameworks, no build step, no assets. Your best score is saved in your browser.

## License

[MIT](LICENSE)
