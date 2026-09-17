# Workbay

![A floor of eight machines folds into one Workbay block](https://raw.githubusercontent.com/neryosx/workbay/master/docs/media/01-floor-to-one-block.gif)

**One block that hosts your machines out of sight and reaches them wirelessly.**

Workbay is a NeoForge mod for Minecraft 1.21.1. Instead of a room full of machines and a tangle of pipes, you place a single block: the Workbay. Machines go inside it, into a private dimension the mod keeps for you, and go on running exactly as they did on the floor. Chests, tanks and machines still out in the world are reached with small plates called Connectors, so nothing needs wiring.

It saves space, never TPS: a hosted machine is the same block entity, ticking the same way, just somewhere else.

## Before and after

| Eight machines, eight footprints | The same eight, hosted in one block |
| --- | --- |
| ![Eight machines spread across a stone floor](https://raw.githubusercontent.com/neryosx/workbay/master/docs/media/01-floor-of-machines.png) | ![A single Workbay block standing alone on the same floor](https://raw.githubusercontent.com/neryosx/workbay/master/docs/media/01-one-block.png) |

## How it works, in four steps

1. **Place a Workbay** and right-click it.
2. **Rack a machine.** Hold any mod's machine and click an empty bay. It moves into the private dimension and keeps ticking, and its own screen opens from where you stand.
3. **Link it to the world.** Stick a Connector on a chest, tank or machine, pair it to the bay, and switch a channel on. Items, fluids, energy and Mekanism chemicals move with a direction, a filter and a rate.
4. **Watch it run.** FLOW draws the whole network as a map, one line per link, coloured by what that link is doing right now.

## The three screens

| Screen | What it is for |
| --- | --- |
| WORKBAY | The bays: the racked machine and its status, the face cube that sets which side takes what, and that bay's links. |
| FLOW | The network as a map. One line per link, pips walking along the ones that are moving. |
| UPGRADES | More bays, more dimensions, higher transfer rates, chunk loading. |

## Start here

- **[[Getting Started]]** - install, craft, rack your first machine.
- **[[Recipes and Upgrades]]** - what to craft, in what order, and what each upgrade does.
- **[[Machines and Bays]]** - what can be hosted, what is refused and why.
- **[[Connectors and FLOW]]** - linking without cables, filters, rates, reading the map.
- **[[Rooms]]** - builds you can pick up and carry.
- **[[Networks and Locking]]** - who owns a network, and how to share it.
- **[[Server Configuration]]** - every server option and its default.
- **[[Building and Contributing]]** - dev setup, the test suite, pull requests.
- **[[FAQ and Troubleshooting]]** - when something looks wrong.

## Requirements

Minecraft 1.21.1, NeoForge 21.1.249 or newer, Java 21. No library mod, no other dependencies. MIT licensed; modpacks are welcome without asking.

Mekanism is tested against every build, and JEI or EMI let you drag an ingredient straight into a link's filter. Multiblock parts and rotation-driven machines are refused on purpose, and the tooltip says why.
