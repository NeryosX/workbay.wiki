# Server Configuration

Workbay has three config files.

| File | Where it lives | Who it is for |
| --- | --- | --- |
| `workbay-server.toml` | `<world>/serverconfig/` - it is a NeoForge **server** config, so each world carries its own copy | The host. Everything on this page except the last two sections. |
| `workbay-client.toml` | `config/` in the instance | Each player, for their own client. |
| `workbay-mixins.properties` | `config/` in the instance | The host, once. Read before Minecraft's own classes load, so it is the one file here that needs a full restart. |

A new world copies its server config from the instance's `defaultconfigs/` folder, which is where
a modpack ships its own values - see **[[Modpacks]]**.

Defaults below are what ships with the mod.

## Bays, networks and rooms

| Option | Default | What it does |
| --- | :-: | --- |
| `maxBaysPerWorkbay` | 8 | Hard ceiling on bays, whatever Expansion Plates a player has. The base Workbay grants two. |
| `maxNetworksPerPlayer` | 2 | How many separate Workbay networks one player may own. |
| `roomsLoadWithWorkbay` | false | Whether Rooms in a Workbay bays stay loaded while the Workbay chunk is. |
| `blockSounds` | true | Whether a Workbay makes any sound at its own position. |

## Links and throughput

| Option | Default | What it does |
| --- | :-: | --- |
| `linkDefaultRate` | 8 | What one move of a new link is worth, per resource. |
| `linkMaxRate` | 64 | The ceiling on one link rate, before Impellers. |
| `linkDefaultSpeed` | 20 | Ticks between moves for a new link. |
| `impellerStep` | 2 | What one Impeller multiplies a link by. |
| `maxImpellers` | 2 | How many Impellers one Workbay may hold. |
| `allowCrossDimensionLinks` | true | Whether the Resonator upgrade does anything. Off means no link may cross a dimension. |

## Chunk loading

These decide what the Anchor upgrade is allowed to do. On a busy server this is the section to look at first.

| Option | Default | What it does |
| --- | :-: | --- |
| `allowAnchors` | true | Whether the Anchor upgrade does anything at all. Off means nothing is ever kept loaded while nobody is there. |
| `maxAnchoredWorkbaysPerPlayer` | 4 | How many of one player Workbays may force-load at once. |
| `anchorGraceMinutes` | 5 | How long a player anchored Workbays keep running after they log out. |
| `chunkTicketRadius` | 1 | How far every ticket the mod holds reaches, in chunks. 1 holds 9 chunks, 2 holds 25. |

## Power

Both default to zero, so a Workbay costs no energy out of the box. Raise them if you want links to have a running cost.

| Option | Default | What it does |
| --- | :-: | --- |
| `powerPerLinkPerTick` | 0 | FE per tick each switched-on link draws, whether or not it moves anything. |
| `powerPerMove` | 0 | FE one link draws for one move. |

## Client options

These are per-player and live in `config/workbay-client.toml`, not in the server config.

| Option | Default | What it does |
| --- | :-: | --- |
| `showHostabilityInTooltips` | true | Adds one line to every block tooltip saying whether hosting is possible. |
| `renderMiniatures` | true | Draws a miniature of each hosted machine in the display case. Turn off on a weak GPU. |

## Mixins

`config/workbay-mixins.properties` is written on first launch and holds one setting:

| Option | Default | What it does |
| --- | :-: | --- |
| `remoteScreens` | `true` | Whether a Workbay may open a hosted machine's own screen from where the player stands. |

That feature needs five narrow Mixin injections into vanilla classes. Setting `remoteScreens=false`
means those classes are **never patched at all**, rather than patched with a handler that returns
early - which is the difference between a host being able to say the mod does not touch `Level`
and having to take that on trust. Class transformation happens before any config could be loaded,
which is why this one option cannot live in the TOML and why changing it needs the process
restarted, not just the world reloaded. With it off, `/workbay remote` says so.

## Notes for server owners

- Workbay adds no forced chunk loading unless a player builds an Anchor, and `allowAnchors = false` removes that possibility entirely.
- Measured cost is around 0.05 ms per tick per busy network, and a network holds at most 64 links.
- Every packet the mod sends is bounded and validated server-side, and a menu is budgeted to 80 actions per five ticks.

---

See also: **[[Modpacks]]**, **[[Recipes and Upgrades]]**, **[[Connectors and FLOW]]**.
