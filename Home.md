# Workbay

Workbay is a NeoForge mod for Minecraft 1.21.1. One block, the **Workbay**, hosts other mods' machines out of sight in a private dimension and reaches them wirelessly, so a base stops being a wall of machines and cables.

This wiki covers how the mod actually works. For install instructions and the changelog, see the [README](https://github.com/neryosx/workbay#readme) and [CHANGELOG](https://github.com/neryosx/workbay/blob/master/CHANGELOG.md).

## Pages

- **[[Getting Started]]** — crafting the Workbay, racking your first machine, the three screens.
- **[[Machines and Bays]]** — what can be hosted, what's refused and why, bay limits.
- **[[Connectors and FLOW]]** — wiring a network without cables, filters, rates, the FLOW map.
- **[[Rooms]]** — portable builds that rack like a machine.
- **[[Networks and Locking]]** — ownership, unlocking, sharing.
- **[[Building and Contributing]]** — dev setup, running tests, submitting a change.
- **[[FAQ and Troubleshooting]]** — common questions and what to do when something looks wrong.

## The short version

Hold any mod's machine, right-click a Workbay, click an empty bay: the machine now lives in a private dimension, still ticking, still running its own recipes, and its real screen opens from where you stand. A **Connector** — a small plate you stick to a chest, tank or machine — links a bay back to the world without running a single pipe. **FLOW** draws the whole network as a map so you can see what's moving where. **Rooms** are builds you can pick up, carry, and rack into any Workbay with everything still inside.

Requirements: Minecraft 1.21.1, NeoForge 21.1.249+, Java 21. No library mod required. Tested extensively against Mekanism; refuses multiblock structures and rotation-dependent machines, explaining why in the tooltip.
