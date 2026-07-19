# BLOB — Crystal Island

A cheerful little **3D mini-RPG** in the browser. You're a light-blue smiley blob
on a grassy oval island dotted with trees, rocks and pebbles. A miner digs up
**gold** for you; spend it at the **shop** on swords, food and upgradeable
**potions**, then dive into the **dungeon** to battle colored enemy blobs — and
the occasional **boss** — for even more gold.

## Play

Open `index.html` in any modern browser — no build step, no install. Everything
(including the 3D engine) is bundled into the single file. You can also play the
shareable web version as an Artifact.

## Controls

| Input | Action |
|---|---|
| W A S D / Arrows | Move the blob |
| Space | Hop |
| G | Slash attack |
| Y | Spin attack |
| E | Open / close backpack |
| Q | Eat food |
| 1 / 2 / 3 | Drink potion in that belt slot |
| F (or tap the button) | Use the shop or the dungeon door |
| P / Esc | Pause |
| Touch | On-screen joystick + buttons; tap the prompt to enter the shop/dungeon |

## How it works

- **The miner** in the corner digs up gold for you over time — pay to **upgrade
  him** so he digs faster.
- **The shop** (the striped market stall) sells:
  - **Swords** — Wooden, Iron, Diamond. Any sword can be **upgraded** for more damage.
  - **Potions** — Speed, Strength, Regeneration, Poison. Any potion can be **upgraded**.
  - **Food** — apples and bread that heal you.
  - **Miner upgrades**.
- **Apples** are rare: they grow on the **trees** (three kinds — bushy, pine and
  palm), **fall and bounce** to the ground, and you pick them up by bumping them.
- **Your belt** has 5 slots: **food** on the left, **three potions** in the middle,
  and your **weapon** on the right. Press **E** for the full 3×4 backpack.
- **Trees and rocks are solid** — you bump into them instead of walking through.
- **The dungeon** (the purple portal): fight waves of colored AI blobs for gold.
  Every 4th wave is a **BOSS WAVE** with a big horned blob worth lots of gold. If
  you run out of health you faint and lose some of your gold, then wake up back
  on the island.

## Tech

- Built with [Three.js](https://threejs.org) (bundled inline).
- Pure vanilla JavaScript, WebGL, and the Web Audio API for sound effects.
- No external assets or network calls — one self-contained file.
