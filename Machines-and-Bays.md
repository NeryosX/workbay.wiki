# Machines and Bays

A **bay** is one slot in a Workbay. Rack a machine into it and the machine moves into the mod private dimension; the bay becomes that machine handle - its screen, its faces, and its links.

![Eight machines spread across a stone floor, before they are hosted](https://raw.githubusercontent.com/neryosx/workbay/master/docs/media/01-floor-of-machines.png)

The eight machines above all fit in one Workbay. They keep running while they are in there - hosting is not storage.

## What can be hosted

- Vanilla single-block machines: furnaces, blast furnaces, smokers, and the like.
- Most single-block machines from other mods.
- Mekanism machines. Mekanism is the integration tested against every build.
- Rooms, which rack exactly like a machine. See [[Rooms]].

![A hosted Mekanism Rotary Condensentrator opened from the Workbay, with the line: Opened from here. Bay 2. The machine itself stays in its bay.](https://raw.githubusercontent.com/neryosx/workbay/master/docs/media/wiki/06-remote-mekanism-screen.png)

The machine keeps its own screen. Opening it from the Workbay does not move it - the line at the bottom says which bay it is answering from, and the machine stays there.


## What is refused, and why

The check runs in order, and the first rule with an opinion wins.

| Rule | What it stops |
| --- | --- |
| `#workbay:host_allowed` | Nothing. An explicit allow that beats every rule below it. |
| A Workbay | A Workbay cannot be racked into a Workbay. |
| `#workbay:host_denied`, `#workbay:host_denied_types` | Whatever a mod or a modpack has tagged. Reported as the pack's decision. |
| `#c:relocation_not_supported` | Blocks whose own mod says they cannot be moved. Reported as "cannot be moved", which is a different problem. |
| No block entity | A plain building block. There is nothing in it to keep running. |
| Three or more connection properties | Cables, pipes and fences - a block that works by joining up with its neighbours, and a bay has none. |
| Everything else | Nothing. The default is to allow. |

So a multiblock part or a rotation-driven machine is refused **when it is tagged, when its own mod
marks it immovable, or when it looks like a connecting block** - not because the mod recognises a
multiblock on sight. An untagged part of a larger structure that carries a block entity will rack,
and taking it out of its formation is then on you. If something in your pack should be refused and
is not, `#workbay:host_denied` is the answer; see **[[Modpacks]]**.

Nothing is refused silently. The tooltip names the rule that applied, and so does the command:

```
/workbay why <block>
```

## Bays and upgrades

A Workbay starts with **two bays**, and each Expansion Plate adds one up to a hard ceiling of **eight**. The **UPGRADES** screen adds:

- more bays,
- more private dimensions,
- higher transfer rates on links,
- chunk loading, if you want the network to keep working while you are away.

Every upgrade is built on a **Housing**, and they all share one crafting shape with a different item in the middle - the full table is in [[Recipes and Upgrades]].

## Faces

![The WORKBAY screen: the bay list, the racked machine, the face cube and the links](https://raw.githubusercontent.com/neryosx/workbay/master/docs/media/wiki/02-workbay-screen.png)


Each bay has a face cube on the WORKBAY screen. Drag it to turn the hosted block and choose what each side does: **green for in**, **blue for out**. This is how you keep an input chest feeding the right face and an output chest pulling from another, exactly as you would with a machine sitting on the floor.

## Energy

Energy is shared automatically across every bay on the network - you do not wire it bay by bay the way you do items and fluids. Set it up once and every hosted machine draws from it.

## If Mekanism is removed

A world that had Mekanism machines racked still opens cleanly without Mekanism installed. Those bays show empty and keep a record of what was in them, so putting Mekanism back restores them rather than losing them.

## Performance

A hosted machine is the same block entity it always was, ticking at the same rate, just located in a dimension the mod manages. Workbay buys space, not tick time. Measured cost is roughly **0.05 ms per tick per busy network**, with no forced chunks by default and no growth over an hour of running.

A network holds at most **64 links**.

---

Next: [[Connectors and FLOW]].
