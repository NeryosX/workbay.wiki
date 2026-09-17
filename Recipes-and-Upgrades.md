# Recipes and Upgrades

Two items hold the whole tree together: **Shopsteel**, the metal everything is made of, and the **Housing**, the frame that every upgrade and every Room is built on. Once you have those two, the rest of the mod is one pattern with a different item in the middle.

Hold any Workbay item and its recipes unlock in JEI or EMI. Every item also explains itself in its tooltip behind Shift.

## The items

| | Item | What it is |
| :-: | --- | --- |
| <img src="https://raw.githubusercontent.com/neryosx/workbay/master/src/main/resources/assets/workbay/textures/item/shopsteel.png" width="40" alt="shopsteel"> | **Shopsteel** | The metal of the mod. Iron and amethyst. Everything starts here. |
| <img src="https://raw.githubusercontent.com/neryosx/workbay/master/src/main/resources/assets/workbay/textures/item/housing.png" width="40" alt="housing"> | **Housing** | The frame under every upgrade and every Room. |
| <img src="https://raw.githubusercontent.com/neryosx/workbay/master/src/main/resources/assets/workbay/textures/item/connector.png" width="40" alt="connector"> | **Connector** | The plate you stick on a chest, tank or machine so a bay can reach it. |
| <img src="https://raw.githubusercontent.com/neryosx/workbay/master/src/main/resources/assets/workbay/textures/item/expansion_plate.png" width="40" alt="expansion_plate"> | **Expansion Plate** | Upgrade: one more bay. |
| <img src="https://raw.githubusercontent.com/neryosx/workbay/master/src/main/resources/assets/workbay/textures/item/impeller.png" width="40" alt="impeller"> | **Impeller** | Upgrade: faster links. |
| <img src="https://raw.githubusercontent.com/neryosx/workbay/master/src/main/resources/assets/workbay/textures/item/resonator.png" width="40" alt="resonator"> | **Resonator** | Upgrade: links across dimensions. |
| <img src="https://raw.githubusercontent.com/neryosx/workbay/master/src/main/resources/assets/workbay/textures/item/anchor.png" width="40" alt="anchor"> | **Anchor** | Upgrade: keeps running while you are away. |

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

Shopsteel first, then the block itself, then Connectors so it can reach the world. The Housing comes later and opens everything else.

## Step 1 - Shopsteel

Shapeless: **1 Iron Ingot + 1 Amethyst Shard**, in any arrangement.

Makes **2 Shopsteel**.

## Step 2 - The Workbay

| | | |
| :-: | :-: | :-: |
| Glass | Shopsteel | Glass |
| Shopsteel | Ender Pearl | Shopsteel |
| Glass | Shopsteel | Glass |

Makes **1 Workbay**. Four glass, four Shopsteel and an ender pearl - cheap on purpose, so the block arrives around your first furnace rather than at the end of the game.

## Step 3 - Connectors

| | | |
| :-: | :-: | :-: |
| Shopsteel | Redstone | Shopsteel |

Makes **4 Connectors**. One row, anywhere in the grid.

## Step 4 - The Housing

| | | |
| :-: | :-: | :-: |
| Shopsteel | Obsidian | Shopsteel |
| Obsidian | Eye of Ender | Obsidian |
| Shopsteel | Obsidian | Shopsteel |

Makes **1 Housing**. Nothing below uses it up faster than you can make it, but it is the gate: no Housing, no upgrades and no Rooms.

## Step 5 - One frame, seven results

Every upgrade and every Room shares the same shape. Shopsteel above and to the sides, a Housing underneath, and **one item in the middle that decides what comes out**:

| | | |
| :-: | :-: | :-: |
| | Shopsteel | |
| Shopsteel | *middle item* | Shopsteel |
| | Housing | |

| Middle item | Result | What it does |
| --- | --- | --- |
| Iron Ingot | **Expansion Plate** | One more bay on this rack. A machine lives in a bay, so this is how many machines one Workbay can hold at once. |
| Breeze Rod | **Impeller** | Every link on this Workbay moves twice as much per step and waits half as long between steps. Two of them stack. |
| Eye of Ender | **Resonator** | Lets the two ends of a link stand in different dimensions. |
| Heart of the Sea | **Anchor** | Keeps the network running with nobody standing there. |
| Diamond | **Room** | A room with 3 blocks of space inside. |
| Echo Shard | **Wide Room** | 9 blocks inside. |
| Nether Star | **Vast Room** | 13 blocks inside. |

The difficulty of the middle item is the price of the upgrade: an iron ingot for one more bay, a nether star for the largest room.

## The UPGRADES screen

![The UPGRADES screen: Expansion Plate 0 of 6, Resonator 0 of 1, Impeller 0 of 2, Anchor 0 of 1](https://raw.githubusercontent.com/neryosx/workbay/master/docs/media/wiki/04-upgrades.png)

Each upgrade has a cap, and the screen shows how many you have fitted out of that cap. Six Expansion Plates on top of the two bays a Workbay is born with is where the ceiling of eight comes from.

| Upgrade | Cap |
| --- | :-: |
| Expansion Plate | 6 |
| Resonator | 1 |
| Impeller | 2 |
| Anchor | 1 |

## How many bays do I get?

A Workbay starts with **two bays**. Each Expansion Plate adds one, up to a hard ceiling of **eight**. A server can lower that ceiling - see [[Server Configuration]].

---

Next: [[Machines and Bays]], [[Rooms]], [[Server Configuration]].
