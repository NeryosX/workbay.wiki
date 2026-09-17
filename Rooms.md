# Rooms

A Room racks into a bay exactly like a machine. The difference is what it hosts: not a block you place, but a space you build in.

![Entering a room, building in it, ejecting it as an item and racking it in another Workbay](https://raw.githubusercontent.com/neryosx/workbay/master/docs/media/05-room.gif)

## The three sizes

| Room | Interior |
| --- | --- |
| Room | 3 blocks |
| Wide Room | 9 blocks |
| Vast Room | 13 blocks |

All three are built on a **Housing**, like the upgrades.

## Using one

1. Rack the Room into a bay.
2. Enter it from the bay.
3. Build whatever you want inside.
4. Leave through a door.

![Inside a room: tiled walls, lit doors centred in each wall, and a build in progress](https://raw.githubusercontent.com/neryosx/workbay/master/docs/media/05-inside-room.png)

Each wall has a lit door dead centre, whether the wall is an odd or an even number of blocks across, so **Leave** is always where you expect it.

## Rooms travel

![A Room as an item on the ground](https://raw.githubusercontent.com/neryosx/workbay/master/docs/media/05-room-item.png)

Pull the Room out of the bay and it is an item again - one that:

- **carries everything built inside it**, exactly as you left it;
- **cannot be destroyed**, so there is no way to lose a build to fire, lava or a careless explosion;
- **racks into any other Workbay**, with the build still there;
- **nests** - a Room can go inside a Room, as deep as you like. The only thing refused is putting a Room inside itself.

On the ground a Room item behaves like a proper item entity: it never expires, it bobs and turns like anything else you drop, and it never stacks with another Room. One that was saved mid-spin reads back fresh rather than frozen.

## What Rooms are good for

- A workshop you can carry between bases.
- A storage hall that takes up one bay instead of a building.
- Anything you want to build once and take with you - a Room racked in a Workbay that is itself in your inventory is a base in a pocket.

---

Next: [[Networks and Locking]].
