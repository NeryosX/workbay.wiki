# Connectors and FLOW

A hosted machine still has to reach the world: ore has to get in, ingots have to come out. Workbay does that with **Connectors** instead of pipes, and shows you the result on the **FLOW** map.

## Connectors

A Connector is a small plate you stick on any chest, tank or machine out in the world. It is the endpoint a bay talks to.

![One Workbay where a floor of machines used to be, with chests plugged in through Connectors](https://raw.githubusercontent.com/neryosx/workbay/master/docs/media/wiki/01-workbay-in-world.png)

That is the whole network above ground: one block, and the chests it feeds. Everything else is inside.

![A chest feeding a hosted furnace through a Connector; the link goes Running](https://raw.githubusercontent.com/neryosx/workbay/master/docs/media/03-link-running.gif)

To wire one up:

1. Craft a Connector and place it against the block you want linked.
2. Open the Workbay, pick the bay, and press **Pair**, then click the Connector to bind it.
3. Press **+ Add** on that bay to create a link, tick the Connector, and switch the row on.

No cable is run at any point, and the two blocks do not need to be next to each other.

## What a link carries

| Channel | Needs | Notes |
| --- | --- | --- |
| Items | - | Filter by item; drag one in from JEI or EMI. |
| Fluids | - | Tanks and fluid-handling machines. |
| Energy | - | Shared across every bay on the network automatically. |
| Chemicals | Mekanism | Appears only when Mekanism is installed. |

Every link has three settings:

- **Direction** - which way the contents move between the bay and the Connector.
- **Filter** - what is allowed through. Drag an ingredient in from JEI or EMI.
- **Rate** - how much moves per operation. Upgrades raise the ceiling.

A network holds at most 64 links.

## The FLOW map

![The FLOW map: an ore chest linked to two furnaces, both feeding an ingot chest](https://raw.githubusercontent.com/neryosx/workbay/master/docs/media/04-flow-map.png)

FLOW draws the whole network at once: a box per endpoint, a line per link. Drag to move, scroll to zoom.

The example above reads left to right - an ore chest feeds a Furnace and a Blast Furnace, and both of them feed an ingot chest.

### Reading the lines

| Line | Meaning |
| --- | --- |
| Solid | The link crosses the world - it reaches a Connector outside the Workbay. |
| Blue dotted | The link stays inside - bay to bay, without leaving the hosting dimension. |
| Green with a pip | Something is moving along it right now. |
| Grey | Resting. Nothing to move at the moment, which is normal. |
| Orange | Stalled. There is something to move and it cannot - a full target, usually. |
| Red | Broken. The endpoint is gone or unreachable. |

![Pips walking along the links as items move](https://raw.githubusercontent.com/neryosx/workbay/master/docs/media/04-flow-pips.gif)

If a link is not doing what you expect, FLOW is the fastest way to tell **stalled** from **resting** from **broken** - those three look identical from outside the block.

## Reliability

Every packet the mod sends is bounded and validated on the server, and a menu is budgeted to 80 actions per five ticks, so a network cannot be used to hammer a server. The link registry is written on every change and never throws while loading: anything a build cannot read is carried forward rather than dropped.

---

Next: [[Rooms]] and [[Networks and Locking]].
