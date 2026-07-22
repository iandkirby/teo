# BLOB — Crystal Island

A cheerful, growing **3D mini-RPG** in the browser. You're a light-blue smiley
blob on a small grassy island. Gather **wood**, **stone** and **gold**, spend them
at the **totem** to unlock new **stone islands** (a "little universe" that grows as
you play), fight the **monsters** that roam them, crack open **treasure chests**,
shop for gear, and battle in the **dungeon**.

## Play

Open `index.html` in any modern browser — no build step, no install. Everything
(including the 3D engine) is bundled into the single file. You can also play the
shareable web version as an Artifact.

## Controls

| Input | Action |
|---|---|
| W A S D / Arrows | Move the blob |
| Space | Hop |
| G | Slash attack (or chop a tree / break a rock with the axe) |
| Y | Spin attack |
| E | Open / close backpack |
| Q | Eat food |
| 1 / 2 / 3 | Drink potion in that belt slot |
| F (or tap the button) | Use the shop, dungeon door, totem, or open a chest |
| P / Esc | Pause |
| Touch | On-screen joystick + buttons; tap the prompt to interact |

## Resources & growing your world

- **Wood** comes from **chopping trees**, **stone** from **breaking rocks** — both
  need the **Chopper Axe** (buy it in the shop). Trees and rocks drop pickups you
  walk over, and they **grow back** after a while. Gold comes from the miner,
  fights, and chests.
- The **Totem** lets you **spend wood + stone + gold to build a new island**. Each
  new island is a **stone island** that appears connected by a bridge — your world
  keeps growing.
- **New islands have monsters** (colorful angry blobs) you fight in the overworld
  with `G` / `Y`, and a **treasure chest** with gold and loot inside.

## The rest

- **The blob miner** in the big walk-in mine digs up gold and can be upgraded.
- **The shop** sells upgradeable **swords + axe**, **potions** (speed, strength,
  regen, poison), and **food**.
- **Your belt**: food (left), 3 potions (middle), weapon (right). `E` opens the 3×4
  backpack.
- **The dungeon** (purple portal): fight waves of enemies for gold; every 4th wave
  is a **boss wave**. Fainting costs some gold.

## Tech

- Built with [Three.js](https://threejs.org) (bundled inline).
- Pure vanilla JavaScript, WebGL, and the Web Audio API for sound effects.
- No external assets or network calls — one self-contained file.
