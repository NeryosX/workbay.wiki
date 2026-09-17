# Networks and Locking

One Workbay block is one **network**: its bays, its hosted machines, its Rooms and its links. The network belongs to the player who placed the block, and it is born locked.

![A stranger right-clicks a locked Workbay and is refused in one line](https://raw.githubusercontent.com/neryosx/workbay/master/docs/media/06-locked.png)

When the mod says no, it says why - here, in one line, at the bottom of the screen. That is the rule across the mod: a refusal always names its reason rather than doing nothing.

## Unlocking and sharing

A locked network opens for its owner only. **Unlock** opens it up so other players can use it - useful on a shared base, or when you want someone else to be able to pull from your output chest.

Guests get use of the network, not ownership of it.

## Two networks per player

By default each player may own **two networks** at a time. Server operators can change that in:

```
workbay-server.toml
```

## Losing the block

The network is tracked apart from the block that shows it. If the Workbay block is destroyed, the network is not lost with it - place a fresh Workbay and it picks the network back up, machines and Rooms included.

## Sharing a snapshot safely

Sending another player a snapshot of a locked Workbay does not leak its coordinates, its room names, or who its guests are. What you show is what you meant to show.

## Bays refuse what would be theft

A few smaller rules follow from ownership:

- A guest cannot use a bucket inside a Room, and nobody can use one on a bay.
- A rack is undone cleanly if loading the item data fails, rather than half-applied.
- A Room is never handed back with an entity still inside it, only with blocks.

---

Next: [[FAQ and Troubleshooting]].
