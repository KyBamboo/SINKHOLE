# ⛏️ SINKHOLE

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**Dig holes, trap robots, grab every gold bar.**
A dig-and-trap arcade platformer: eight levels of brick, ladders and monkey bars, robots that chase you and steal your gold, and bricks that grow back.

![The miner digs a hole, a robot runs into it, the miner walks across the robot's head, and the brick grows back and crushes it](docs/trap.gif)

## Quick start

**[▶ Play in your browser](https://kybamboo.github.io/SINKHOLE/)**, or play offline:

1. Download **`index.html`**. Rename it if you like, for example to `Sinkhole.html`.
2. Open it in Chrome, Edge, Firefox or Safari, on a computer or a phone.
3. Press **Start**, then move or dig to begin the level.

You don't install anything and you don't need internet. It's one self-contained file (about 60 KB) that makes no network requests, so it works offline. On a phone, turn it sideways.

## How it plays

You're a miner in a hard hat with a hand-held digger. Every level is full of gold bars and red robots. Collect all the gold and a hidden ladder appears. Climb it off the top of the screen to clear the level.

![The miner standing, running, climbing, hanging, falling and digging, and the robots chasing, climbing, hanging, trapped and carrying gold](docs/cast.png)

- **Digging.** You blast a hole diagonally down to your left or right. You can only dig plain red brick, and only when the space beside you is empty. You can't dig under a ladder, under gold, through grey concrete or straight down.
- **Robots can't see holes.** They run straight in and get stuck. While one is stuck you can walk across its head.
- **Bricks grow back.** A hole stays open for about 4 seconds, then fills in. A robot still inside is crushed and comes back at the top of the screen. One that fell in right away climbs out after 3 seconds, so dig ahead of a robot, not right in front of it.
- **Robots steal gold.** A robot carrying a bar wears it on its head, and the gold count shows "(1 held)". Trap it and it drops the bar beside the hole.
- **Watch your own holes.** Drop into one with no way out sideways and the brick gets you too.
- **Stuck?** Press **H** or tap **?**. The hint draws the route to the nearest gold and flashes every brick you need to dig.

![The hint: a dotted path from the miner to a flashing brick, with the gold bar underneath it outlined](docs/hint.png)

## Levels

| | |
|---|---|
| ![Level 1, First Dig: three floors of brick joined by ladders, with two gold bars hanging under the bottom floor](docs/level-1-first-dig.png) | ![Level 2, Monkey Bars: two towers joined by long bars across open air, with a brick island in the middle](docs/level-2-monkey-bars.png) |
| ![Level 3, The Vaults: concrete vaults with brick roofs, gold sealed inside](docs/level-3-the-vaults.png) | ![Level 4, False Floors: stacked brick floors, some with fake bricks](docs/level-4-false-floors.png) |
| ![Level 5, Pyramid: a stepped brick pyramid with gold in its chambers](docs/level-5-pyramid.png) | ![Level 6, Ladder Maze: floors and ladders with four robots](docs/level-6-ladder-maze.png) |
| ![Level 7, Catacombs: a grid of concrete-walled rooms](docs/level-7-catacombs.png) | ![Level 8, Gauntlet: long corridors, bars and five robots](docs/level-8-gauntlet.png) |

| Level | Gold | Robots | What's waiting |
|---|---|---|---|
| 1. First Dig | 8 | 1 | Two bars hanging under a floor. Dig down to them. |
| 2. Monkey Bars | 9 | 2 | Bars across open air. Let go to drop onto the gold below. |
| 3. The Vaults | 11 | 2 | Concrete vaults. Dig in through the roof, out through the floor. |
| 4. False Floors | 10 | 3 | Some bricks are fake, and a few gold bars sit right on top of them. |
| 5. Pyramid | 9 | 3 | Three chambers. Dig down through each floor in turn. |
| 6. Ladder Maze | 13 | 4 | Ladders everywhere and four robots on your tail. |
| 7. Catacombs | 11 | 3 | Sealed rooms. Get in from above, out through the floor. |
| 8. Gauntlet | 13 | 5 | Long corridors, monkey bars and five robots. |

Each level opens with a one-line tip. After level 8 it starts over at level 1, and the robots get faster every time round.

## Scoring

| | |
|---|---|
| Gold bar | 100 |
| Trapping a robot | 50 |
| Crushing a robot | 200 |
| Clearing a level | 1,000 and an extra life |

You start with five lives and can hold up to nine. Robots get a little faster every level. Your best score is saved in your browser.

## Controls

| | Keyboard | Phone / tablet |
|---|---|---|
| Move and climb | ← → ↑ ↓ or W A S D | Left pad |
| Dig left | Z | ◣ DIG |
| Dig right | X | ◢ DIG |
| Let go of a bar | ↓ | Pad down |
| Hint | H | ? (top) |
| Pause | P or Esc | II (top) |
| Restart the level (costs a life) | R | Pause, then Restart level |
| Sound on/off | M | ♪ (top) |
| Start | Enter or Space | Tap |

![SINKHOLE on a phone held sideways: the direction pad on the left, two DIG buttons on the right and the board in the middle](docs/phone.png)

## Good to know

- **Your high score is saved in the browser** on this computer. Clearing site data erases it.
- **Sound** starts after your first key press or tap (browsers require it). **M** turns it on and off.
- **It pauses itself** when you switch to another tab or window.
- **On a phone,** turn it sideways for the biggest board. It also works upright.
- **Embedded previews** (opening the file inside another app instead of a browser tab) may block saving. The game still runs there, but open it directly in a browser to keep your high score.
- **Built from scratch.** The art is drawn in code and every sound is synthesized, so the file has no images, no audio files and no libraries.

## Credits and license

Created by **Kyle Tucker**.

Released under the [MIT License](LICENSE). You're free to use, copy, change and share it as long as the copyright notice stays with it. Inspired by the dig-and-trap arcade games of the early 1980s; all code, art, levels and sounds in SINKHOLE are original.
