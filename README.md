[![Grave Shift](docs/grave-shift.svg)](https://tbsolli.github.io/zombie/)

<p align="center"><strong><a href="https://tbsolli.github.io/zombie/">Play Grave Shift</a></strong> · <a href="#how-to-play">How to play</a> · <a href="#run-locally">Run locally</a> · <a href="https://tbsolli.github.io/">All projects</a></p>

Send a zombie crew up a mine shaft, then take the wheel of a bulldozer while they work. Zombies earn **gold** for hiring and mining upgrades. Crushers produce **parts** for vehicles, equipment and gates.

<p align="center">
  <img src="docs/mine.png" width="31%" alt="Zombie miners below the first shaft with TNT, treasure chests and gold veins">
  <img src="docs/dozer.png" width="31%" alt="A yellow bulldozer pushing silver toward the first crusher">
  <img src="docs/garage.png" width="31%" alt="Mag Loader with its magnetic blade and the next crusher order">
</p>

## Two mines, two ways to progress

| Zombie Mine | Dozer | Garage |
| --- | --- | --- |
| Merge your crew and clear shafts | Push minerals into crushers across 24 stages | Upgrade the blade, traction and guards |

## Heart of the Mine

Tap the folded map in either mode to see your next goal. Clear shaft 500, build the Titan and bring 10 Opal lenses to the map to extract the Heart.

| Shaft | Unlock |
| --- | --- |
| 25 | The factory makes a gear per 10 rocks, an alloy per 10 Emerald or higher rocks, and a lens per 10 Opal. Higher ores count toward all eligible recipes. |
| 50 | Upgrade the Mag Loader to a Drill Tank with 12 gears and 450 parts for 18% more speed. |
| 100 | Early gems give three crystals. |
| 150 | TNT and targeted blasts deal 30% more damage. |
| 200 | Miners gain 25% damage. |
| 300 | Upgrade the Drill Tank to a Titan Excavator with 24 alloy and 1,800 parts for a wider blade and double crusher speed. |
| 500 | Clear the Heart shaft and extract the Heart on the map for one Dark Crystal. |

Spend a Dark Crystal on the map for a permanent 15% miner damage bonus. Keep mining or confirm Prestige to start at shaft 1 with a fresh crew, gold balance and mining upgrades. Each new world adds 10% rock health. Lab progress, crystals, factory stock, vehicle builds and quarry progress carry over.

## Specialist crew and guardians

Select a zombie in **Crew** to switch roles for free. Merging keeps the receiving worker’s role.

| Role | Shaft | Ability |
| --- | --- | --- |
| Miner | 1 | Standard pick |
| Bomber | 1 | Blasts a 3×3 area every fifth swing |
| Driller | 3 | Pierces two more tiles uphill |
| Golden | 6 | Earns 50% extra gold on direct finishing blows |
| Necromancer | 12 | Summons a ghost miner every eighth swing |
| Titan | 25 | Slower, heavier blows also hit four neighbors |

Every third shaft without a core spans two rooms. Follow the gold vein to a chest in the second room. Both rooms share one Blast charge. Every 25th shaft has a guardian worth 10 crystals. Break both seals, then tap the flashing guardian to interrupt its stun and deal counter damage. Your crew keeps fighting while you drive.

## How to play

**Zombie Mine** — Tap an exposed block or drag a zombie onto it. Miners keep digging after the block breaks. Hit a TNT barrel to start a chain reaction. Clear the shaft to climb, and upgrade Power every three shafts. If your crew hits a Power lock without enough gold, a recovery shift automatically covers the shortfall.

**Mine Lab** — Clear a shaft for one crystal. Break the purple gem within the first 12 blocks for two more. Spend crystals on Rock Drill, Demolition and Prospecting. You get one targeted 3×3 blast per shaft.

**Core shafts** — Every fifth shaft has a reinforced core worth four crystals. Break the red seals to weaken it. The four mining zones rotate every five shafts, changing the rock, TNT and gold layouts.

**Crew** — Merge two miners of the same level. If all eight slots are full and every miner has a different level, select a miner and choose **Buy & merge**. You can also sell a miner to free a slot.

**Dozer** — Hold above the blade to drive uphill. Steer gently to keep the pile together and push it into the purple rollers. Drive up to a striped gate to unlock the next mineral tier. There are 24 stages from Silver to Opal.

**Mag Loader** — Crush 40 rocks and spend 120 parts in **Garage → Vehicles**. Its wider blade pulls ore inward as you drive. Switch back to the Dozer for free at any time. Equipment upgrades carry over.

**Crusher orders** — Each order automatically pays bonus parts. Orders 3–7 unlock magnet ranks 1–5. For ranks 6–12, use the Mag Loader to crush increasingly valuable ore. Check the next mineral and required quantity in Garage → Vehicles. The first 40 silver rocks and their two order bonuses earn 130 parts.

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
