# Getting Started

Everything below assumes Minecraft 1.21.1 with NeoForge 21.1.249 or newer, on Java 21.

## Install

Drop `workbay-neoforge-1.21.1-<version>.jar` into `mods/` on **both** the client and the server. There is no library mod to add.

Optional, and worth having:

- **JEI** or **EMI** - lets you drag an ingredient straight into a link filter.
- **Mekanism** - adds chemical channels, and is tested against every Workbay build.

## Craft the Workbay

4 glass, 4 Shopsteel and an ender pearl. That is deliberately cheap: the Workbay is meant to arrive around the time you build your first furnace, not as an endgame block.

Everything beyond the block itself - upgrades and Rooms - is built on a **Housing** (Shopsteel, obsidian or an Ender Eye, depending on tier). Hold a Housing and the recipes that use it unlock in JEI or EMI.

## Rack your first machine

![Racking a furnace into a bay and opening its own screen from the Workbay](https://raw.githubusercontent.com/neryosx/workbay/master/docs/media/02-rack-and-open.gif)

1. Place the Workbay and right-click it.
2. Hold the machine you want hosted - a furnace, a Mekanism machine, most single-block machines from any mod.
3. Click an empty bay.

The machine is now in the private dimension. It is the same block entity it was on the floor: same recipes, same speed, same behaviour. Click its bay and its real screen opens from where you stand.

A fresh Workbay has **two bays**. Each Expansion Plate upgrade adds one, up to a ceiling of eight - see [[Recipes and Upgrades]].

## Reading the WORKBAY screen

![The WORKBAY screen: a furnace racked in bay 1, one link running](https://raw.githubusercontent.com/neryosx/workbay/master/docs/media/03-link-running.png)

| Part | What it shows |
| --- | --- |
| Top line | Bays used, channels running, and whether anything is wrong - `8 / 8 bays`, `1 channel`, `no problems`. |
| Left column | One entry per bay. The small square is that bay direction: green for in, blue for out. |
| Centre | The racked machine, whether it needs power, and its state - `Running` in green when it is working. |
| Face cube | Drag to turn the block and set which face takes what. Green is in, blue is out. |
| LINKS | The links on the selected bay, with **+ Add** to create one and **Pair** to bind a Connector. |

## The other two screens

The icons in the top-right corner switch screens.

- **FLOW** - the whole network drawn as a map. See [[Connectors and FLOW]].
- **UPGRADES** - more bays, extra dimensions, higher transfer rates, chunk loading. See [[Recipes and Upgrades]].

## When you are not sure

Every item in the mod explains itself in its tooltip when you hold Shift.

If a block will not go into a bay, ask the game:

```
/workbay why <block>
```

It answers whether that block can be hosted, and if not, which rule stopped it. See [[Machines and Bays]].

---

Next: [[Machines and Bays]] and [[Connectors and FLOW]].
