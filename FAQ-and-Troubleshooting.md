# FAQ and Troubleshooting

## A machine will not go into a bay

Ask the game why:

```
/workbay why <block>
```

It will name the rule. Almost always it is one of two: the block is part of a multiblock, or its behaviour depends on which way it faces in the world. Both are refused on purpose - see [[Machines and Bays]].

## A link is not moving anything

Open **FLOW** and look at the line.

| Line | What to do |
| --- | --- |
| Grey (resting) | Nothing is wrong. There is nothing to move right now. |
| Orange (stalled) | Something wants to move and cannot. Usually the target is full, or the filter lets nothing through. |
| Red (broken) | The endpoint is gone. Check the Connector is still on the block and the block still exists. |

If the line looks fine, check the link direction and its filter on the WORKBAY screen, and that the row is switched on.

## The machine runs but nothing reaches it

Check the face cube for that bay. A hosted machine still has sides: an input chest feeding a face marked **out** will not do anything. Green is in, blue is out.

## Someone else cannot open my Workbay

![This Workbay is locked. Only its owner can open it.](https://raw.githubusercontent.com/neryosx/workbay/master/docs/media/06-locked.png)

That is the default - a network is born locked to the player who placed it. Use **Unlock** to share it. See [[Networks and Locking]].

## I broke my Workbay block. Is everything gone?

No. The network survives the block. Place a fresh Workbay and it picks the network back up, with its machines and Rooms still in it.

## I removed Mekanism and my machines vanished

They have not been deleted. Without Mekanism installed those bays read as empty but keep a record of what was in them; reinstalling Mekanism brings them back. The world opens cleanly either way.

## Does hosting cost TPS?

A hosted machine is the same block entity ticking at the same rate - it is in a different dimension, not in a faster or slower one. Measured cost is about 0.05 ms per tick per busy network, with no forced chunk loading unless you add the upgrade.

## Can I put a Room inside a Room?

Yes, as deep as you like. The only thing refused is putting a Room inside itself.

## Is there a limit on links?

64 per network. Each player may own two networks by default, which a server can change in `workbay-server.toml`.

## Something else is wrong

Search the [open issues](https://github.com/neryosx/workbay/issues) first, then [open a bug report](https://github.com/neryosx/workbay/issues/new?template=bug_report.yml). Include the steps that reproduce it and, if you can, a screenshot or a short clip - it is usually the difference between a fix this week and a conversation that takes three rounds.
