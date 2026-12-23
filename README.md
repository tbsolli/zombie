[![Grave Shift](docs/grave-shift.svg)](https://tbsolli.github.io/zombie/)

<p align="center"><strong><a href="https://tbsolli.github.io/zombie/">Play Grave Shift</a></strong> · <a href="#how-to-play">How to play</a> · <a href="#run-locally">Run locally</a> · <a href="https://tbsolli.github.io/">All projects</a></p>

Send a zombie crew up a mine shaft, then take the wheel of a bulldozer while they work. Both mines share a gold balance, so a good run at the crusher can buy the Power upgrade your crew needs.

<p align="center">
  <img src="docs/mine.png" width="31%" alt="Zombie miners below the first shaft with TNT, treasure chests and gold veins">
  <img src="docs/dozer.png" width="31%" alt="A yellow bulldozer pushing silver toward the first crusher">
  <img src="docs/garage.png" width="31%" alt="Garage with the Neon finish selected and three equipment upgrades">
</p>

## Two mines, one gold balance

| Zombie Mine | Dozer | Garage |
| --- | --- | --- |
| Merge your crew and clear shafts | Push minerals into crushers across 24 stages | Upgrade the blade, traction and guards |

## How to play

**Zombie Mine** — Tap an exposed block or drag a zombie onto it. Miners keep digging after the block breaks. Hit a TNT barrel to start a chain reaction. Clear the shaft to climb, and upgrade Power every three shafts.

**Crew** — Merge two miners of the same level. If all eight slots are full and every miner has a different level, select a miner and choose **Buy & merge**. You can also sell a miner to free a slot.

**Dozer** — Hold above the blade to drive uphill. Steer gently to keep the pile together and push it into the purple rollers. Drive up to a striped gate to unlock the next mineral tier. There are 24 stages from Silver to Opal.

**Garage** — Widen the blade, improve traction, or fit side guards to keep stones from spilling. Try any of the six free finishes.

## Saves and updates

Progress saves automatically in the current browser on this device. Clearing site data removes the save. Use **Pause → Update Game** to save and reload the latest published version.

## Run locally

Open [index.html](index.html) in a browser. The entire game runs in one file with HTML5 Canvas, CSS and vanilla JavaScript. No build tools or downloads are required beyond that file. The images in `docs/` are for this README only.

To test over HTTP, run the following command in the repository and open [localhost:8000](http://localhost:8000/).

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Local and GitHub Pages saves are separate.
