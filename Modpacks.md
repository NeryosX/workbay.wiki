# Modpacks

Workbay is **MIT licensed**. Put it in your pack, on your server, in a public modpack or a
private one, with or without asking. No permission request, no attribution requirement. A link
back is welcome and never expected.

This page is the short version of everything a pack author or server host needs. The full option
list is on **[[Server Configuration]]**.

## What you are shipping

| What | Value |
| --- | --- |
| Mod id | `workbay` |
| Minecraft | 1.21.1 |
| Loader | NeoForge 21.1.249 or newer |
| Java | 21 |
| Hard dependencies | none |
| Optional at runtime | JEI, EMI, Mekanism - all three are guarded, and the mod loads with none of them |
| Download | [Releases](https://github.com/neryosx/workbay/releases), CurseForge, Modrinth |

Workbay adds one dimension of its own for hosted machines and rooms. It registers nothing into
another mod's registries and holds no chunk tickets unless a player builds an Anchor.

## Shipping your own defaults

The server options are a NeoForge **server** config, so the live file lives inside each world at
`<world>/serverconfig/workbay-server.toml` rather than in the instance's `config/` folder. A new
world copies its defaults from the instance's `defaultconfigs/` folder, which is where a pack puts
its own values:

```
<instance>/defaultconfigs/workbay-server.toml
```

Client options are an ordinary client config at `config/workbay-client.toml`, and a player can
change them at any time.

## What to tune first

| Option | Default | Change it when |
| --- | :-: | --- |
| `allowAnchors` | `true` | You run a busy public server and do not want offline chunk loading at all. This is the first switch to look at. |
| `anchorGraceMinutes` | `5` | You want anchored networks to survive a longer logout - or none of it, at `0`. |
| `chunkTicketRadius` | `1` | Your pack expects mobs or item entities to keep moving inside an anchored room nobody is standing in. `2` costs nearly three times the chunks. |
| `maxBaysPerWorkbay` | `8` | You want the Expansion Plate ladder shorter. The floor is 2, the two bays every Workbay starts with. |
| `maxNetworksPerPlayer` | `2` | Your pack is built around one big base, or around many small ones. |
| `powerPerLinkPerTick` / `powerPerMove` | `0` | You want links to cost FE. Both zero means a Workbay is free to run, and every power readout stays hidden while it is. |
| `allowCrossDimensionLinks` | `true` | You do not want a network reaching into the Nether or the End. This disables the Resonator. |

## Deciding what may be hosted

Hosting is driven by **block tags**, so a pack changes it with a datapack and no code:

| Tag | Effect |
| --- | --- |
| `#workbay:host_allowed` | An explicit allow. Beats every heuristic the mod has - this is the escape hatch when a check is wrong about your favourite mod's machine. |
| `#workbay:host_denied` | An explicit deny, reported to the player as "the pack forbade it". |
| `#workbay:host_denied_types` | The same, on a **block entity type**, so one entry covers every tier of a machine at once. |

Workbay also honours NeoForge's own `#c:relocation_not_supported`, and reports that case as
"cannot be moved" rather than as a pack decision - two different problems, two different things
for the player to do next.

A mod author can opt their own block in or out by shipping
`data/workbay/tags/block/host_denied.json` in their own jar, with no dependency on Workbay.

Beyond the tags, the mod refuses multiblock parts and rotation-driven machines on its own, and
every refusal carries its reason. `/workbay why` while looking at a block prints the whole
verdict chain, which is the fastest way to find out why a machine in your pack will not rack.

## Recipes

Every recipe is an ordinary shaped or shapeless JSON recipe under `data/workbay/recipe/`, so a
datapack, KubeJS or CraftTweaker overrides or removes any of them the usual way. The ids match
the item names: `workbay:shopsteel`, `workbay:workbay`, `workbay:connector`, `workbay:housing`,
`workbay:expansion_plate`, `workbay:impeller`, `workbay:resonator`, `workbay:anchor`,
`workbay:room`, `workbay:wide_room`, `workbay:vast_room`.

The whole tree is deliberately cheap and early - see **[[Recipes and Upgrades]]**. If your pack
is a progression pack, the two recipes worth gating are the **Workbay** itself and the
**Housing**, because everything else hangs off those two.

## Performance

A hosted machine is the same block entity ticking at the same rate it would on the floor; Workbay
only relocates it. Measured overhead is about **0.05 ms per tick per busy network**, a network
holds at most 64 links, and nothing is force-loaded unless a player builds an Anchor.

## Reporting a pack-specific problem

Open an issue with the [bug report template](https://github.com/neryosx/workbay/issues/new?template=bug_report.yml) and say
which pack and which other mod is involved. If a machine will not rack, paste the output of
`/workbay why` while looking at it - that one line usually answers the whole question.

---

See also: **[[Server Configuration]]**, **[[Machines and Bays]]**, **[[Building and Contributing]]**.
