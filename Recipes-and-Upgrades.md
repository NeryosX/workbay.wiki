# Recipes and Upgrades

Two items hold the whole tree together: **Shopsteel**, the metal everything is made of, and the **Housing**, the frame that every upgrade and every Room is built on. Once you have those two, the rest of the mod is one pattern with a different item in the middle.

Hold any Workbay item and its recipes unlock in JEI or EMI. Every item also explains itself in its tooltip behind Shift.

## The order to build in

```mermaid
flowchart LR
  I[Iron + Amethyst] --> S[Shopsteel]
  S --> W[Workbay]
  S --> C[Connector]
  S --> H[Housing]
  H --> U[Upgrades]
  H --> R[Rooms]
```

---

## Step 1 - Shopsteel

![Shopsteel: one iron ingot and one amethyst shard, shapeless, makes two](https://raw.githubusercontent.com/neryosx/workbay/master/docs/media/recipes/recipe-shopsteel.png)

Shapeless, so the two ingredients go anywhere in the grid. **Makes 2.**

## Step 2 - The Workbay

![Workbay: four glass, four Shopsteel and an ender pearl](https://raw.githubusercontent.com/neryosx/workbay/master/docs/media/recipes/recipe-workbay.png)

Cheap on purpose, so the block arrives around your first furnace rather than at the end of the game.

## Step 3 - Connectors

![Connector: Shopsteel, redstone, Shopsteel in one row, makes four](https://raw.githubusercontent.com/neryosx/workbay/master/docs/media/recipes/recipe-connector.png)

One row, anywhere in the grid. **Makes 4.**

## Step 4 - The Housing

![Housing: Shopsteel corners, obsidian edges, an eye of ender in the middle](https://raw.githubusercontent.com/neryosx/workbay/master/docs/media/recipes/recipe-housing.png)

The gate to everything below: no Housing, no upgrades and no Rooms.

---

## Step 5 - One frame, seven results

Every upgrade and every Room shares the same shape. Shopsteel above and to the sides, a Housing underneath, and **one item in the middle that decides what comes out**. The difficulty of that middle item is the price of the upgrade.

### Upgrades

| Recipe | What it does |
| --- | --- |
| ![Expansion Plate: iron ingot in the middle](https://raw.githubusercontent.com/neryosx/workbay/master/docs/media/recipes/recipe-expansion-plate.png) | <img src="https://raw.githubusercontent.com/neryosx/workbay/master/src/main/resources/assets/workbay/textures/item/expansion_plate.png" width="36" alt="expansion_plate"> **Expansion Plate** - *+1 bay*<br>One more bay on this rack. A machine lives in a bay, so this is how many machines one Workbay can hold at once. |
| ![Impeller: breeze rod in the middle](https://raw.githubusercontent.com/neryosx/workbay/master/docs/media/recipes/recipe-impeller.png) | <img src="https://raw.githubusercontent.com/neryosx/workbay/master/src/main/resources/assets/workbay/textures/item/impeller.png" width="36" alt="impeller"> **Impeller** - *Faster links*<br>Every link on this Workbay moves twice as much per step and waits half as long between steps. Two of them stack. |
| ![Resonator: eye of ender in the middle](https://raw.githubusercontent.com/neryosx/workbay/master/docs/media/recipes/recipe-resonator.png) | <img src="https://raw.githubusercontent.com/neryosx/workbay/master/src/main/resources/assets/workbay/textures/item/resonator.png" width="36" alt="resonator"> **Resonator** - *Any dimension*<br>Lets the two ends of a link stand in different dimensions. |
| ![Anchor: heart of the sea in the middle](https://raw.githubusercontent.com/neryosx/workbay/master/docs/media/recipes/recipe-anchor.png) | <img src="https://raw.githubusercontent.com/neryosx/workbay/master/src/main/resources/assets/workbay/textures/item/anchor.png" width="36" alt="anchor"> **Anchor** - *While away*<br>Keeps the network running with nobody standing there. |

### Rooms

| Recipe | Interior |
| --- | --- |
| ![Room: diamond in the middle](https://raw.githubusercontent.com/neryosx/workbay/master/docs/media/recipes/recipe-room.png) | **Room** - 3 blocks of space inside |
| ![Wide Room: echo shard in the middle](https://raw.githubusercontent.com/neryosx/workbay/master/docs/media/recipes/recipe-wide-room.png) | **Wide Room** - 9 blocks inside |
| ![Vast Room: nether star in the middle](https://raw.githubusercontent.com/neryosx/workbay/master/docs/media/recipes/recipe-vast-room.png) | **Vast Room** - 13 blocks inside |

---

## The UPGRADES screen

![The UPGRADES screen: Expansion Plate 0 of 6, Resonator 0 of 1, Impeller 0 of 2, Anchor 0 of 1](https://raw.githubusercontent.com/neryosx/workbay/master/docs/media/wiki/04-upgrades.png)

Each upgrade has a cap, and the screen shows how many you have fitted out of it.

| Upgrade | Cap |
| --- | :-: |
| Expansion Plate | 6 |
| Impeller | 2 |
| Resonator | 1 |
| Anchor | 1 |

## How many bays do I get?

A Workbay starts with **two bays**. Each Expansion Plate adds one, up to a hard ceiling of **eight** - two plus six plates. A server can lower that ceiling; see [[Server Configuration]].

---

Next: [[Machines and Bays]], [[Rooms]], [[Server Configuration]].
