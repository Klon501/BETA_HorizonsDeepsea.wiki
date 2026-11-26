# Horizons: Deepsea - Modder Guide

## What HDS is

Horizons: Deepsea (HDS) is a framework mod that puts a playable ocean under the RimWorld world map:

- **A second world layer.** The ocean layer `HDS_Layer_Ocean` lies under the surface. Every
  sea-floor tile sits under the matching surface tile, so a reef coast has a reef below it.
- **Five depth zones**, from the sunlit shallows down to the hadal trenches at 10 000 m. Each zone is
  a vanilla `BiomeDef`, and its vanilla lists (`wildAnimals`, `wildPlants`, `diseases`, ...) decide
  what lives there.
- **Water everywhere.** A sea-floor map is flooded. Only a room sealed by watertight walls and doors
  is dry; a breach lets the sea in, and a flood simulation spreads it.
- **One stat against the deep.** Oxygen, drowning and water pressure all read the max dive depth
  `HDS_SafeUnderwaterToMeters`. Colonists get it from gear, genes or implants; animals and plants
  carry it on their own def.
- **Dive progression.** Dive gear reaches the shallow zones, the oceanic elevator (Tier I to IV) the
  deeper ones, a gravship (Odyssey) the hadal zone.
- **The rest of the game follows.** Factions settle on the sea floor, raid it, trade by submarine and
  send quests there. Incidents, weather, world conditions and rituals are gated by depth.

**Your part is almost always XML in your own mod**: your fish living in the twilight zone, your dive
suit keeping a colonist alive at 500 m, your raid reaching an underwater colony. You never edit an
HDS file, and you need C# only to ask HDS something while the game runs ([C# API](#c-api)). Every
expansion is optional for HDS; the few hooks that need Odyssey say so.

Read [Before you start](#before-you-start) once, then pick your recipe from
[What you can do](#what-you-can-do).

---

# Before you start

## Depth zones and the one stat

The sea floor is split into five depth zones. Each one is a `BiomeDef`, and most recipes name one of
them. **One stat protects against everything the deep sea does: `HDS_SafeUnderwaterToMeters`, the
max dive depth in meters.** It covers oxygen, drowning and water pressure at once. The rule is one
comparison: a pawn, animal or plant is safe when the depth of its map is at or below its stat
(`map depth <= max dive depth`).

| Zone | defName | Map depth | Safe for every map of the zone | How the player gets there |
|---|---|---|---|---|
| Sunlight | `HDS_Underwater_Sunlight` | 0 - 199 m | `200` | dive gear |
| Twilight | `HDS_Underwater_Twilight` | 200 - 999 m | `1000` | modern dive gear, oceanic elevator Tier I |
| Midnight | `HDS_Underwater_Midnight` | 1000 - 3999 m | `4000` | oceanic elevator Tier II |
| Abyssal | `HDS_Underwater_Abyssal` | 4000 - 5999 m | `6000` | oceanic elevator Tier III |
| Hadal | `HDS_Underwater_Hadal` | 6000 - 9999 m | `10000` | oceanic elevator Tier IV, or gravship (Odyssey) |

What follows from that:

- **A map takes the real depth of its world tile**, anywhere inside its zone's range: two twilight
  maps can lie 800 m apart. Everything that reads depth (hazards, `depthThreshold`, the depth
  readout) sees that value.
- **Rate content for the bottom of its deepest zone**, so it lives on every map of that zone. HDS's
  own fish and coral carry `10000`. For a creature or a plant, naming the zone instead of a number
  (`SafeUnderwaterExtension` with `toZone`) does that for you and stays right when a border moves.
- **There is no partial credit.** One meter short and a pawn is as unprotected as a bare one. An
  animal below the bar never spawns in that zone and suffocates if it is put there; a plant below it
  dies within about a day in any cell open to the sea.
- **Gear adds up** piece by piece ([Apparel](#apparel-oxygen-and-pressure)).
- **The stat protects, it does not place.** What spawns in a zone is the zone's `wildAnimals` and
  `wildPlants` list. You usually need both: the list to make it appear, the stat to let it live.
- The pressure that goes with a depth is about `1 + depth / 10` bar. It is never shown, never
  stored, and no game rule reads it; players only ever see meters.
- `HDS_Ocean_Crust` is the bare-rock world-map biome under the sea floor, not a playable zone. Do
  not target it.

### Moving a zone border

This changes HDS itself, and so what every other mod and every save sees. Your content never needs
it; ship it only when changing HDS is the point of your mod.

Each zone has one `HDS_DepthBandDef` (`HDS_DepthBand_Sunlight` ... `HDS_DepthBand_Hadal`) with
`zone`, `minDepth`, `maxDepth` in meters and the zone `biome`. Patch `minDepth` / `maxDepth` to move
a border; the zone a depth falls into and the depth range a map may take both read these defs. A
world tile deeper than the hadal `maxDepth` gets a map at the bottom of the hadal band.

```xml
<Operation Class="PatchOperationReplace">
  <xpath>Defs/HDS_DepthBandDef[defName="HDS_DepthBand_Twilight"]/maxDepth</xpath>
  <value>
    <maxDepth>1200</maxDepth>
  </value>
</Operation>
```

A moved border also moves the lower bound that content is rated to.

---

## Setting up your mod

Read these once before your first recipe. They are the reasons most first attempts fail.

### Write into your own defs, patch only what is not yours

Every recipe in this guide works on **your own defs**: you write the stat, the extension or the list
entry straight into them. Content of another mod or of vanilla is not yours to edit, so it gets a
patch with the same fields ([Patching content you do not own](#patching-content-you-do-not-own)).
Every chapter ends with that case for its topic.

**All examples belong to one imaginary mod**, so the names fit together:

| | |
|---|---|
| Mod name | **Abyssal Frontier** |
| Package ID | `yourname.abyssalfrontier` |
| Def prefix | `AF_` |

The patch examples use two more made-up mods: **Deepwater Fish** (`nessie.deepwaterfish`, prefix
`DWF_`) and **HabTech** (`orbital.habtech`, prefix `HT_`). Replace them with the mod you are actually
patching.

**Snippets show only the HDS part.** Ordinary RimWorld fields such as `graphicData`, `statBases`
for other stats, `costList` or `race` are left out. Write those the way you always do.

Every recipe has the same shape: what it does, typical uses, the steps, the smallest example that
works (copy it and change the defNames), every field with its default, and the traps under
**Good to know**.

### The four ways into HDS

Everything in this guide is one of four things. Once you know them, every recipe looks familiar.

| Way | What you write | Example recipe |
|---|---|---|
| **A stat** on your def | `<HDS_SafeUnderwaterToMeters>300</HDS_SafeUnderwaterToMeters>` (meters) | a dive helmet, a deep-sea fish |
| **A mod extension** on your def | `<li Class="horizons.deepsea.Defs.SomeExtension">` | a harpoon gun allowed underwater |
| **Your def on an HDS zone list** | `PatchOperationAdd` of your entry onto `BiomeDef[defName="HDS_Underwater_Twilight"]/wildAnimals` | your fish spawns in the twilight zone |
| **A list def** of your own | `<HDS_SkyfallerWhitelistDef>` | your skyfaller may land underwater |

The first two go into your own def. The third is the one patch every author writes: a zone is an HDS
`BiomeDef`, and its vanilla lists are how content gets into it. List defs of the same type **merge**.
Your list adds to the one HDS ships and to every other mod's; nobody overwrites anybody.

### Put all HDS-only content in one gated folder

Your mod should still load cleanly when the player does not have HDS. The reliable way is one folder
that RimWorld only opens when HDS is active.

1. Create the folder `Mods/HorizonsDeepsea/` in your mod, with `Defs/` and `Patches/` inside.
2. List it in your `LoadFolders.xml` with `IfModActive`:

```xml
<loadFolders>
  <v1.7>
    <li>/</li>
    <li IfModActive="horizons.deepsea">Mods/HorizonsDeepsea</li>
  </v1.7>
</loadFolders>
```

3. Put in there what only exists with HDS: HDS list defs and the patches that add your defs to an
   HDS zone or list.

```
AbyssalFrontier/
  About/About.xml
  LoadFolders.xml
  Defs/                       your normal content, with HDS stats and extensions on MayRequire
  Mods/HorizonsDeepsea/
    Defs/                     HDS list defs (whitelists, gear sets, raids)
    Patches/                  your defs added to HDS zones and lists
```

**What sits on your own def stays in your own def.** A stat line or a mod extension needs no folder
and no patch, because `MayRequire` on the entry drops it when HDS is missing:

```xml
<statBases>
  <HDS_SafeUnderwaterToMeters MayRequire="horizons.deepsea">4000</HDS_SafeUnderwaterToMeters>
</statBases>
<modExtensions>
  <li Class="horizons.deepsea.Defs.BuildingResistWaterExtension" MayRequire="horizons.deepsea" />
</modExtensions>
```

A def that only makes sense with HDS (a dive suit, a sea-floor mutator) can also live whole in the
gated folder; then the `MayRequire` is not needed.

### Where `MayRequire` works

`MayRequire` is easy to put in the wrong place. It works on:

- a top-level def (`<ThingDef MayRequire="...">`),
- any `<li>` inside a list, and a stat entry,
- the `<li>` children of a `PatchOperationSequence`.

**It does nothing on an `<Operation>` node.** RimWorld runs every operation in a `Patches/` file and
ignores the attribute there. That is why a patch onto an HDS zone belongs in the gated folder. A
patch that needs a second mod as well as HDS is a sequence with `MayRequire` on its `<li>`
([example](#another-mods-building)).

### Write the full class name of an extension

Write it into the def's `<modExtensions>`, with `MayRequire` on the `<li>`:

```xml
<ThingDef ParentName="BuildingBase">
  <defName>AF_TidalGenerator</defName>
  <modExtensions>
    <li Class="horizons.deepsea.Defs.BuildingResistWaterExtension" MayRequire="horizons.deepsea" />
  </modExtensions>
</ThingDef>
```

Always write the **full class name** in `Class="..."`. Almost every extension lives in
`horizons.deepsea.Defs`; the few that do not are named in full in their recipe.

An extension on a def you do not own is a patch:
[Patching content you do not own](#patching-content-you-do-not-own).

### A defName is forgiving, a def reference is not

Every field table has a **Type** column. Two of them behave very differently:

| Type | Written as | If the named def does not exist |
|---|---|---|
| `string` (a defName) | `<animal>AF_Cod</animal>` | **silently ignored**, no log line. Safe for content from mods that may not be installed |
| a def reference (`ThoughtDef`, `ThingDef`, ...) | the same XML | **red error** at load. Name only defs you know are there, or put `MayRequire` on the `<li>` |

Almost everything HDS takes is a `string`. The typed exceptions are marked in the tables.

Some fields were renamed. The old names in [Renamed fields](#renamed-fields) still load, so
older XML keeps working; new XML uses the names in the tables.

The other types are plain RimWorld:

| Type | Written as | Note |
|---|---|---|
| `float` / `int` / `bool` | `0.75`, `4`, `true` | |
| `IntRange` / `FloatRange` | `3~6`, `0.8~1.2` | a tilde, not a dash |
| `ColorInt` | `(255,244,210,0)` | components **0 - 255** |
| `Color` | `(0.9, 0.9, 1.0, 1.0)` | components **0.0 - 1.0** |
| `enum` | `Ocean`, `Industrial` | allowed values are listed per field |
| `List<T>` | `<li>` children | |
| `SimpleCurve` | `<li>(0, 1)</li>` points | |

### Patching content you do not own

Another mod's animal, building or faction, or a vanilla def, is not yours to edit. It gets a patch
with the same fields the recipe writes into your own def; every chapter ends with its case.

- **A patch for another mod needs that mod and HDS.** `MayRequire` does nothing on an
  `<Operation>`, so put the patch in your gated HDS folder and wrap it in a
  `PatchOperationSequence` with `MayRequire` on each `<li>` ([example](#another-mods-building)). If
  the other mod gets a lot of patches, give it its own load folder instead.
- **An extension** goes on with `PatchOperationAddModExtension`. It creates `<modExtensions>` when
  the def has none and appends when it already has one, so you never need to know which case you
  are in.
- **A stat** goes on with a `PatchOperationConditional`: patches run before inheritance, so a def
  that inherits `statBases` from its parent has no node of its own ([example](#another-mods-apparel)).
- **An entry on an HDS zone or list** is the same patch as for your own content, with the other
  mod's package id as `MayRequire` on the `<li>` ([example](#another-mods-animal)).

### Check the log

Start the game with your mod and HDS, open the debug log and look for red lines naming your defs.
The most common mistakes are in [Troubleshooting](#troubleshooting).

---

# What you can do

Every recipe works on your own defs. The last section of each chapter does the same for another
mod's or vanilla's content.

**[Animals and other species](#animals-and-other-species)**

| I want to | Recipe |
|---|---|
| spawn my animal in a zone | [Spawning an animal in a zone](#spawning-an-animal-in-a-zone) |
| keep my animal or race alive at depth, let it swim | [Keeping an animal alive](#keeping-an-animal-alive) |
| make a race ignore depth hazards (insectoids, constructs) | [Species the sea cannot touch](#species-the-sea-cannot-touch) |
| keep a species to fresh or salt water | [Fresh or salt water](#fresh-or-salt-water) |
| change how many animals a zone holds | [How many animals a zone holds](#how-many-animals-a-zone-holds) |
| put another mod's animal in a zone | [Another mod's animal](#another-mods-animal) |

**[Plants](#plants)**

| I want to | Recipe |
|---|---|
| spawn my plant wild in a zone | [Spawning a plant in a zone](#spawning-a-plant-in-a-zone) |
| keep my plant alive in open water | [Keeping a plant alive](#keeping-a-plant-alive) |
| make a plant a crop | [Crops](#crops) |
| make a plant grow only in water, or wet and dry | [Needing water](#needing-water) |
| find out why my plant never regrows | [Making your plant regrow](#making-your-plant-regrow) |
| keep a plant to fresh or salt water | [Fresh or salt water for plants](#fresh-or-salt-water-for-plants) |
| change how many plants a zone holds | [How many plants a zone holds](#how-many-plants-a-zone-holds) |
| see which plants HDS ships | [Plants HDS ships](#plants-hds-ships) |
| ask from C# whether a plant is a sea crop | [Reading it back from C#](#reading-it-back-from-c) |
| put another mod's plant or crop in a zone | [Another mod's plant or crop](#another-mods-plant-or-crop) |

**[Colonists and gear](#colonists-and-gear)**

| I want to | Recipe |
|---|---|
| make apparel give air and resist pressure | [Apparel: oxygen and pressure](#apparel-oxygen-and-pressure) |
| make my vacuum gear or air system count | [Vacuum gear and your own air system](#vacuum-gear-and-your-own-air-system) |
| make a suit work only with its helmet | [Suit and helmet as a set](#suit-and-helmet-as-a-set) |
| light up the sea floor with my dive suit, or turn the light off | [The diver light](#the-diver-light) |
| protect through a gene, hediff or implant | [Genes](#genes) (same stat) |
| add my own depth-scaled illness | [Your own depth hazard](#your-own-depth-hazard) |
| add diseases to a zone | [Diseases](#diseases) |
| have raiders and visitors wear my dive kit | [Dive gear sets for NPCs](#dive-gear-sets-for-npcs) |
| start my scenario on the sea floor or in dive gear | [A sea-floor scenario](#a-sea-floor-scenario) |
| rate another mod's apparel | [Another mod's apparel](#another-mods-apparel) |

**[Terrain, rock and ore](#terrain-rock-and-ore)**

| I want to | Recipe |
|---|---|
| add terrain to a zone | [Terrain](#terrain) |
| keep HDS content off my terrain, or tell HDS it is water | [How a terrain behaves as water](#how-a-terrain-behaves-as-water) |
| add stone, ore veins or minerals | [Rock and ore](#rock-and-ore) |
| make an ore wake the Eyemother | [An ore that wakes the Eyemother](#an-ore-that-wakes-the-eyemother) |

**[Map features and places](#map-features-and-places)**

| I want to | Recipe |
|---|---|
| run my GenStep only on some tiles, or a vanilla one on the sea floor | [Where a gen step may run](#where-a-gen-step-may-run) |
| add a themed map type (wreck field, kelp forest) | [Seabed shapes](#seabed-shapes) |
| scatter my things on a zone's maps | [Landmarks on a map](#landmarks-on-a-map) |
| put my landmark or map feature on the sea-floor globe | [Landmarks on the world map](#landmarks-on-the-world-map) |
| place loot crates that are not free to pick up | [Where loot belongs](#where-loot-belongs) |
| turn my biome into a sea-floor region | [Your own biome](#your-own-biome) |

**[Buildings](#buildings)**

| I want to | Recipe |
|---|---|
| run my generator on the sea floor, protect a machine from pressure | [Buildings outdoors](#buildings-outdoors) |
| keep items in my storage from rotting underwater | [Storage that keeps its contents dry](#storage-that-keeps-its-contents-dry) |
| make my wall or material hold the sea back | [Watertight walls and materials](#watertight-walls-and-materials) |
| make another mod's building work underwater | [Another mod's building](#another-mods-building) |

**[Weapons and abilities](#weapons-and-abilities)**

| I want to | Recipe |
|---|---|
| use my weapon underwater | [Weapons](#weapons) |
| allow or block my ability underwater | [Abilities and targeters](#abilities-and-targeters) |

**[Factions and raids](#factions-and-raids)**

| I want to | Recipe |
|---|---|
| give my faction bases on the sea floor | [Settle a faction on the sea floor](#settle-a-faction-on-the-sea-floor) |
| let my faction raid underwater | [Underwater raids](#underwater-raids) |
| settle another mod's faction on the sea floor | [Another mod's faction](#another-mods-faction) |

**[Incidents, events and weather](#incidents-events-and-weather)**

| I want to | Recipe |
|---|---|
| let my incident fire underwater | [Let an incident fire underwater](#let-an-incident-fire-underwater) |
| let my skyfaller land underwater | [Skyfallers](#skyfallers) |
| add an ambient or mood event | [Your own ambient event](#your-own-ambient-event) |
| let my weather run underwater | [Weather](#weather) |
| limit my world condition by depth | [World conditions](#world-conditions) |
| keep my ritual off the sea floor | [Rituals underwater](#rituals-underwater) |

**[Quests](#quests)**

| I want to | Recipe |
|---|---|
| keep my quest off the sea floor | [Keep a quest off the sea floor](#keep-a-quest-off-the-sea-floor) |
| keep a vanilla or DLC quest off the sea floor | [A quest you do not own](#a-quest-you-do-not-own) |
| put my quest site on the sea floor | [Quest sites on the sea floor](#quest-sites-on-the-sea-floor) |
| build a quest chain without C# | [Quest chains and research parts](#quest-chains-and-research-parts) |

**Reference**
[C# API](#c-api) -
[Troubleshooting](#troubleshooting) -
[Renamed fields](#renamed-fields)

---

# Animals and other species

Everything about a creature on the sea floor in one place: making it spawn, keeping it alive, how it
swims and how many of it a zone holds. Fish, eels, seals, insectoids and a merfolk race all work the
same way.

## Spawning an animal in a zone

**What it does.** Makes your animal spawn on the sea floor of a zone.

**There is no HDS def for this.** A zone's vanilla `wildAnimals` list is the whole whitelist: an
animal spawns on a sea-floor map only if a zone there lists it.

**Steps**

1. Give the race the right rating ([Keeping an animal alive](#keeping-an-animal-alive)). Without it,
   it never appears.
2. Add it to the `wildAnimals` of each zone it should live in, from a patch in your gated folder.

```xml
<Operation Class="PatchOperationAdd">
  <xpath>Defs/BiomeDef[defName="HDS_Underwater_Twilight"]/wildAnimals</xpath>
  <value>
    <li><animal>AF_LanternFish</animal><commonality>2.0</commonality></li>
  </value>
</Operation>
```

Another mod's animal goes on the same list: [Another mod's animal](#another-mods-animal).

**What HDS works out for you**

| Used for | Read from |
|---|---|
| Predator Activity event | `race.predator` |
| Migrating Fish Swarm event | every listed animal that is not a predator |
| Manhunter packs | the same zone list |
| Group size | `PawnKindDef.wildGroupSize` |
| How much spawns | `animalDensity` on the zone ([How many animals a zone holds](#how-many-animals-a-zone-holds)) |

There is no `predator`, `schooling` or `aquatic` field to set. To keep your animal out of manhunter
packs, set `canArriveManhunter` to `false` on its PawnKindDef.

---

## Keeping an animal alive

**What it does.** Makes a species (animal or humanlike) survive underwater on its own body.

**Typical uses.** Fish, eels, seals, a merfolk race.

**Steps**

1. Pick the deepest zone the species lives in.
2. Name it in a `SafeUnderwaterExtension` on the race `ThingDef`, never on the `PawnKindDef`. The
   species is then safe in that zone and every shallower one.
3. Set `race.waterCellCost` so it swims instead of wading.
4. To make it **spawn** somewhere, add it to a zone list as well
   ([Spawning an animal in a zone](#spawning-an-animal-in-a-zone)).

```xml
<ThingDef ParentName="AnimalThingBase">
  <defName>AF_LanternFish</defName>
  <race>
    <waterCellCost>1</waterCellCost>
  </race>
  <modExtensions>
    <li MayRequire="horizons.deepsea" Class="horizons.deepsea.Defs.SafeUnderwaterExtension">
      <toZone>Midnight</toZone>
    </li>
  </modExtensions>
</ThingDef>
```

`toZone` is one of `Sunlight`, `Twilight`, `Midnight`, `Abyssal`, `Hadal`. A child def overrides its
parent's `toZone` with its own. The info card shows one row, "Safe underwater down to": the zone name
for a `toZone` rating, meters with the zone behind them ("700 m (twilight zone)") for a number.

**A number instead of a zone.** For a species that lives only in part of a zone, put meters in
`statBases`. When both are set the deeper one counts.

```xml
<ThingDef ParentName="AnimalThingBase">
  <defName>AF_ReefEel</defName>
  <statBases>
    <HDS_SafeUnderwaterToMeters MayRequire="horizons.deepsea">4000</HDS_SafeUnderwaterToMeters>
  </statBases>
  <race>
    <waterCellCost>1</waterCellCost>
  </race>
</ThingDef>
```

The stat defaults to `0`, so a land animal on an ocean map suffocates without any list naming it.
There is no tag, no blacklist and nothing else to declare.

**How the stat works.** One comparison decides: a creature whose max dive depth covers the map depth
takes no deep-sea harm at all; one meter short, and exposure climbs as for an unprotected creature
until it dies. For animals HDS answers the question once: an animal whose rating covers its map is
skipped by the hazards entirely, and the spawn check uses the same rule, so "may spawn here" and
"survives here" can never disagree.

**How it swims.** `race.waterCellCost` is vanilla pathing, not survival. HDS reports flooded cells to
the pathfinder as water, so vanilla's water cost applies on its maps too:

| `waterCellCost` | Means |
|---|---|
| `1` | a swimmer, water costs nothing. Use this for anything fully aquatic |
| `10` | a wader (vanilla bears and sheep) |
| left out | plain terrain cost, no preference either way |

A Biotech `GeneDef.waterCellCost` wins over the race value. Nothing multiplies `MoveSpeed` underwater;
slow water is vanilla's path cost.

**Good to know**

- An animal on a zone list with too low a stat simply never appears there.
- The stat must be **on the def**. A pawn that reads 100% oxygen at runtime (insect, drone, Anomaly
  entity) is still not an aquatic species.
- Submarine traders and visitors bring no animals at all. The vehicle is the pack animal.
- HDS patches the vanilla sea mammals itself (seals, sea lions, walruses, otters): just enough for a
  shallow map, lethal deeper. `docs/architecture/cross-mod-biomes.md` derives every value.

---

## Species the sea cannot touch

**What it does.** Makes a race ignore depth hazards completely - no oxygen, no pressure, no drowning -
down to a depth you choose.

**Typical uses.** Insectoids, constructs, void creatures.

HDS ships the vanilla and Odyssey insectoids immune down to the twilight zone. Anomaly entities are
immune everywhere without an entry. Shamblers and other mutants are humanlike and are **not**: they
need gear like a colonist. Your own insectoid is not immune until you list it.

**Steps**

1. Write an `HDS_HazardImmuneRaceWhitelistDef` of your own (it merges with HDS's).
2. List each race. Add `deepestZone` to stop the immunity below a zone.

```xml
<HDS_HazardImmuneRaceWhitelistDef>
  <defName>AF_HazardImmuneRaces</defName>
  <immuneRaces>
    <li>
      <race>AF_TrenchMite</race>
      <deepestZone>HDS_Underwater_Abyssal</deepestZone>
    </li>
    <li>AF_VoidCrawler</li>
  </immuneRaces>
</HDS_HazardImmuneRaceWhitelistDef>
```

| Field | Type | Meaning |
|---|---|---|
| `race` | `string` | race ThingDef defName, not a PawnKindDef. A bare `<li>defName</li>` is the same as an entry without `deepestZone` |
| `deepestZone` | `string` | one of the five zone defNames. Immune down to this zone, hazards start in the next one. Left out = immune everywhere |

**Good to know**

- A typo in `race` is silently ignored.
- A `deepestZone` that names no zone logs a warning and leaves the race immune everywhere.
- Two defs listing the same race keep the **deeper** limit.
- Immune is not aquatic: nothing spawns the race in the ocean for you ([Spawning an animal in a zone](#spawning-an-animal-in-a-zone)).
- The corpse is not covered; it rots by the normal underwater rules.

---

## Fresh or salt water

**What it does.** Keeps a species to the water it belongs in. A dive under a lake or a river gives a
freshwater map, every sea-floor map is saltwater.

**Typical uses.** A trout that should never turn up in the ocean, a reef fish that should never turn
up in a lake.

The type is vanilla's own `WaterBodyType` (`Freshwater`, `Saltwater`), the same value vanilla puts on
water terrain. Put it on the race `ThingDef` or the plant `ThingDef`:

```xml
<ThingDef ParentName="AnimalThingBase">
  <defName>AF_Trout</defName>
  <modExtensions>
    <li Class="horizons.deepsea.Defs.WaterBodyExtension" MayRequire="horizons.deepsea">
      <waterBodyType>Freshwater</waterBodyType>
    </li>
  </modExtensions>
</ThingDef>
```

| `waterBodyType` | Spawns wild on |
|---|---|
| left out (or no extension) | both kinds of water, as before |
| `Freshwater` | maps below a lake or a river only |
| `Saltwater` | sea-floor maps only |

**Good to know**

- It decides only where the species **spawns wild**: vanilla's wild animal and plant spawners, HDS's
  own plant clusters and wild animals sent in by incidents. Nothing is harmed in the wrong water, and
  a crop can still be sown anywhere its own rules allow.
- The depth rating still applies on top: a freshwater fish needs its `HDS_SafeUnderwaterToMeters` too.
- HDS follows vanilla's fishing lists (`BiomeDef.fishTypes`): guppy, piranha, tilapia, bass, catfish
  and frostfish are `Freshwater`; bluefish, cod, flounder, dogfish, tuna and marlin are `Saltwater`;
  salmon and toxfish live in both. The deep-sea animals, coral, kelp and seagrass are `Saltwater`, so
  a lake or river map has fish but no HDS flora.
- Read it back in C# with `HorizonsDeepseaApi.WaterBodyTypeOf(def)`.

---

## How many animals a zone holds

**What it does.** Changes the amount of wildlife, not the kinds.

Adding species to a list says **what** may spawn, never **how much**. So any number of mods can widen
a zone's pool without crowding it. The amount is the zone's vanilla `animalDensity`: ecosystem
weight per 10 000 cells. This is **biomass, not headcount**.

What HDS ships:

| Zone | `animalDensity` |
|---|---|
| Sunlight | 1.7 |
| Twilight | 1.3 |
| Midnight | 0.8 |
| Abyssal | 0.5 |
| Hadal | 0.5 |

**Give your animal a fair `ecoSystemWeight`.** These numbers look low next to vanilla (TropicalSwamp
6.50), but fish are small: the same density buys many more of them. Give your fish's `PawnKindDef` the
`ecoSystemWeight` vanilla gives an animal of the same `baseBodySize`:

| `baseBodySize` | `ecoSystemWeight` |
|---|---|
| below 0.25 | about 0.2 |
| up to 0.45 | 0.3 |
| up to 1.5 | 0.5 |
| above 1.5 | 1.0 |

The derivation is in `1_HDS_BiomeDef_Sunlight.xml`.

A [seabed shape](#seabed-shapes) can raise or lower the amount on some maps with
`animalDensityFactor`.

---

## Another mod's animal

Two patches, both from your gated folder.

**The rating** targets the other mod's def, so it goes inside a sequence
([Patching content you do not own](#patching-content-you-do-not-own)). Add a
`SafeUnderwaterExtension` that names its deepest zone. It needs no conditional:
`PatchOperationAddModExtension` creates `<modExtensions>` when the def has none, and inheritance
merges it with the parent's list later.

```xml
<Operation Class="PatchOperationAddModExtension">
  <xpath>Defs/ThingDef[defName="DWF_Hatchetfish"]</xpath>
  <value>
    <li Class="horizons.deepsea.Defs.SafeUnderwaterExtension">
      <toZone>Hadal</toZone>
    </li>
  </value>
</Operation>
```

An exact number in meters goes into `statBases` instead, by a conditional patch like
[apparel](#another-mods-apparel).

**The zone list** is HDS's, so this is the same patch as for your own animal. Put `MayRequire` with
the other mod's package id on the `<li>`, and the entry drops when that mod is missing:

```xml
<Operation Class="PatchOperationAdd">
  <xpath>Defs/BiomeDef[defName="HDS_Underwater_Twilight"]/wildAnimals</xpath>
  <value>
    <li MayRequire="nessie.deepwaterfish"><animal>DWF_Hatchetfish</animal><commonality>1.1</commonality></li>
  </value>
</Operation>
```

---

# Plants

Everything about a plant on the sea floor in one place: making it spawn wild, keeping it alive,
sowing it as a crop, whether it needs water, and why it might never regrow.

## Spawning a plant in a zone

**What it does.** Makes your plant grow wild on the sea floor of a zone.

**There is no HDS def for this.** Add the plant to the zone's vanilla `wildPlants` list, from a patch
in your gated folder:

```xml
<Operation Class="PatchOperationAdd">
  <xpath>Defs/BiomeDef[defName="HDS_Underwater_Sunlight"]/wildPlants</xpath>
  <value>
    <li><plant>AF_SeaFan</plant><commonality>1.5</commonality></li>
  </value>
</Operation>
```

Cluster size comes from `plant.wildClusterRadius` on your plant, and whether it can be sown from
`plant.sowTags`. You never repeat either in the list.

**Good to know**

- **Being on a zone list changes where the plant may grow.** A plant that a zone lists and no land
  biome does needs water ([Needing water](#needing-water)). For a plant that grows wet and dry, use
  the rating alone ([Keeping a plant alive](#keeping-a-plant-alive)).
- The plant must also regrow at the zone's light and temperature, or it is placed once and never
  comes back ([Making your plant regrow](#making-your-plant-regrow)).

---

## Keeping a plant alive

**What it does.** Decides whether a plant survives in a cell open to the sea.

A plant in a cell open to the sea **stops growing and dies within about a day**. It shows as *dying*
in the inspect pane, like a cave plant without light. Reseal the room in time and it recovers.

A plant is spared when any of these holds:

| Spared because | Meaning |
|---|---|
| its `HDS_SafeUnderwaterToMeters` covers the zone | the plant's own rating in `statBases` |
| `plant.treeCategory` is `Super` | the special trees (anima, gauranlen, polux, harbinger, archean) and their subplants. Derived from the vanilla flag, so a modded special tree that sets it is covered |
| the zone's `wildPlants` lists it | it belongs on this sea floor, wild or sown |
| it is sowable in any ocean zone | a declared sea crop stays alive off its home zone |
| the biome has no plant list at all | HDS leaves maps it does not own alone |

**Its own rating** is the way for a plant that no zone lists, or that should also live off its home
zone. Rate it for the bottom of its deepest zone; `10000` is the coral case, good at every depth. A
midnight-zone sea fan:

```xml
<ThingDef ParentName="PlantBase">
  <defName>AF_SeaFan</defName>
  <statBases>
    <HDS_SafeUnderwaterToMeters MayRequire="horizons.deepsea">4000</HDS_SafeUnderwaterToMeters>
  </statBases>
  <plant>
    <growMinGlow>0</growMinGlow>
  </plant>
</ThingDef>
```

A `SafeUnderwaterExtension` with `toZone` works on a plant as on an animal
([Keeping an animal alive](#keeping-an-animal-alive)).

Surviving is not growing: a special tree still needs `growMinGlow` light, so a sapling below the
sunlight zone needs a lamp.

---

## Crops

**What it does.** Decides which plants the player can sow on the sea floor.

There is only vanilla's growing zone. HDS changes **which plants it offers**, cell by cell:

| Where the growing zone is | What the player can sow |
|---|---|
| in a sealed, drained, pressurised room | the full vanilla list - potatoes, rice, healroot |
| open to the sea | only the zone's sowable sea plants |
| open to the sea, set to a plant that cannot grow there | sowing is forced off and greyed out, with the reason in the tooltip |
| sealed again | the toggle comes back; the player's own setting was never changed |

### Declaring a crop

**Steps**

1. Give your plant `plant.sowTags` containing `Ground`.
2. Keep `plant.fertilityMin` at or near 0. Sea-floor sand has fertility 0.10.
3. Add the plant to the `wildPlants` of each zone that should grow it
   ([Spawning a plant in a zone](#spawning-a-plant-in-a-zone)).

| Plant field | Effect underwater |
|---|---|
| `plant.sowTags` with `Ground` | makes it a crop wherever a zone lists it |
| `plant.sowResearchPrerequisites` | optional, enforced by vanilla |
| `plant.mustBePermanentDarknessToSow` | works: the midnight zone and deeper are permanently dark |
| `plant.interferesWithRoof` | **avoid**: the midnight zone and deeper are roofed everywhere |
| `plant.fertilityMin` | keep it low. HDS lowers vanilla's "fertility too low" bar on its maps to the lowest `fertilityMin` among the zone's crops |

A commonality of `0` removes the plant from the menu entirely. Use a small value for something that
should be farmable but rare in the wild.

A crop from another mod goes on an HDS zone too, never on that mod's biome:
[Another mod's plant or crop](#another-mods-plant-or-crop).

---

## Needing water

The other half of the question: must the plant stand in water? **A plant needs water when a zone's
`wildPlants` lists it and no land biome does.** There is no field for it; the lists are the
declaration.

| | |
|---|---|
| Where a water plant may be sown | a cell with any flood water, or a hydroponics basin (it brings its own water, even in a dry room) |
| What happens anywhere else | it stops growing and dies within about a day |

**Pick the recipe by what you want:**

| I want | Do |
|---|---|
| a crop that only grows underwater | zone `wildPlants` + `sowTags` ([Declaring a crop](#declaring-a-crop)) |
| wild sea flora, never farmable | zone `wildPlants`, no `sowTags` |
| a plant that grows wet **and** dry | keep it off every zone's `wildPlants` and give it `HDS_SafeUnderwaterToMeters` in `statBases` (200 sunlight, 1000 twilight, 4000 midnight, 6000 abyssal, 10000 hadal). It survives open water but will not spawn wild on the sea floor |

Adding a **land** plant to a zone list keeps it a land plant: a plant a land biome already lists never
starts demanding water.

When sowing is refused, the tooltip says which rule spoke:

| Key | Refused because |
|---|---|
| `HDS.Farming.SowBlockedDry` | the plant needs water and no cell of the zone is wet or has a basin |
| `HDS.Farming.SowBlockedExposed` | the plant does not survive exposure and the zone is open to the sea |
| `HDS.Farming.SowBlockedBiome` | an HDS plant off its own zone. Never applies to your plants |

---

## Making your plant regrow

**What it does.** Explains why a plant can be placed on the sea floor but never regrow, and how to fix
it.

Water temperature depends on **depth and latitude**: a sunlit reef runs from about 30 degrees in the
tropics to freezing inside the polar circle. From the midnight zone down every map reads 4 to 1.5
degrees. Cold and hot currents push a map to -20 degrees or the other way, with the usual vanilla
leafless effects.

At startup HDS checks every listed plant once against each zone's reference values:

| Your plant needs | Zone values (Sunlight / Twilight / Midnight / Abyssal / Hadal) |
|---|---|
| `plant.growMinGlow` at or below the zone's daylight, or `cavePlant` `true` | 0.90 / 0.50 / 0.40 / 0.30 / 0.20 |
| not `plant.dieIfLeafless`, if the zone is colder than the leafless threshold | 20 / 8 / 4 / 2 / 1.5 degrees |

A plant that fails is still placed at map generation, at a fixed growth stage, but it never regrows.
The log names the plant, the biome and the reason. **The usual fix: set `growMinGlow` to 0.**

---

## Fresh or salt water for plants

The same `WaterBodyExtension` as for animals ([Fresh or salt water](#fresh-or-salt-water)), on the
plant `ThingDef`:

```xml
<ThingDef ParentName="PlantBase">
  <defName>AF_SeaFan</defName>
  <modExtensions>
    <li Class="horizons.deepsea.Defs.WaterBodyExtension" MayRequire="horizons.deepsea">
      <waterBodyType>Saltwater</waterBodyType>
    </li>
  </modExtensions>
</ThingDef>
```

It decides only where the plant **spawns wild**: vanilla's wild plant spawner and HDS's own plant
clusters. Nothing is harmed in the wrong water, and a crop can still be sown anywhere its own rules
allow. HDS's coral, kelp and seagrass are `Saltwater`, so a lake or river map has no HDS flora.

---

## How many plants a zone holds

**What it does.** Changes the amount of flora, not the kinds.

Adding plants to `wildPlants` says **what** may grow, never **how much**. The amount is the zone's
vanilla `plantDensity`, a share of cells: `1.00` = 10 000 plants per 10 000 cells (vanilla
Grasslands).

| Zone | `plantDensity` |
|---|---|
| Sunlight | 0.07 |
| Twilight | 0.014 |
| Midnight | 0.0045 |
| Abyssal | 0.0015 |
| Hadal | 0.0022 |

A [seabed shape](#seabed-shapes) can raise or lower the amount on some maps with
`plantDensityFactor`, or add flora with `additionalWildPlants`.

---

## Plants HDS ships

| Plant | Zones | Notes |
|---|---|---|
| `HDS_Plant_Kelp` | Sunlight, Twilight | the starting crop: 8 `HDS_RawKelp`, edible raw |
| `HDS_Plant_Seagrass` | Sunlight | not sowable, but grazers eat it (like vanilla moss). Only on floors with fertility 0.05 or more |
| `HDS_Plant_TallSeagrass` | Sunlight | the tall-grass twin of seagrass, in its own meadows |
| seven corals | various | scenery only: not sowable, cutting them yields nothing |

---

## Reading it back from C#

For C# mods. All static, safe after defs load, on `horizons.deepsea.Defs.HDS_BiomeContent`:

| Method | Answers |
|---|---|
| `IsSowableInBiome(ThingDef, string biomeDefName)` | is this plant a crop of that zone? |
| `IsSowableAnywhere(ThingDef)` | cheap "belongs in water" test |
| `IsNativeToAnyOceanBiome(ThingDef)` | is it on any zone's plant list? (It needs water only if no land biome lists it too) |
| `IsNativeToBiome(ThingDef, string biomeDefName)` | is it on that zone's plant list at all? |
| `HasPlantList(string biomeDefName)` | does that biome have flora HDS knows about? |
| `LowestSowableFertilityMin(string biomeDefName)` | lowest `fertilityMin` among that zone's crops |
| `AnimalsForBiome` / `PredatorAnimalsForBiome` / `NonPredatorAnimalsForBiome` | the zone's `PawnKindDef`s, already filtered |

---

## Another mod's plant or crop

**A plant from another mod goes on an HDS zone**, never on that mod's biome. Add it as
`<li MayRequire="their.package.id">` to the zone's `wildPlants`, like an
[animal](#another-mods-animal). Patching their biome instead makes HDS treat that biome's flora as
sea flora, and every unlisted plant of theirs then dies on a flooded map of it.

A plant that should survive open water without spawning wild gets the rating by patch, the same way
as an animal: a `SafeUnderwaterExtension` with `toZone`, or a number in `statBases` by a conditional
patch ([Another mod's apparel](#another-mods-apparel)).

---

# Colonists and gear

How a colonist survives the deep: apparel, vacuum gear, genes and implants all add to the same stat.
Also the illnesses of the deep, the dive kits NPCs are dressed in, and sea-floor scenarios. A race
that breathes water on its own body is rated like an animal
([Keeping an animal alive](#keeping-an-animal-alive)).

## Apparel: oxygen and pressure

**What it does.** Gives apparel a deep-sea rating, so a colonist wearing it can breathe and survive
the pressure.

**Typical uses.** A rebreather mask, a hardsuit, a pressure helmet, a cheap shallow-water snorkel.

**Steps**

1. Pick the depth in meters the full kit should be safe at ([table](#depth-zones-and-the-one-stat)).
2. Split that number over the pieces of the kit.
3. Put each piece's share in its `equippedStatOffsets`.

```xml
<ThingDef ParentName="ApparelMakeableBase">
  <defName>AF_RebreatherMask</defName>
  <equippedStatOffsets>
    <HDS_SafeUnderwaterToMeters MayRequire="horizons.deepsea">300</HDS_SafeUnderwaterToMeters>
  </equippedStatOffsets>
</ThingDef>
```

That is the whole API. Nothing to register.

**The same stat from other sources**

| Source | Field |
|---|---|
| Worn apparel | `<equippedStatOffsets>` on the ThingDef |
| A species or plant, a whole zone | `SafeUnderwaterExtension` with `toZone` on the ThingDef |
| A species or plant, an exact depth | `<statBases>` on the ThingDef |
| A gene | `<statOffsets>` on the GeneDef |
| A gene, at any depth | `DepthImmunityExtension` on the GeneDef ([Genes](#genes)) |
| A hediff, implant or surgery | `<statOffsets>` on the HediffDef stage |

**Good to know**

- **Everything adds up**, with no cap. HDS's own modern kit is suit 700 m, helmet 300 m and tank
  100 m (1100 m): suit and helmet cover the whole twilight zone, the tank is a reserve for a
  pressure surge. The brass kit is suit 200 m and helmet 300 m (500 m), sunlight zone only.
- **It is a hard limit.** At or below the map depth the pawn is safe; one meter short and it is as
  unprotected as a bare pawn. Keep normal pawn gear at about 1100 m or less; deeper work belongs to
  elevators, dry habitats, vehicles and machines.
- Broken apparel (0 HP) still gives its `equippedStatOffsets`. Only [set bonuses](#suit-and-helmet-as-a-set)
  check hit points.
- Vacuum protection supplies **air only**, never pressure. See the next recipe.
- Two extensions replace a number: `SafeUnderwaterExtension` names a zone (creatures and plants, not
  apparel, since apparel adds up), and `DepthImmunityExtension` on a gene means "any depth"
  ([Genes](#genes)).
- NPCs do not pick up loose apparel; they are dressed from [dive gear sets](#dive-gear-sets-for-npcs).
- **Upgrading from an old HDS version?** The stat used to be a fraction from 0 to 1. Gear, genes and
  humanlike races convert at 1.0 = 500 m. Animals and plants take the bottom of the deepest zone they
  tolerated: 0.125 = 200, 0.225 to 0.70 = 1000, 0.75 and 0.80 = 4000, 0.90 and 1.0 = 10000.
  After converting, check every number against the lower bound of the deepest zone it is meant for
  (200, 1000, 4000, 6000, 10000 m) and, for colonist gear, against a pressure surge there, which
  multiplies the pressure by 1.3 (about 263, 1303, 5203 m for the first three): 1.0 = 500 m falls
  short of most twilight maps. An old "1.0 = immune" gene
  becomes `DepthImmunityExtension`, not a number.
  `HDS_OxygenSupply` and `HDS_PressureResistance` are gone; HDS logs one red error at startup naming
  every def that still uses a dead stat.

---

## Vacuum gear and your own air system

**What it does.** Explains how Odyssey's `VacuumResistance` and HDS's stat work together, so your
vacsuit or life-support mod behaves sensibly underwater.

**The rule in one line: vacuum resistance is air, not a hull.** A vacsuit holds 1 atm in against
0 atm outside. It does nothing against 300 atm pushing in. So it lets a pawn breathe at any depth,
but it does not stop the pressure.

| Hazard | Reads |
|---|---|
| Pressure, crush, pressure shock | `HDS_SafeUnderwaterToMeters` against the map depth |
| Oxygen, hypoxia | full air if `HDS_SafeUnderwaterToMeters` covers the map depth, otherwise `VacuumResistance` |
| Drowning while downed in deep surface water | full air if `HDS_SafeUnderwaterToMeters` is above 0 m, otherwise `VacuumResistance` |

**What that means for your mod**

| You have | Result underwater |
|---|---|
| Vacuum gear, nothing else | breathes everywhere. Fine in the sunlight zone, crushed from the twilight zone on |
| Vacuum gear that should also hold pressure | add `HDS_SafeUnderwaterToMeters` to its `equippedStatOffsets`, like dive gear |
| An air system that should not seal against pressure | give it `VacuumResistance` |
| An air system that should do both | give it `HDS_SafeUnderwaterToMeters` |
| A gene or hediff with `VacuumResistance` | gives air, the same as gear |

**Good to know**

- Vanilla's vacsuit (0.32) and vacsuit helmet (0.69) together give full air.
- Everything that asks "is this pawn geared for diving?" reads `HDS_SafeUnderwaterToMeters` alone: the
  caravan gate, auto-dress, flood path costs, NPC gear and the retreat-to-air job. A vacsuit wearer
  counts as ungeared there.
- Without Odyssey the vacuum stat does not exist, and the oxygen channel reads `HDS_SafeUnderwaterToMeters`
  alone.
- It only works one way: a rebreather grants no vacuum resistance in space.
- Mechanoids take no underwater hazard above the midnight zone and no hypoxia at any depth.
- Read the result in C# with `HorizonsDeepseaApi.GetPawnAirSupply(pawn)` (air) and
  `GetPawnProtection(pawn)` (pressure). `GetPawnProtection` now returns `1` when the pawn's max dive
  depth covers the depth of its map and `0` otherwise.

---

## Suit and helmet as a set

**What it does.** Adds a bonus that only counts while two specific pieces are worn together.

**When you need it.** Only when half a kit must be worth **exactly nothing**. Usually you do not:
splitting the meters across the two pieces already shows what each piece does. No HDS kit uses the
set bonus.

**Steps**

1. Put the extension on one piece, normally the body.
2. Name the other piece in `requiredCompanion`.

```xml
<ThingDef ParentName="ApparelMakeableBase">
  <defName>AF_HardsuitBody</defName>
  <modExtensions>
    <li Class="horizons.deepsea.Defs.ApparelSetBonusExtension" MayRequire="horizons.deepsea">
      <requiredCompanion>AF_HardsuitHelmet</requiredCompanion>
      <safeUnderwaterBonusMeters>500</safeUnderwaterBonusMeters>
    </li>
  </modExtensions>
</ThingDef>
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `requiredCompanion` | `ThingDef` | *(unset)* | the other piece. Typed reference: a companion from another mod belongs in a patch that only loads with that mod |
| `safeUnderwaterBonusMeters` | `float` | `500` | meters added to the safe depth once the set is complete |

**Good to know**

- Both pieces must be above 0 HP.
- The bonus is added **on top of** the pieces' own stats.

---

## The diver light

**What it does.** A colonist in a sealed dive kit lights up the dark sea floor around them.

**It is free.** Worn apparel whose `HDS_SafeUnderwaterToMeters` adds up to at least the depth of the map
lights up on its own when it is rated for at least the sunlight zone (`maxDepth` of `HDS_DepthBand_Sunlight`), at
every depth: the depth of the map plays no part, so a diver in a dry habitat on a hadal map keeps the lamp. A lone
oxygen tank (100 m) stays dark. Genes and hediffs light nothing - only worn gear does.

**Steps, only if you want to change it**

1. Put the extension on the piece that carries the lamp (normally the helmet).
2. Set the fields you want to change. Leave the rest out.

```xml
<ThingDef ParentName="ApparelMakeableBase">
  <defName>AF_HardsuitHelmet</defName>
  <modExtensions>
    <li Class="horizons.deepsea.Defs.DiverLightExtension" MayRequire="horizons.deepsea">
      <glowRadius>14</glowRadius>
      <glowColor>(190,225,255,0)</glowColor>
    </li>
  </modExtensions>
</ThingDef>
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `emitsLight` | `bool` | `true` | `false` turns the light off for the **whole outfit**, whatever the other pieces say |
| `requiresDepthRatedGear` | `bool` | `true` | `false` makes a headlamp that burns even without gear rated for the sunlight zone |
| `glowRadius` | `float` | `-1` (default 9) | radius in cells. Negative keeps the default |
| `overlightRadius` | `float` | `-1` (default 3) | fully lit core in cells. Negative keeps the default |
| `glowColor` | `ColorInt` | warm near-white | components **0 - 255** |

**Good to know**

- Several lamps: the largest radius wins. A second lamp never dims a diver.
- Broken apparel (0 HP) lights nothing. Its max dive depth still counts.

### Retuning every diver light

This changes HDS itself, for every mod and every save. Patch `HDS_DiverLightGlower`. A single lamp is
retuned on its own apparel instead, with the extension above.

---

## Genes

**What it does.** A gene that adapts a xenotype to the deep sea.

**Typical uses.** Gill-folk, pressure-hardened deep dwellers, a half-adapted xenotype that still
needs a helmet.

**Steps**

1. Gate the gene on Biotech with `MayRequire="Ludeon.RimWorld.Biotech"`.
2. Add `HDS_SafeUnderwaterToMeters` to `statOffsets`.
3. Add the exclusion tag `HDS_AbyssalAdaptation` so your gene replaces HDS's own instead of stacking.

```xml
<GeneDef MayRequire="Ludeon.RimWorld.Biotech">
  <defName>AF_Gillfolk</defName>
  <biostatCpx>2</biostatCpx>
  <biostatMet>-2</biostatMet>
  <exclusionTags>
    <li>HDS_AbyssalAdaptation</li>
  </exclusionTags>
  <statOffsets>
    <HDS_SafeUnderwaterToMeters MayRequire="horizons.deepsea">300</HDS_SafeUnderwaterToMeters>
  </statOffsets>
</GeneDef>
```

At 300 m a gillfolk pawn is safe on every sunlight map (200 m at most, about 263 m in a pressure
surge); on the twilight floor it is safe only on maps no deeper than 300 m.

**Balance against HDS's two genes**

| Gene | `HDS_SafeUnderwaterToMeters` | Cpx | Met | Arc | Vanilla counterpart |
|---|---|---|---|---|---|
| `HDS_AbyssalAdaptation_Partial` | 300 | 1 | -1 | - | `VacuumResistance_Partial` |
| `HDS_AbyssalAdaptation_Total` | any depth (`DepthImmunityExtension`) | 3 | 0 | 1 | `VacuumResistance_Total` |

**A gene that works at any depth**

A number always has a zone below it: another mod can add a zone deeper than HDS's own 10000 m. For
a gene that should never meet a depth limit, add the marker `DepthImmunityExtension` instead of a
number. Any active gene that carries it sets `HDS_SafeUnderwaterToMeters` to infinity, and the stat reads
"any depth". Getting down there still needs an oceanic elevator or a gravship.

```xml
<GeneDef MayRequire="Ludeon.RimWorld.Biotech">
  <defName>AF_AbyssBorn</defName>
  <exclusionTags>
    <li>HDS_AbyssalAdaptation</li>
  </exclusionTags>
  <modExtensions>
    <li Class="horizons.deepsea.Defs.DepthImmunityExtension" MayRequire="horizons.deepsea" />
  </modExtensions>
</GeneDef>
```

HDS reads the marker only from genes today; on apparel, a race, a hediff or any other def it does
nothing.

**Good to know**

- `statOffsets` **add**. To lift a species from 250 m to 375 m, declare `125`.
- A gene gives air **and** pressure together. Only `VacuumResistance` gives air alone.
- Because it is a vanilla `statOffsets`, your number shows in the gene tooltip and the xenotype editor.
- When a pawn has two genes with the same exclusion tag, vanilla decides: a xenogene beats an
  endogene, and between two of the same kind the lower `displayOrderInCategory` wins.

---

## Your own depth hazard

**What it does.** Turns any `HediffDef` into a depth-driven illness: HDS adds severity while the pawn
is deep enough and removes the hediff when they come back up.

**Typical uses.** Abyssal dread, nitrogen narcosis, pressure headaches.

**Steps**

1. Write a normal `HediffDef` with your `stages`.
2. Add a `HediffCompProperties_SeverityPerDay` with a **negative** rate. HDS has no recovery of its
   own; without the comp the hediff never heals.
3. Add `HediffUnderwaterHazardExtension` and set where it starts and how fast it climbs.

```xml
<HediffDef>
  <defName>AF_AbyssalDread</defName>
  <hediffClass>HediffWithComps</hediffClass>
  <isBad>true</isBad>
  <comps>
    <li Class="HediffCompProperties_SeverityPerDay">
      <severityPerDay>-0.50</severityPerDay>
    </li>
  </comps>
  <modExtensions>
    <li Class="horizons.deepsea.Defs.HediffUnderwaterHazardExtension" MayRequire="horizons.deepsea">
      <depthThreshold>600</depthThreshold>
      <severityPerCheck>0.012</severityPerCheck>
      <maxSeverityDepth>2500</maxSeverityDepth>
      <maxSeverity>0.80</maxSeverity>
      <protectionSource>Oxygen</protectionSource>
    </li>
  </modExtensions>
</HediffDef>
```

What this does: nothing above 600 m. Below that, severity climbs by 0.012 per check (about every
250 ticks), reduced by the pawn's oxygen protection. The cap rises with depth and reaches 0.80 at
2500 m. Above 600 m the hediff is removed.

| Field | Type | Default | Meaning |
|---|---|---|---|
| `depthThreshold` | `float` | `0` | metres before it starts. Shallower, the hediff is removed |
| `severityPerCheck` | `float` | `0.01` | added per check while the pawn is not protected (protection is `1` or `0`, never a fraction). Useful range 0.005 - 0.05 |
| `maxSeverityDepth` | `float` | `200` | depth at which `maxSeverity` is reached. **Must be deeper than `depthThreshold`**, or the cap stays 0 and the hazard never builds; the default only suits a threshold under 200 m |
| `maxSeverity` | `float` | `1.0` | hard cap at any depth |
| `protectionSource` | `enum` | `None` | `None`, `Oxygen` or `Pressure` |
| `individualSensitivity` | `FloatRange` | `1~1` | per-pawn factor, rolled once for life. Scales rate **and** cap |
| `invertProtection` | `bool` | `false` | protection becomes the **cause** of the hazard |

**Good to know**

- Thresholds are metres, not zones ([ranges](#depth-zones-and-the-one-stat)). `600` starts halfway into the twilight
  zone; `200` would hit every twilight map.
- `severityPerCheck` is the **net** climb. HDS cancels your `severityPerDay` while the pawn is
  exposed, so do not compensate for it.
- Severity above the current cap is walked down by `severityPerDay`, so a pawn carries the illness up
  with them for a while.

---

## Diseases

**What it does.** Adds a disease that can strike colonists in a zone.

**Steps**

1. Write a normal disease `IncidentDef`.
2. Add it to the zone's `diseases` list.

```xml
<Operation Class="PatchOperationAdd">
  <xpath>Defs/BiomeDef[defName="HDS_Underwater_Abyssal"]/diseases</xpath>
  <value>
    <li><diseaseInc>AF_Disease_PressureBends</diseaseInc><commonality>40</commonality></li>
  </value>
</Operation>
```

`commonality` is vanilla's scale: 100 is as likely as flu in a temperate forest. You decide **which**
disease, never **how often**: the zone's `diseaseMtbDays` sets that (55 / 70 / 85 / 100 / 120 by
depth). HDS ships no insect-borne and no livestock diseases; matching that keeps the sea consistent.

---

## Dive gear sets for NPCs

**What it does.** Defines a complete dive kit that raiders, site pawns and visitors are dressed in
when they arrive underwater.

**Typical uses.** A medieval bronze diving bell suit for tribal raiders, a spacer hardsuit for
high-tech factions.

**Steps**

1. Write an `HDS_DiveGearSetDef` listing the apparel pieces.
2. Make sure the pieces add some `HDS_SafeUnderwaterToMeters`.
3. Optionally limit it to tech levels.

```xml
<HDS_DiveGearSetDef>
  <defName>AF_DiveKit</defName>
  <label>abyssal dive kit</label>
  <minTechLevel>Industrial</minTechLevel>
  <apparel>
    <li>AF_HardsuitBody</li>
    <li>AF_HardsuitHelmet</li>
  </apparel>
</HDS_DiveGearSetDef>
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `apparel` | `List<ThingDef>` | empty | the pieces. Typed: a piece from a DLC or another mod needs `MayRequire` on its `<li>` |
| `usableUnderwater` | `bool` | `true` | `false` keeps the set out of the NPC pool |
| `selectionWeight` | `float` | `1.0` | relative weight in the pool |
| `minTechLevel` / `maxTechLevel` | `enum TechLevel` | `Undefined` (no limit) | `Neolithic`, `Medieval`, `Industrial`, `Spacer`, ... |

**Good to know**

- No apparel is hardcoded in HDS. Every loaded set joins the pool automatically.
- A set is always applied **whole**. Its protection comes from the pieces' own stats.
- A usable set whose pieces add no max dive depth logs a config error and is never handed out.
- A set protects only down to the sum of its pieces. HDS picks, for each arriving NPC, a set
  whose sum covers the map depth (pressure surge included) and fits the faction's tech level.
  When no loaded set reaches that deep, the NPC gets the deepest set its tech level allows and is
  still unprotected there. The shipped sets reach 500 m (steampunk) and 1100 m (modern), so only a
  set of yours makes NPC visits to the midnight zone survivable; rated to 4000 m (about 5203 m for a
  pressure surge) it covers every map there.
- A rating between 0 and 1 on `HDS_SafeUnderwaterToMeters` or on `ApparelSetBonusExtension.safeUnderwaterBonusMeters`
  is read as meters and logs one startup warning listing the defs: it is almost always a value
  left on the old 0..1 scale.
- Pawns already sealed by race, gene or own gear are skipped.

---

## A sea-floor scenario

What a scenario of yours can add for HDS.

### Starting colonists in a set

A scenario can dress its starting pawns in any set. It is a vanilla pawn modifier, so `context` and
`chance` work as usual:

```xml
<li Class="horizons.deepsea.Colony.ScenPart_HDS_StartInDiveGear">
  <def>HDS_StartInDiveGear</def>
  <context>PlayerStarter</context>
  <chance>1</chance>
  <gearSet>AF_DiveKit</gearSet>
</li>
```

`HDS_Scenario_OceanFloor` ("Sunken landing") is a complete example.

### Starting on the sea floor

Every scenario already exists on a world with the ocean floor; HDS adds that layer itself. To make
the starting site page open on the sea floor with a random Sunlight tile selected, add:

```xml
<li Class="horizons.deepsea.Colony.ScenPart_HDS_StartOnOceanFloor">
  <def>HDS_StartOnOceanFloor</def>
</li>
```

The player can still pick any zone or switch back to the surface. Do not use vanilla
`ScenPart_ForcedMap` for this: it removes the site page and can land in the abyss.

You do not need a vanilla `ScenPart_PlanetLayer` for the ocean floor. If your scenario declares one
anyway, name `<layer>HDS_Layer_Ocean</layer>` with `<settingsDef>HDS_Ocean</settingsDef>`. HDS then
reuses your layer, and that settings def keeps the surface grid, so every sea-floor tile sits under
the matching surface tile. Any other settings def (such as `Orbit`) breaks that match.

---

## Another mod's apparel

An exact number in meters goes into `equippedStatOffsets` (or `statBases` for a species or a plant).
Patches run before inheritance, so a def that inherits the node from its parent has no node of its
own to add to. A conditional handles both cases: `match` adds to an existing node, `nomatch` creates
one. It goes inside a sequence in your gated folder
([Patching content you do not own](#patching-content-you-do-not-own)).

```xml
<Operation Class="PatchOperationConditional">
  <xpath>Defs/ThingDef[defName="DWF_Rebreather"]/equippedStatOffsets</xpath>
  <match Class="PatchOperationAdd">
    <xpath>Defs/ThingDef[defName="DWF_Rebreather"]/equippedStatOffsets</xpath>
    <value>
      <HDS_SafeUnderwaterToMeters>300</HDS_SafeUnderwaterToMeters>
    </value>
  </match>
  <nomatch Class="PatchOperationAdd">
    <xpath>Defs/ThingDef[defName="DWF_Rebreather"]</xpath>
    <value>
      <equippedStatOffsets>
        <HDS_SafeUnderwaterToMeters>300</HDS_SafeUnderwaterToMeters>
      </equippedStatOffsets>
    </value>
  </nomatch>
</Operation>
```

Write **one operation per def**. A conditional over `defName="A" or defName="B"` takes the `match`
branch as soon as one of them has the node and skips the other.

---

# Terrain, rock and ore

The ground and stone of a zone. Almost all of it is vanilla `BiomeDef` fields on the zone, patched
like any other biome; HDS adds only what vanilla has no field for.

## Terrain

**What it does.** Adds your ground to a zone, and tells HDS how a terrain behaves as water.

Terrain comes from the zone's vanilla `terrainsByFertility` and `terrainPatchMakers` lists, one
`<li><terrain/><min/><max/></li>` per entry. The patch size of terrain variety is
`terrainVarietyFrequency` on the zone ([Ore veins and rock density](#ore-veins-and-rock-density)).

### How a terrain behaves as water

**What it does.** Tells HDS whether a terrain is water, how deep, and whether HDS may spawn things on
it.

**When you need it.** Only when HDS would guess wrong. HDS derives everything from vanilla data, so
most terrain needs nothing. Typical cases: a modded water terrain with unusual tags, or a terrain
HDS should keep its content off (like vanilla Marsh).

```xml
<TerrainDef>
  <defName>AF_AbyssalOoze</defName>
  <modExtensions>
    <li Class="horizons.deepsea.Defs.TerrainWaterExtension" MayRequire="horizons.deepsea">
      <depthTier>Deep</depthTier>
      <category>Ocean</category>
    </li>
  </modExtensions>
</TerrainDef>
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `blocksContent` | `bool` | `false` | keeps every HDS spawner off this terrain |
| `depthTier` | `HDS_WaterDepth?` | derived | `None`, `Shallow`, `ChestDeep` or `Deep` |
| `category` | `WaterCategory?` | derived | `Lake`, `River` or `Ocean`. Picks the map type when a pawn dives in |
| `depthFraction` | `float?` | - | has no effect; kept so older XML still loads |

**Leaving a field out means "work it out".** Declare only what HDS gets wrong.

**How HDS works it out**

| Answer | Comes from |
|---|---|
| Water at all | `waterBodyType` not `None`, or `takeSplashes`, or a `Water` / `Ocean` / `River` tag |
| `Deep` | `passability` `Impassable`, or `pathCost` 200 or more |
| `Shallow` | the `ShallowWater` affordance |
| `ChestDeep` | water, and neither of the above |
| `category` | the `Ocean` / `River` tag, else `Saltwater` means `Ocean`, else `Lake` |

**Good to know**

- **Declaring your own `<tags>` or `<affordances>` replaces the parent's list.** If your terrain
  inherits from a water base and declares its own tags, add `<li>Water</li>` back or set `depthTier`
  yourself. Dropping `ShallowWater` makes a shallow terrain count as `ChestDeep`, which is divable.
- `ChestDeep` is divable, but a pawn standing in it does not swim.
- For terrain you own, declaring no affordance beyond Walkable also keeps HDS content off it.
- This only describes behaviour. Where a terrain is **generated** is `terrainsByFertility` on the zone.

---

## Rock and ore

**What it does.** Adds stone, ore veins and minerals to a zone.

Ordinary stone comes from the zone's vanilla `extraRockTypes` and `forceRockTypes`, plain `ThingDef`
lists.

### Ore veins and rock density

Vanilla has no field for these, so they live on `BiomeUnderwaterExtension` on the zone:

```xml
<li Class="horizons.deepsea.Defs.BiomeUnderwaterExtension">
  <zones><li>Midnight</li></zones>
  <rockDensity>1.05</rockDensity>
  <terrainVarietyFrequency>0.025</terrainVarietyFrequency>
  <rareRocks>
    <li><rockDef>MineablePlasteel</rockDef><rareChance>0.12</rareChance></li>
  </rareRocks>
</li>
```

| Field | Meaning |
|---|---|
| `rockDensity` | how much of the map is rock |
| `terrainVarietyFrequency` | patch size of terrain variety. `0.015` = very large stretches, `0.04` = small blotches |
| `rareRocks` | mineral lumps. Ordinary stone comes from `extraRockTypes` |
| `rareChance` (per entry) | how rare the mineral is, 0 to 1. It works twice: as the chance of one lump at each rock cluster, and on hilly maps as about `rareChance` x 6 extra lumps per 10,000 cells. `0.1` is common, `0.03` scarce |

**Other ways to change the geology**

- **A new ore deposit:** add an `HDS_MapFeatureDef` with `spawnType` `Ore`. Every such def is
  scattered on every sea-floor map.
- **A whole zone at once:** [Retuning a zone's rocks](#retuning-a-zones-rocks).

### An ore that wakes the Eyemother

Mining darksteel in the abyssal zone or deeper can wake the Eyemother, the deep-sea boss. Any
mineable can do the same with one extension on its `ThingDef`:

```xml
<modExtensions>
  <li Class="horizons.deepsea.Defs.EyemotherDisturbanceExtension">
    <disturbance>1</disturbance>
  </li>
</modExtensions>
```

| Field | Meaning |
|---|---|
| `disturbance` | points per mined cell, default 1. 20 points on one player colony in the abyssal zone or deeper wake her, once the cooldown in the mod settings has run out and she is not already on a map |

Only cells a colonist mines count. Darksteel carries `1`.

### Retuning a zone's rocks

This changes HDS itself, for every mod and every save. Patch the GenStepDef
`HDS_GenStep_Rocks_<Zone>` (`<Zone>` is `Sunlight`, `Twilight`, `Midnight`, `Abyssal` or `Hadal`). It
runs on every map of that zone.

---

# Map features and places

What a sea-floor map looks like beyond its zone: your gen steps, themed map types, landmarks, loot
and whole biomes of your own.

## Where a gen step may run

**What it does.** Explains how to make your `GenStepDef` run only on the maps it belongs on.

**Do not add a structure step to a `MapGeneratorDef`.** It would run on every map of that generator.

| Source | Runs when |
|---|---|
| `MapGeneratorDef.genSteps` | always |
| `TileMutatorDef.extraGenSteps` | the tile carries that mutator |
| `BiomeDef.extraGenSteps` | the map has that biome |
| `GenStepDef.linkWithSite` | the map is a site with that `SitePart` (quest content) |

All four work underwater.

**Steps for a named place on the globe**

1. Put your gen step in a `TileMutatorDef`.
2. Make a `LandmarkDef` that requires the mutator.
3. Whitelist the landmark ([Landmarks on the world map](#landmarks-on-the-world-map)).

```xml
<TileMutatorDef>
  <defName>AF_Mutator_SunkenRefinery</defName>
  <label>sunken refinery</label>
  <description>Shown in the world-map tile inspector.</description>
  <extraGenSteps>
    <li>AF_GenStep_SunkenRefinery</li>
  </extraGenSteps>
</TileMutatorDef>

<LandmarkDef>
  <defName>AF_Landmark_RefineryWreck</defName>
  <mutatorChances>
    <AF_Mutator_SunkenRefinery Required="True"/>
  </mutatorChances>
</LandmarkDef>
```

`workerClass` on the mutator is optional.

### Running a vanilla gen step on the sea floor

Many vanilla gen steps do nothing on a flooded map. Wrap them in
`horizons.deepsea.MapGen.GenStep_HDS_Vanilla`, which makes them work and adds these fields:

| Field | Type | Default | Meaning |
|---|---|---|---|
| `chance` | `float` | `1.0` | chance to run, stable per map seed |
| `minDepthMeters` / `maxDepthMeters` | `float` | unbounded | skipped outside this depth band. This is how ruins stay out of the hadal zone, where no material survives |
| `pressureRatedStuff` | `bool` | `false` | swaps any stuff that would break at this depth for the cheapest one that holds |

**Good to know**

- Vanilla's `AncientQuarry`, `AncientRuins` and `AbandonedColony*` mutators never reach the sea floor;
  do not use them as a hook.
- A `linkWithSite` step only runs on a site map, never on a plain dive. Vanilla's
  `GenStep_GravshipWreckage` crashes without a site part.

---

## Seabed shapes

**What it does.** Gives some maps of a zone their own look: an urchin barren, a kelp forest, a
trench, a wreck field.

A zone says how deep a map is. What it **looks** like is a vanilla `TileMutatorDef`. HDS only adds one
gate: a whitelist of mutators allowed on the sea floor, because vanilla ships many that make no sense
there.

**Steps**

1. Write the `GenStepDef` that changes the map.
2. Write a `TileMutatorDef` that runs it, with a chance and the zones it belongs to.
3. List the mutator in a mutator whitelist def of your own. It merges with HDS's.

```xml
<Defs>
  <GenStepDef>
    <defName>AF_GenStep_UrchinBarren</defName>
    <order>440</order>
    <genStep Class="horizons.deepsea.MapGen.GenStep_Underwater_SeabedVegetation">
      <keepFraction>0.2</keepFraction>
    </genStep>
  </GenStepDef>

  <TileMutatorDef>
    <defName>AF_Mutator_UrchinBarren</defName>
    <label>urchin barren</label>
    <description>Grazed down to bare rock.</description>
    <chanceOnNonLandmarkTile>0.12</chanceOnNonLandmarkTile>
    <biomeWhitelist>
      <li>HDS_Underwater_Sunlight</li>
    </biomeWhitelist>
    <extraGenSteps>
      <li>AF_GenStep_UrchinBarren</li>
    </extraGenSteps>
  </TileMutatorDef>
</Defs>
```

```xml
<HDS_OceanMutatorWhitelistDef>
  <defName>AF_OceanMutators</defName>
  <allowedMutators>
    <li>AF_Mutator_UrchinBarren</li>
  </allowedMutators>
</HDS_OceanMutatorWhitelistDef>
```

A mutator that a landmark requires (`Required="True"`) passes without a whitelist entry.

**Useful mutator fields**

| Want | Field |
|---|---|
| appears at random on plain tiles | `chanceOnNonLandmarkTile` |
| only in certain zones | `biomeWhitelist` / `biomeBlacklist` |
| runs your gen steps | `extraGenSteps` |
| suppresses a step HDS would run | `preventGenSteps` |
| more or fewer animals and plants | `animalDensityFactor`, `plantDensityFactor` |
| extra flora on top of the zone's | `additionalWildPlants` |
| named and visible on the world map | bind it to a `LandmarkDef` |

Binding to a landmark is worth it: the player sees an icon, a name and a tooltip on the globe before
deciding to dive.

**Gen steps you can reuse** (namespace `horizons.deepsea.MapGen`):

| GenStep | Fields |
|---|---|
| `GenStep_Underwater_SeabedVegetation` | `keepFraction` thins existing plants |
| `GenStep_Underwater_ScatterSeabedThings` | `thingDefs`, `prefixes`, `countPer10kCells`, `countFactorByDepthMeters` |
| `GenStep_Underwater_SealedVault` | see [Where loot belongs](#where-loot-belongs) |

The weighted tables (`thingDefs`, `loot`) are vanilla `List<ThingOption>`: one element per def, named
after the def, the weight as its text (`<AF_Debris>1.0</AF_Debris>`). A def from an optional mod
takes `MayRequire` on its own element.

---

## Landmarks on a map

**What it does.** Scatters a cluster of your things on some maps of a zone.

**Typical uses.** A sunken buoy, a wrecked probe, a cairn of old anchors.

**Steps**

1. Pick the zone.
2. Add `HDS_DeepLandmarkConfigExtension` to the zone's BiomeDef, from your gated folder.
3. List your things with their weights and cluster sizes.

```xml
<Operation Class="PatchOperationAddModExtension">
  <xpath>Defs/BiomeDef[defName="HDS_Underwater_Twilight"]</xpath>
  <value>
    <li Class="horizons.deepsea.Defs.HDS_DeepLandmarkConfigExtension">
      <spawnChance>0.15</spawnChance>
      <maxClustersPerMap>2</maxClustersPerMap>
      <landmarks>
        <li>
          <thingDefName>AF_SunkenBuoy</thingDefName>
          <minCount>2</minCount>
          <maxCount>5</maxCount>
        </li>
      </landmarks>
    </li>
  </value>
</Operation>
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `spawnChance` | `float` | `0.15` | chance per map that any cluster spawns |
| `maxClustersPerMap` | `int` | `1` | up to this many separate clusters |
| `landmarks` > `thingDefName` | `string` | *(required)* | a non-pawn ThingDef |
| `landmarks` > `weight` | `float` | `1.0` | relative chance of this entry |
| `landmarks` > `minCount` / `maxCount` | `int` | `1` / `1` | copies per cluster, within 5 cells of its centre |

**Good to know**

- Runs on ocean, lake and faction-base maps. River and crust maps get no zone landmarks.
- A cross-mod sub-biome without its own block uses its zone's list.
- Every cell must be standable, free and away from the abyss drop. A placed landmark reserves its
  area, so later steps do not build on it.
- Pawn races (animals, mechanoids) are skipped: spawning them this way would make a broken pawn.
- A name that does not exist is skipped silently, so DLC entries need no `MayRequire`.
- A weight of 0 or less disables the entry. A stuff-made thing gets its default stuff.

---

## Landmarks on the world map

**What it does.** Lets an Odyssey `LandmarkDef` appear on the sea-floor globe.

**Steps**

1. Gate your landmark on Odyssey (`MayRequire="Ludeon.RimWorld.Odyssey"` or an Odyssey load folder).
   Without Odyssey, vanilla generates no landmarks at all.
2. Whitelist it, or it never reaches the sea floor:

```xml
<HDS_OceanLandmarkWhitelistDef>
  <defName>AF_OceanLandmarks</defName>
  <allowedLandmarks>
    <li>AF_Landmark_HydrothermalField</li>
  </allowedLandmarks>
</HDS_OceanLandmarkWhitelistDef>
```

`allowedLandmarks` is a list of `LandmarkDef` defNames; a typo is silently ignored.

To keep a landmark to certain depth zones, add `zoneLimits` to the same def. Without an entry a
landmark may appear in every zone; several entries for one landmark add up. Crust tiles have no
zone and ignore it.

```xml
<HDS_OceanLandmarkWhitelistDef>
  <defName>AF_OceanLandmarks</defName>
  <allowedLandmarks>
    <li>AF_Landmark_HydrothermalField</li>
  </allowedLandmarks>
  <zoneLimits>
    <li>
      <landmark>AF_Landmark_HydrothermalField</landmark>
      <minZone>Twilight</minZone>
      <maxZone>Abyssal</maxZone>
    </li>
  </zoneLimits>
</HDS_OceanLandmarkWhitelistDef>
```

Zones are `Sunlight`, `Twilight`, `Midnight`, `Abyssal`, `Hadal`. HDS limits its own landmarks and
the vanilla structure landmarks to where the real thing is found (vents and volcanoes Twilight to
Abyssal, human structures Sunlight to Twilight).

### A map feature for certain zones, without a landmark

**What it does.** Places a `TileMutatorDef` on random sea-floor tiles of the zones you name. Works
with and without Odyssey.

**Typical uses.** A sponge garden in the twilight zone, a brine pool in the abyssal zone.

**Steps**

1. Write a `TileMutatorDef` whose `extraGenSteps` build the feature.
2. Add `HDS_ZoneMutatorExtension` with the zones and a chance per tile.

```xml
<TileMutatorDef>
  <defName>AF_Mutator_SpongeGarden</defName>
  <label>sponge garden</label>
  <description>Glass sponges cover the sea floor here.</description>
  <extraGenSteps>
    <li>AF_GenStep_SpongePatches</li>
  </extraGenSteps>
  <modExtensions>
    <li Class="horizons.deepsea.Defs.HDS_ZoneMutatorExtension" MayRequire="horizons.deepsea">
      <zones>
        <li>HDS_Underwater_Twilight</li>
      </zones>
      <chancePerTile>0.1</chancePerTile>
    </li>
  </modExtensions>
</TileMutatorDef>
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `zones` | `List<BiomeDef>` | empty | the zone biomes. A cross-mod sub-biome counts as its zone |
| `chancePerTile` | `float` | `0` | chance per eligible tile. `0` or no zones = never placed |

**Good to know**

- A tile gets at most one HDS-placed mutator, and never one that already has a landmark. Your own
  mutators do not block each other.
- Only worlds generated after your mod is added get it.
- Leave vanilla's `chanceOnNonLandmarkTile` at `0`: vanilla rolls it before the zones exist.
- Gen steps you can reuse for the feature: `horizons.deepsea.MapGen.GenStep_HDS_FloraPatches`
  (`countPer10kCellsRange`, `minSpacing`, `densityByDistance`, `floraToScatter`, `minDepthMeters`,
  `maxDepthMeters`, `seedPart`) for plants, `GenStep_Underwater_RockClusters` with
  `zoneFeatureClusters` `false` and your own `seedPart` for rock.

---

## Where loot belongs

**What it does.** Places openable loot inside a small sealed vault instead of on the open sea floor.

**The rule:** an openable container (sealed crate, safe, supply pallet) spawns **inside a sealed, dry
room, never on the seabed**. The sea floor is reachable the moment the map exists, so loot lying on
it would be free. Broken scenery - rusted crates, pipes, slag - stays outside.

`GenStep_Underwater_SealedVault` builds a small pressure vault on flat sea floor: walls, roof, one
blast door and the loot inside, kept dry and breathable. Hacking the door open lets the sea in.

**Steps**

1. Write a `GenStepDef` with the vault step and your loot table.
2. Run it from a mutator, a biome or a site (see [Where a gen step may run](#where-a-gen-step-may-run)).

```xml
<GenStepDef>
  <defName>AF_GenStep_MyVault</defName>
  <order>966</order>
  <genStep Class="horizons.deepsea.MapGen.GenStep_Underwater_SealedVault">
    <minDepthMeters>2500</minDepthMeters>
    <loot>
      <AncientSafe MayRequire="Ludeon.RimWorld.Odyssey">1.0</AncientSafe>
      <AF_SealedLocker>0.5</AF_SealedLocker>
    </loot>
  </genStep>
</GenStepDef>
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `loot` | `List<ThingOption>` | empty | `<DefName>weight</DefName>` per entry. Empty skips the step |
| `countPer10kCells` | `float` | `0.35` | vaults per 10 000 cells |
| `countFactorByDepthMeters` | `SimpleCurve` | none | multiplier over depth in metres |
| `maxPerMap` | `int` | `2` | hard cap |
| `interiorSize` | `IntRange` | `3~5` | inner edge length. Keep it at 6 or under so the roof holds |
| `lootCellFraction` | `float` | `0.45` | share of inner cells with loot |
| `minDepthMeters` / `maxDepthMeters` | `float` | unbounded | depth band |
| `wallDefName` / `doorDefName` / `floorDefName` | `string` | `HDS_AncientVaultWall` / `HDS_AncientVaultDoor` / `AncientConcrete` | your own shell |

If no free, flat spot is found after 60 tries the step places nothing; it never forces a vault.

---

## Your own biome

**What it does.** Lets a biome of yours appear on the sea floor, under its own coast.

### Claiming sea-floor tiles

**Steps**

1. Add `BiomeUnderwaterExtension` to your biome.
2. List the zones it may claim.

```xml
<li Class="horizons.deepsea.Defs.BiomeUnderwaterExtension">
  <zones>
    <li>Twilight</li>
    <li>Midnight</li>
  </zones>
</li>
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `zones` | `List<OceanZone>` | *(none)* | `Sunlight`, `Twilight`, `Midnight`, `Abyssal`, `Hadal`. Depth, hazards and light follow the **first** entry. Empty = never placed, but the rest of the extension still applies |
| `weight` | `float` | `1.0` | an on/off switch: `0` or less opts out, any positive value is the same |

Without the extension, a map of your biome behaves like the sunlight zone: wrong pressure, light and
generation.

**Where it appears.** Under its own surface tiles. For each ocean tile HDS looks at the surface tile
above; if that tile's biome names the zone, your biome is written below. So a reef coast has your reef
beneath it, and the open ocean does not. Your `BiomeWorker` still decides where the surface biome goes;
HDS never calls it for an ocean tile.

A biome that should exist **only** under water, with no surface tiles, cannot be placed yet. Open an
issue rather than working around it.

### Adopting a surface biome

A land biome's `wildAnimals` are full of things that cannot breathe underwater. HDS drops every
animal without `HDS_SafeUnderwaterToMeters` from an adopted biome automatically. When that is not enough,
the extension takes lists - a whitelist **or** a blacklist per channel, never both:

| Field | Type | Meaning |
|---|---|---|
| `animalWhitelist` / `animalBlacklist` | `List<PawnKindDef>` | which of the biome's animals stay |
| `plantWhitelist` / `plantBlacklist` | `List<ThingDef>` | the same for plants. Plants get no automatic filter |
| `waterTerrainReplacement` | `TerrainDef` | what replaces surface water the biome would place |
| `allowSuffocatingAnimals` | `bool` | `true` turns the automatic animal filter off |

The two adopted Wayward Biomes biomes are complete examples: `Mods/ZWBLotusWilds/Patches/`.

---

# Buildings

How water treats what the player builds: power, pressure, corrosion, flooding and dry storage.

## Buildings outdoors

**What it does.** Controls how water treats a building standing on the open sea floor.

**Every building may be built on the sea floor.** HDS never refuses placement. Water punishes
afterwards: flooding, corrosion, pressure, and generators that produce nothing.

**Typical uses**

- A tidal generator that should keep running on the sea floor.
- A machine that must never deform under pressure.
- A bulkhead door that stays watertight even while open.

**Steps**

1. Add `BuildingResistWaterExtension` to the building. Its mere presence already means "allowed
   outdoors" and "immune to water damage".
2. Set only the fields you want to change.

```xml
<ThingDef ParentName="BuildingBase">
  <defName>AF_TidalGenerator</defName>
  <modExtensions>
    <li Class="horizons.deepsea.Defs.BuildingResistWaterExtension" MayRequire="horizons.deepsea" />
  </modExtensions>
</ThingDef>
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `allowOutdoors` | `bool` | `true` | keeps a solar, wind or water generator producing underwater |
| `immuneToWaterDamage` | `bool` | `true` | never takes water damage or shorts out, even wooden. Not pressure |
| `immuneToPressure` | `bool` | `false` | never deforms at any depth. For vital machinery, not for walls - a wall should earn its depth through its material |
| `immuneToShortCircuit` | `bool` | `false` | never arcs, still corrodes. Only useful with `immuneToWaterDamage` `false` |
| `sealedDoor` | `bool` | `false` | doors only: a bulkhead that blocks water even while open |

**What happens to power underwater**

| Building | Underwater |
|---|---|
| Wind turbine (anything deriving from `CompPowerPlantWind`) | produces nothing, the inspect pane says why. `allowOutdoors` brings it back |
| Watermill (`CompPowerPlantWater`) | runs at full power when its wheel cells are flooded |
| Solar panel | works as vanilla: little light, little power |
| Charged batteries, cables, other generators | short out in water |
| Consumers (lamps, benches) | never short; they only take pressure and corrosion |

**Another mod's building:** [Another mod's building](#another-mods-building).

**A building without stuff or a priced material** is rated like a weak default material and deforms
from the twilight zone on. To rate it like a stuff instead, add `PressureMaterialExtension`:

```xml
<li Class="horizons.deepsea.Defs.PressureMaterialExtension">
  <ratedAs>Plasteel</ratedAs>
</li>
```

`ratedAs` is a typed stuff `ThingDef`. A building with real stuff is still rated by that stuff. HDS
uses this for the auto charge turret and the IED in `Patches/HDS_Patch_DefensePressureRating.xml`.

**Good to know**

- There is no "ban underwater" switch. If your building should be useless underwater, make it useless
  (like the wind turbine), not unbuildable.
- A dead power net shorts nothing.

---

## Storage that keeps its contents dry

**What it does.** Items stored in your building do not rot or deteriorate faster underwater.

**Typical uses.** A sealed crate, a deep-storage unit, a waterproof locker.

```xml
<ThingDef ParentName="BuildingBase">
  <defName>AF_SealedCrate</defName>
  <modExtensions>
    <li Class="horizons.deepsea.Defs.PreserveContentsUnderwaterExtension" MayRequire="horizons.deepsea" />
  </modExtensions>
</ThingDef>
```

**Good to know**

- The building must be the cell's **edifice** (shelves and deep-storage units are).
- Only HDS's extra decay is switched off. Vanilla decay still applies, and the building itself still
  floods and corrodes.
- Items held inside a building (not spawned on the map) never took underwater decay anyway.

---

## Watertight walls and materials

**What it does.** Decides whether a wall keeps the ocean out. An undamaged wall of the wrong material
still floods, and the bilge pump reports `wall not watertight`.

HDS keeps no material list. It uses the data Odyssey uses for vacuum, plus one addition: **stone
holds water**. It asks, in order:

1. `watertight` on the **building**, if you set it.
2. `watertight` on the **stuff**, if you set it.
3. Vanilla: `building.isAirtight` on the def, then `stuffProps.isAirtight` on the material, then
   whether the material is in the `Stony` stuff category. `alwaysExchangeVacuum` always leaks.

In unmodded RimWorld the watertight materials are steel, plasteel, silver, gold, uranium,
bioferrite, every stone block, jade and obsidian. Wood, cloth, leather and wool leak. A def that
says nothing about airtightness counts as watertight. A modded stone in the `Stony` category holds
without any extension; how deep a stone wall survives is the pressure rule's business
([Buildings outdoors](#buildings-outdoors)).

**A material of your own** - the extension goes on the item def, not inside `<stuffProps>`:

```xml
<ThingDef ParentName="ResourceBase">
  <defName>AF_AbyssalAlloy</defName>
  <modExtensions>
    <li Class="horizons.deepsea.Defs.WatertightExtension" MayRequire="horizons.deepsea">
      <watertight>true</watertight>
    </li>
  </modExtensions>
</ThingDef>
```

**A wall that is watertight whatever it is built from** - the same extension on the wall def:

```xml
<ThingDef ParentName="Wall">
  <defName>AF_PressureHull</defName>
  <modExtensions>
    <li Class="horizons.deepsea.Defs.WatertightExtension" MayRequire="horizons.deepsea">
      <watertight>true</watertight>
    </li>
  </modExtensions>
</ThingDef>
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `watertight` | `bool?` | unset | `true` holds water, `false` leaks, unset asks vanilla |

**Good to know**

- Leaving the field out is not `false`. Out means "ask vanilla", `false` means "leaks".
- Use `false` to make a decorative partition leak on purpose, or to exclude one material from a
  watertight category.
- The player is told automatically: an info card row, a hint in the material picker, a warning while
  placing and a line in the inspect pane.
- Doors follow the same rule and must also be shut. `sealedDoor` ([Buildings outdoors](#buildings-outdoors))
  is the stronger promise: watertight even while open.
- Natural rock walls are unrelated to stone blocks as a material.

---

## Another mod's building

Use `PatchOperationAddModExtension` inside a sequence, from your gated folder. A patch for another
mod needs that mod **and** HDS, and `MayRequire` does nothing on an `<Operation>`, so it sits on each
`<li>` of the sequence. Write the **full class name** in `Class="..."`, as on your own def:

```xml
<Patch>
  <Operation Class="PatchOperationSequence">
    <operations>
      <li Class="PatchOperationAddModExtension" MayRequire="orbital.habtech">
        <xpath>Defs/ThingDef[defName="HT_ObservationBuoy"]</xpath>
        <value>
          <li Class="horizons.deepsea.Defs.BuildingResistWaterExtension" />
        </value>
      </li>
    </operations>
  </Operation>
</Patch>
```

HDS's own `Patches/HDS_Patch_WaterproofConduit.xml` does this for vanilla's waterproof conduit and is
a complete file to copy. It works the same for every extension in this chapter.

---

# Weapons and abilities

What may be fired or cast underwater.

## Weapons

**What it does.** Allows a weapon to be used underwater. Weapons are **blocked underwater unless
allowed**.

**Option 1: on the weapon itself** (wins over every list):

```xml
<ThingDef ParentName="BaseHumanMakeableGun">
  <defName>AF_HarpoonGun</defName>
  <modExtensions>
    <li Class="horizons.deepsea.Defs.WeaponAllowedUnderwaterExtension" MayRequire="horizons.deepsea">
      <isAllowedUnderwater>true</isAllowedUnderwater>
    </li>
  </modExtensions>
</ThingDef>
```

Set `false` to ban a weapon even when a list allows it.

**Option 2: a list of your own** (merges with HDS's). Note the type name:
`HDS_BasicAllowedWeaponsDef`, not `HDS_AllowedWeaponsDef`.

```xml
<HDS_BasicAllowedWeaponsDef>
  <defName>AF_UnderwaterWeapons</defName>
  <allowedWeapons>
    <li>AF_HarpoonGun</li>
    <li>AF_UnderwaterBlade</li>
  </allowedWeapons>
</HDS_BasicAllowedWeaponsDef>
```

**Good to know**

- Both options also feed the pool that arriving NPCs are **re-armed** from. List your weapon and
  traders and raiders start carrying it.
- An unlisted melee weapon may be used underwater, but it is never handed to anyone.
- Weapons fired by mechanoids are allowed without a list; only an explicit `false` bans them.
- Every kind of verb obeys the list: guns, beams, grenades, flamethrowers, turrets. A banned weapon is
  never selected, so it does not misfire silently.
- `HDS_UnderwaterRaidDef.allowedWeapons` decides what raiders **spawn holding**, not what may be fired.
- The full list at runtime, after every list and extension has been applied:
  `HorizonsDeepseaApi.AllowedUnderwaterWeapons()` ([C# API](#c-api)).

---

## Abilities and targeters

**What it does.** Decides whether an ability or a one-use targeter works underwater.

**Most content needs nothing.** An ability is greyed out underwater ("Cannot function underwater.")
only when:

1. its verb is not `useableInVacuum` or not `useableInPocketMaps` (orbital strikes, flashstorm, pod
   calls - anything that reaches down from the sky), or
2. its comps cause a weather or world condition that cannot happen down there, such as a rain-calling
   psycast ([Weather](#weather), [World conditions](#world-conditions)).

**To override either rule**, in both directions:

```xml
<AbilityDef>
  <defName>AF_PressureBurst</defName>
  <modExtensions>
    <li Class="horizons.deepsea.Defs.VerbAllowedUnderwaterExtension" MayRequire="horizons.deepsea">
      <isAllowedUnderwater>true</isAllowedUnderwater>
    </li>
  </modExtensions>
</AbilityDef>
```

`true` keeps a sky ability working underwater, `false` bans one neither rule catches. Put it on the
`AbilityDef` for abilities and on the apparel `ThingDef` for worn targeters.

**Good to know**

- Vanilla's `CallDropPods` is handed back this way, because drop pods do arrive underwater.
- The block also applies to AI casters, not just the button.
- The same rules apply in the crust caves below the sea floor.
- Rule 2 only sees `WeatherDef` / `GameConditionDef` fields directly on the comp's properties. A
  weather hidden deeper (nested, on the verb, looked up in code) is invisible - use `false` then.

---

# Factions and raids

Who lives on the sea floor and who attacks it. What their pawns wear is
[Dive gear sets for NPCs](#dive-gear-sets-for-npcs).

## Settle a faction on the sea floor

**What it does.** Gives your faction bases on the sea floor.

**This is pure vanilla.** HDS ships no def for it. A `FactionDef` that whitelists the ocean layer gets
bases down there.

**Steps**

1. Add `HDS_Layer_Ocean` to `layerWhitelist`. Add `Surface` too if the faction should also live on land.
2. Make sure `settlementGenerationWeight` is above 0.
3. Give it a leader that can be generated.

```xml
<FactionDef>
  <defName>AF_ReaverFaction</defName>
  <layerWhitelist>
    <li>HDS_Layer_Ocean</li>
  </layerWhitelist>
  <settlementGenerationWeight>1</settlementGenerationWeight>
  <requiredCountAtGameStart>1</requiredCountAtGameStart>
  <fixedLeaderKinds>
    <li>AF_ReaverCaptain</li>
  </fixedLeaderKinds>
</FactionDef>
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `layerWhitelist` | `List<PlanetLayerDef>` | empty | layers the faction may live on. `HDS_Layer_Ocean` alone = sea floor only |
| `settlementGenerationWeight` | `float` | `0` | must be above 0; bases are drawn by it |
| `requiredCountAtGameStart` | `int` | `0` | instances a new world starts with |

For a faction you do not own: [Another mod's faction](#another-mods-faction).

**Good to know**

- **The whitelist is mandatory** for the sea floor. A faction without one never gets there - and no
  faction ends up down there by accident.
- **Never set `settlementGenerationWeight` to 0** to keep a faction off land. Leave `Surface` out of the
  whitelist instead; `0` means no bases anywhere.
- A faction on both layers exists once; the sea floor just hands it extra bases.
- You do not choose how many bases or how deep. Bases favour the shallows automatically; the ocean has
  `15~20` per 100k tiles, shared by every faction allowed there.
- **No leader = broken comms and quests.** The leader comes from a `factionLeader` kind in
  `pawnGroupMakers` or from `fixedLeaderKinds`.
- The base map is generated for you. What your pawns wear is [Dive gear sets](#dive-gear-sets-for-npcs).
- **A `Trader` group needs at least one `<carriers>` entry** (`<Muffalo>1</Muffalo>` is fine). HDS
  strips the animals and hands their packs to the submarine. Without carriers the faction never sends
  a submarine trader.
- Submarine visits follow vanilla's arrival rules (`arrivalLayerWhitelist` and friends). Without
  `HDS_Layer_Ocean` there, the faction never visits the sea floor.

### Another mod's faction

Add the same `layerWhitelist` by `PatchOperationAdd`, inside a sequence
([Patching content you do not own](#patching-content-you-do-not-own)), with `Surface` in it if the
faction should also keep living on land.

---

## Underwater raids

**What it does.** Lets your faction raid underwater colonies, arriving with dive gear.

**Steps**

1. Give the faction ocean access ([Settle a faction](#settle-a-faction-on-the-sea-floor)) and a
   `Combat` entry in `pawnGroupMakers`.
2. Add your faction to HDS's raid list, from a patch in your gated folder. **Only the first loaded
   `HDS_UnderwaterRaidDef` is read**, so do not ship your own - add to `HDS_UnderwaterRaid_Default`:

```xml
<Operation Class="PatchOperationAdd">
  <xpath>Defs/HDS_UnderwaterRaidDef[defName="HDS_UnderwaterRaid_Default"]/factions</xpath>
  <value>
    <li>
      <factionDef>AF_ReaverFaction</factionDef>
      <weight>1.0</weight>
      <minPawns>3</minPawns>
      <maxPawns>18</maxPawns>
    </li>
  </value>
</Operation>
```

3. To let raiders spawn with your weapon, add it to `allowedWeapons` the same way.

| Field | Type | Default | Meaning |
|---|---|---|---|
| `factions` > `factionDef` | `FactionDef` | *(required)* | typed. A faction from another mod needs `MayRequire` on its `<li>` |
| `factions` > `weight` | `float` | `1.0` | relative chance |
| `factions` > `minPawns` | `int` | `2` | **floor** on raider count |
| `factions` > `maxPawns` | `int` | `6` | **safety cap**. Set it well above the expected size |
| `allowedWeapons` | `List<ThingDef>` | empty | what raiders spawn holding. Typed |
| `arrivalMode` | `PawnsArrivalModeDef` | *(unset)* | typed. HDS ships `HDS_UnderwaterDrop` |

**Good to know**

- **Group size comes from threat points** and your `pawnGroupMakers`, like a vanilla raid, not from
  `minPawns..maxPawns`. Tune the group makers: cheap kinds make big boarding parties.
- Without a `Combat` group maker the raid does not fire (vanilla logs why).
- Pawns already sealed keep their gear; everyone else gets a [dive gear set](#dive-gear-sets-for-npcs),
  rolled per pawn.
- Underneath it is a vanilla enemy raid. HDS only picks faction and arrival, dresses the raiders and
  sends its own letter. No raid loot is generated.

---

# Incidents, events and weather

What may happen on the sea floor: incidents, skyfallers, events of your own, weather, world
conditions and rituals.

## Let an incident fire underwater

**What it does.** Allows an incident to happen on an underwater colony.

Underwater maps are player homes, so most `Map_PlayerHome` incidents reach them. These categories are
**blocked unless allowed**: `ThreatBig`, `ThreatSmall`, `Misc`, `OrbitalVisitor`, `FactionArrival`.

**Your own incident - use vanilla's layer whitelist**, no HDS def needed:

```xml
<IncidentDef>
  <defName>AF_SubmarineAssault</defName>
  <category>ThreatBig</category>
  <layerWhitelist>
    <li>HDS_Layer_Ocean</li>
  </layerWhitelist>
</IncidentDef>
```

**Someone else's incident, or with a depth limit - use `HDS_AllowedIncidentsDef`.** An entry is a bare
defName, or the long form with a depth gate:

```xml
<HDS_AllowedIncidentsDef>
  <defName>AF_UnderwaterIncidents</defName>
  <allowedIncidents>
    <li>AF_PlanktonBloom</li>
    <li>
      <incident>ResourcePodCrash</incident>
      <maxDepthMeters>600</maxDepthMeters>
      <chanceAtMaxDepth>0.25</chanceAtMaxDepth>
      <liftBiomeRestriction>true</liftBiomeRestriction>
    </li>
  </allowedIncidents>
</HDS_AllowedIncidentsDef>
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `incident` | `string` | *(required)* | IncidentDef defName |
| `maxDepthMeters` | `float` | `-1` (no limit) | never fires deeper. `600` = sunlight and twilight only |
| `chanceAtZeroDepth` / `chanceAtMaxDepth` | `float` | `1.0` / `1.0` | linear falloff of the chance with depth |
| `liftBiomeRestriction` | `bool` | `false` | adds every HDS zone to the incident's `allowedBiomes`. Needed for incidents that restrict themselves by biome (`BioluminescentSpores`, `HerdMigration`) |
| `filteredCategories` | `List<string>` | *(shipped set)* | which categories are gated at all. Merged across mods |
| `target` | `OceanFloor` / `Bedrock` | `OceanFloor` | `Bedrock` makes the def the list for the crust caves instead. The two never mix |

**Good to know**

- `layerWhitelist` beats the list, and no depth gate applies to it.
- Entries are strings: a typo is ignored without a log line, but naming a mod the player lacks is safe.
- An incident that arrives as a skyfaller also needs its [skyfaller allowed](#skyfallers), or the
  letter comes and nothing lands.
- `HerdMigration` underwater only picks races with `<herdAnimal>true</herdAnimal>`. Flag your fish to
  let it migrate in schools.
- Never gated: `GiveQuest`, `Special`, `ShipChunkDrop`, `DeepDrillInfestation`, `AllyAssistance`,
  diseases, and Anomaly assaults without a category.
- `OrbitalVisitor` has nothing allowed, so it is blocked outright unless you list yours.
- What HDS allows, with reasons per entry: `Defs/Whitelists/HDS_Whitelist_Incidents.xml`.

### An eruption for your own volcano (Odyssey)

Put `HDS_Mutator_UnderwaterVolcano` on your landmark (`Required="True"`) for the cone, crater and
vents. For an eruption of your own, use the worker with `HDS_VolcanicEruptionExtension`; it fires only
where a `ventDef` stands on one of `volcanicTerrains`:

```xml
<IncidentDef>
  <defName>AF_SmokerBurst</defName>
  <category>ThreatSmall</category>
  <targetTags><li>Map_PlayerHome</li></targetTags>
  <workerClass>horizons.deepsea.Events.IncidentWorker_VolcanicEruption</workerClass>
  <modExtensions>
    <li Class="horizons.deepsea.Defs.HDS_VolcanicEruptionExtension" MayRequire="horizons.deepsea">
      <ventDef>HDS_HydrothermalVent</ventDef>
      <volcanicTerrains><li>CooledLava</li></volcanicTerrains>
      <magnitudeFactor>1.2</magnitudeFactor>
    </li>
  </modExtensions>
</IncidentDef>
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `ventDef` | `ThingDef` | *(required)* | the vent that marks the volcano and that new ones are made of |
| `volcanicTerrains` | `List<TerrainDef>` | empty | ground a vent must stand on to count, and where new ones open |
| `newVentCountRange` | `IntRange` | `1~2` | vents opened per eruption |
| `ventSearchRadius` | `int` | `8` | how far from an existing vent a new one may open |
| `minVentSpacing` | `int` | `3` | free cells between vents, on top of the vent width |
| `magnitudeFactor` | `float` | `1.4` | times the seabed tremor's depth magnitude, capped at 1 |

Add an `HDS_ResourceEventExtension` to throw out items around the new vents, and list the incident in
an `HDS_AllowedIncidentsDef`.

---

## Skyfallers

**What it does.** Lets your skyfaller land underwater. All skyfallers are blocked except drop pods.

```xml
<HDS_SkyfallerWhitelistDef>
  <defName>AF_AllowedSkyfallers</defName>
  <allowedSkyfallers>
    <li>AF_TorpedoIncoming</li>
  </allowedSkyfallers>
</HDS_SkyfallerWhitelistDef>
```

`allowedSkyfallers` is a list of skyfaller ThingDef defNames.

---

## Your own ambient event

**What it does.** Adds a sea-floor event: a mood boost, a condition, a spawn or a resource drop, with
an optional bad variant.

**Typical uses.** A plankton surge (mood), a whale passing overhead, a mineral upwelling, a swarm of
hungry eels.

**Steps**

1. Write an `HDS_UnderwaterEventDef` with the tuning.
2. Write a normal `IncidentDef` with an HDS worker class.
3. Link the two with `HDS_EventLinkExtension`.
4. Allow the incident underwater ([Let an incident fire underwater](#let-an-incident-fire-underwater));
   `Misc` is a gated category.

```xml
<Defs>
  <HDS_UnderwaterEventDef>
    <defName>AF_Event_PlanktonSurge</defName>
    <thought>AF_Thought_PlanktonSurge</thought>
    <negativeChance>0.25</negativeChance>
    <negativeThought>AF_Thought_PlanktonSurge_Choking</negativeThought>
    <negativeLetterLabel>Choking bloom</negativeLetterLabel>
    <negativeLetterText>The bloom is so dense it clogs intakes and visors.</negativeLetterText>
    <negativeLetterDef>NegativeEvent</negativeLetterDef>
  </HDS_UnderwaterEventDef>

  <IncidentDef>
    <defName>AF_Incident_PlanktonSurge</defName>
    <label>plankton surge</label>
    <category>Misc</category>
    <baseChance>0.8</baseChance>
    <targetTags>
      <li>Map_PlayerHome</li>
    </targetTags>
    <workerClass>horizons.deepsea.Events.IncidentWorker_UnderwaterMood</workerClass>
    <letterLabel>Plankton surge</letterLabel>
    <letterText>A dense cloud of plankton drifts across the seabed.</letterText>
    <letterDef>PositiveEvent</letterDef>
    <modExtensions>
      <li Class="horizons.deepsea.Defs.HDS_EventLinkExtension" MayRequire="horizons.deepsea">
        <eventDef>AF_Event_PlanktonSurge</eventDef>
      </li>
    </modExtensions>
  </IncidentDef>
</Defs>
```

**Pick a worker** (namespace `horizons.deepsea.Events`):

| Worker | Use for | Also needs |
|---|---|---|
| `IncidentWorker_UnderwaterMood` | mood or letter only | - |
| `IncidentWorker_UnderwaterCondition` | starts a `GameCondition` | `<gameCondition>` and `<durationDays>` on the IncidentDef |
| `IncidentWorker_UnderwaterSpawn` | spawns pawns | `HDS_SpawnEventExtension` |
| `IncidentWorker_MineralUpwelling` | scatters resources | `HDS_ResourceEventExtension` |
| `IncidentWorker_AncientWreckDebris` | drops ship chunks, optionally resource piles | optional `HDS_ResourceEventExtension` |
| `IncidentWorker_GiantShadowPassing` | the passing-shadow set piece | - |

Every worker refuses non-underwater maps, also when fired directly from dev tools or a quest.

**`HDS_UnderwaterEventDef` fields** (all optional)

| Field | Type | Default | Meaning |
|---|---|---|---|
| `thought` | `ThoughtDef` | none | typed |
| `applyMinDepth` | `bool` | `false` | switches `minDepthMeters` on; without it the minimum is ignored |
| `minDepthMeters` / `maxDepthMeters` | `float` | `0` / no limit | depth band. `maxDepthMeters` always applies, `minDepthMeters` only with `applyMinDepth` |
| `commonalityByDepth` | `SimpleCurve` | none | weight over depth, instead of the min/max pair |
| `negativeChance` | `float` | `0` | chance of the bad variant |
| `negativeThought` | `ThoughtDef` | none | typed |
| `negativeLetterLabel` / `negativeLetterText` | `string` | empty | the bad variant's letter |
| `negativeLetterDef` | `LetterDef` | none | typed |
| `sound` / `negativeSound` | `SoundDef` | none | typed. One-shot when the event fires (mood, condition and tremor workers) |

**Extension fields**

| Extension | Fields |
|---|---|
| `HDS_EventLinkExtension` | `eventDef` - typed `HDS_UnderwaterEventDef` |
| `HDS_SpawnEventExtension` | `pawnKindDefs` `List<PawnKindDef>`, `minCount` (3), `maxCount` (8), `manhunter`, `useBiomePredators`, `useBiomeNonPredators`, `allowEmptyPool` |
| `HDS_ResourceEventExtension` | `thingDefs`, `sourceDefs` (empty = anywhere), `sourceRadius` (6), `minCount` (2), `maxCount` (5), `minStack` (10), `maxStack` (40), `maxDepthMeters` (wreck debris only). With `sourceDefs` the event only fires near one of them |

`useBiomePredators` / `useBiomeNonPredators` draw from the zone's `wildAnimals`, split by
`race.predator` ([Spawning an animal in a zone](#spawning-an-animal-in-a-zone)).

### Sounds that may be missing or should fall silent

- **A clip that may not exist:** use the grain
  `<li Class="horizons.deepsea.Defs.AudioGrain_HDS_OptionalClip"><clipPath>...</clipPath></li>`. It plays
  the clip if the file exists and a short silence (`silenceRange`) if not, without a red error.
- **A sound that should go quiet during HDS's deep-sea silence event:** map
  `<inParam Class="horizons.deepsea.Defs.SoundParamSource_HDS_OceanSilence" />` onto
  `SoundParamTarget_Volume`. It is 1 normally and fades to 0 while the silence runs.

---

## Weather

**What it does.** Lets your weather happen underwater, makes it get picked, and makes it visible.

Underwater weather needs up to three things:

| Step | What | Without it |
|---|---|---|
| 1. Allow | `HDS_WeatherWhitelistDef` | your weather is swapped for the default the moment it starts |
| 2. Make it occur | `HDS_WeatherEffectExtension` with `commonalityByDepth` | it is allowed but never picked |
| 3. Make it visible | an `<overlay>` block in the same extension | it runs but draws nothing |

### Step 1: allow it

```xml
<HDS_WeatherWhitelistDef>
  <defName>AF_AllowedWeather</defName>
  <target>OceanFloor</target>
  <allowedWeathers>
    <li>AF_BlackSmokerPlume</li>
  </allowedWeathers>
</HDS_WeatherWhitelistDef>
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `target` | `enum` | `OceanFloor` | `OceanFloor` for underwater maps, `Bedrock` for the crust caves |
| `allowedWeathers` | `List<string>` | empty | `WeatherDef` defNames |
| `fallbackWeather` | `string` | none | **leave it out**: only the first one per target counts, and HDS already sets it |

Your list adds to HDS's. Every weather change goes through this gate, including incidents forcing a
storm and other mods calling vanilla directly. `Clear` is not on the list.

### Step 2: make it occur

Underwater maps ignore `BiomeDef.baseWeatherCommonalities`. A weather gets picked only through this
extension on the `WeatherDef`:

```xml
<WeatherDef>
  <defName>AF_BlackSmokerPlume</defName>
  <repeatable>true</repeatable>
  <favorability>Bad</favorability>
  <windSpeedFactor>0</windSpeedFactor>
  <modExtensions>
    <li Class="horizons.deepsea.Defs.HDS_WeatherEffectExtension" MayRequire="horizons.deepsea">
      <temperatureTarget>60</temperatureTarget>
      <commonalityByDepth>
        <points>
          <li>(0, 0.0)</li>
          <li>(2000, 0.2)</li>
          <li>(11000, 0.6)</li>
        </points>
      </commonalityByDepth>
    </li>
  </modExtensions>
</WeatherDef>
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `commonalityByDepth` | `SimpleCurve` | none | chance weight over depth in metres. No curve = never picked |
| `temperatureTarget` | `float?` | none | water temperature the map drifts toward |
| `oxygenSupplyFactor` | `float` | `1` | multiplies sealed-room life support. `0.15` starves a base |
| `killsMarineLife` | `bool` | `false` | aquatic animals suffocate, flooded plants die off |
| `plantDeathChancePerCheck` | `float` | `0.08` | with `killsMarineLife`: chance per plant every 2500 ticks. Plants in an air pocket or rated for the depth are spared |
| `currentStrength` | `float` | `0.25` | how much the water sways the plants. `0` holds the map still |

All of these fade in and out with the weather, like vanilla weather does.

### Step 3: make it visible

`overlayClasses` does nothing underwater. Add an `<overlay>` block to the same extension:

```xml
<overlay>
  <materialPath>Weather/FogOverlayWorld</materialPath>
  <color>(0.62, 0.76, 0.90)</color>
  <opacity>0.30</opacity>
  <panDirection>(1, 0.12)</panDirection>
  <panSpeed>0.0016</panSpeed>
</overlay>
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `materialPath` | `string` | none | material path. None = nothing drawn |
| `color` | `Color` | white | tint; alpha comes from `opacity` |
| `opacity` | `float` | `0.5` | alpha at full strength |
| `panDirection` / `panSpeed` | `Vector2` / `float` | `(0,-1)` / `0.001` | drift of the first layer |
| `panDirection2` / `panSpeed2` | `Vector2` / `float` | `(0,-1)` / `0.0008` | drift of the second layer, if the material has one |

Useful vanilla materials: `Weather/SnowOverlayWorld`, `Weather/FogOverlayWorld` (two layers),
`Weather/RainOverlayWorld`. A sideways direction reads as a current, a near-vertical one as something
falling.

**Good to know**

- Do not force weather with `GameCondition.ForcedWeather()`: it blocks every other weather as long as it
  runs. Give your weather a curve and let it compete.
- An incident whose condition carries a weather needs that weather allowed too, or it is swapped out
  at once.
- Crust maps render vanilla weather normally.
- An ability that causes a weather not on this list is greyed out underwater
  ([Abilities](#abilities-and-targeters)).

---

## World conditions

**What it does.** Limits a world condition (eclipse, solar flare, your own) by depth.

**By default every condition reaches the sea floor.** You only declare something to stop it.

| You want | Do |
|---|---|
| block it at every depth | add `HDS_Layer_Ocean` to the `GameConditionDef`'s vanilla `layerBlacklist` |
| block it only below a depth | list it in an `HDS_OceanConditionGateDef` |

```xml
<HDS_OceanConditionGateDef>
  <defName>AF_OceanConditionGate</defName>
  <depthLimitedConditions>
    <li>
      <condition>AF_SunFlicker</condition>
      <maxDepthMeters>1000</maxDepthMeters>
    </li>
  </depthLimitedConditions>
</HDS_OceanConditionGateDef>
```

The condition runs above `maxDepthMeters` and is blocked at or below it. 1000 m is where daylight stops
reaching the sea floor, which is why HDS uses it for eclipses and solar flares.

**Good to know**

- Vanilla's fields are checked first. Using both `layerWhitelist` and `layerBlacklist` on one def is
  an error vanilla reports.
- A `maxDepthMeters` of 0 or less is a config error; use the blacklist instead.
- Entries are strings, so a DLC condition needs no `MayRequire`.
- The crust caves count as deeper than every zone: a listed condition never reaches them.
- Your list merges with HDS's. If two mods name different depths, the deeper one wins.
- The surface colony keeps the condition either way; only the sea-floor map is excluded.
- HDS blocks completely: `Aurora`, `ColdSnap`, `Flashstorm`, `HeatWave`, `ToxicFallout`, `VolcanicAsh`,
  `VolcanicDebris`, `VolcanicWinter`, `WeatherController`, `NoxiousHaze`.

---

## Rituals underwater

**What it does.** Keeps a ritual or a ritual outcome off the sea floor.

**Rituals may start underwater by default.** HDS only blocks the few that make no sense there
(`TreeConnection`, `CelebrationSkyLanterns`).

**To keep your ritual off the sea floor**, use vanilla's `layerBlacklist` on the pattern:

```xml
<RitualPatternDef>
  <defName>AF_SkyWatch</defName>
  <layerBlacklist>
    <li MayRequire="horizons.deepsea">HDS_Layer_Ocean</li>
  </layerBlacklist>
</RitualPatternDef>
```

**To stop one outcome underwater** (a herd arriving, a land route opening), list it in an
`HDS_RitualOutcomeWhitelistDef`:

```xml
<HDS_RitualOutcomeWhitelistDef>
  <defName>AF_RitualOutcomes</defName>
  <gatedOutcomes>
    <li>AF_HerdArrives</li>
  </gatedOutcomes>
</HDS_RitualOutcomeWhitelistDef>
```

`gatedOutcomes` stops `RitualAttachableOutcomeEffectDef`s underwater; `allowedOutcomes` puts one back.

**Good to know**

- The crust caves sit on the same layer, so a blacklisted pattern is refused there too.
- An ideoligion keeps the ritual list it was created with until the precept is regenerated.
- You may re-allow an outcome you gated yourself, not one HDS gated. That is logged as a warning.
- HDS gates six vanilla outcomes and re-allows three. Still off: farm animals wandering in, the
  Gauranlen pod and the ancient-complex discovery.
- A participant leaves your ritual once their deep-sea exposure reaches the moderate stage, like a
  serious temperature injury. Nothing stops an unsuited pawn from joining.

---

# Quests

Which quests reach an underwater colony, where their sites go, and the parts for a chain of your own.

## Keep a quest off the sea floor

**What it does.** Stops a quest from being offered to an underwater colony when its pawns could never
arrive there.

**Symptom without it:** `could not find a legal arrival mode, current method: EdgeWalkIn`, and nobody
arrives.

Add `HDS_Layer_Ocean` to the quest's vanilla `layerBlacklist`. It is a typed list, so the `<li>`
carries `MayRequire`:

```xml
<QuestScriptDef>
  <defName>AF_BeggarsAtTheGate</defName>
  <layerBlacklist>
    <li MayRequire="horizons.deepsea">HDS_Layer_Ocean</li>
  </layerBlacklist>
</QuestScriptDef>
```

**Good to know**

- HDS catches unlisted cases late: the quest ends quietly and the log names it. If it names yours,
  add it to the blacklist.
- Quests arriving by drop pod, shuttle or site are never affected.
- A vanilla or DLC quest gets the entry by patch:
  [A quest you do not own](#a-quest-you-do-not-own).

### A quest you do not own

A vanilla or DLC quest whose pawns cannot reach the sea floor gets `HDS_Layer_Ocean` on its
`layerBlacklist` by patch. HDS does this for Ideology's beggars in
`DLC/Ideology/Patches/HDS_QuestLayerBlacklist.xml`:

```xml
<Operation Class="PatchOperationAdd">
  <xpath>Defs/QuestScriptDef[defName="Beggars"]</xpath>
  <value>
    <layerBlacklist>
      <li>HDS_Layer_Ocean</li>
    </layerBlacklist>
  </value>
</Operation>
```

---

## Quest sites on the sea floor

**What it does.** Controls which quest sites appear on the sea floor and how deep.

Vanilla quests from an underwater base put their sites on the sea floor by themselves. You decide
which site parts are allowed there, and how deep a quest may go.

**Steps**

1. Write an `HDS_OceanQuestSiteDef` (it merges with HDS's).
2. Allow your site parts, optionally with a zone band.
3. Limit the depth of quests whose site holds something that cannot survive deep down.

```xml
<HDS_OceanQuestSiteDef>
  <defName>AF_OceanQuestSites</defName>
  <allowedSiteParts>
    <li>AF_SitePart_SunkenCache</li>
    <li>
      <sitePart>AF_SitePart_DeepSentinels</sitePart>
      <minZone>Midnight</minZone>
      <maxZone>Hadal</maxZone>
    </li>
  </allowedSiteParts>
  <questZoneLimits>
    <li>
      <quest>AF_OpportunitySite_SunkenCache</quest>
      <maxZone>Twilight</maxZone>
    </li>
  </questZoneLimits>
  <lumpZones>
    <li>
      <mineable>AF_MineableAbyssalite</mineable>
      <minZone>Abyssal</minZone>
    </li>
  </lumpZones>
</HDS_OceanQuestSiteDef>
```

| Field | Meaning |
|---|---|
| `allowedSiteParts` | `SitePartDef` names, bare or with `minZone` / `maxZone`. Applies to parts a quest picks by tag; a part not listed is dropped on a sea-floor site |
| `questZoneLimits` | a `QuestScriptDef` and the deepest zone its site may be in. Use it for mechanoids (crushed from the midnight zone) or insects (immune only to the twilight zone) |
| `lumpZones` | depth band for a precious-lump ore found by the mineral scanner. Ores without an entry are allowed anywhere. To offer the ore at all, add it to vanilla's `PreciousLump` gen step, like `Patches/HDS_Patch_PreciousLumpDarksteel.xml` |

**Good to know**

- The site map is a normal HDS ocean map plus your part's `linkWithSite` gen steps. Humanlikes get
  dive gear automatically; animals and mechanoids do not.
- A part with `requiresFaction` needs a [sea-floor faction](#settle-a-faction-on-the-sea-floor), or
  vanilla drops it.
- Quests that name their part directly skip `allowedSiteParts`; `questZoneLimits` is their gate.
- Caravan incidents only fire in biomes listed in the incident's `mtbDaysByBiome`. A biome of your
  own needs its entry, like `Patches/HDS_Patch_CaravanAmbushOcean.xml`.

---

## Quest chains and research parts

**What it does.** Gives you the building blocks HDS's own quest chains use, so a chain of yours needs
no C#.

Complete examples: `Defs/HDS_BasicContent/Quests/HDS_Quests_Kepler.xml` and `HDS_Quests_WreckHunters.xml`.

### Quest nodes

All in `horizons.deepsea.Events`:

| Node | Fields | What it does |
|---|---|---|
| `QuestNode_HDS_GetOceanSiteTile` | `storeAs`, `minZone`, `maxZone`, `requiredReach`, `distance` (default 4~30) | picks a sea-floor tile in the zone band, near the quest's map. Retries at three times the distance, then fails. The band is cut to the deepest zone the player can actually reach and travel to |
| `QuestNode_HDS_RequireQuestSucceeded` | `questDef` | the quest only runs after a quest of that script succeeded. Lets a follow-up also appear on its own |
| `QuestNode_HDS_RequireStudied` | `thingDef`, `studied` | the quest only runs while that item's study state equals `studied` |
| `QuestNode_HDS_GetOceanFaction` | `storeAs`, `storeLeaderAs` | picks a friendly humanlike faction with a sea-floor base, or fails |
| `QuestNode_HDS_BreachDiveGear` | `pawn`, `inSignal` | on the signal, destroys the pawn's helmet (or weakest protective piece). Use it in a short `QuestNode_Delay` after `site.MapGenerated`, because gear is handed out after generation |
| `QuestNode_HDS_AddFollowupQuest` | `inSignal`, `questDef`, `enemyFaction` | on the signal, starts `questDef` with `points`, `enemyFaction` and the flag `followup`. Fires once, only if `questDef` can run then |

**Place the follow-up node after the `QuestNode_End`** that listens to the same signal. The parent
is then already over, so a shared `QuestNode_QuestUnique` tag does not block the child.

### A sealed station on the site map

`horizons.deepsea.MapGen.GenStep_HDS_SealedStation` builds a station near the map centre from a vanilla
`StructureLayoutDef`, with a dry core. Link it to your site part with `linkWithSite`; order 975 fits.

| Field | Meaning |
|---|---|
| `layout` | a `StructureLayoutDef` with `workerClass` `horizons.deepsea.MapGen.LayoutWorker_HDS_Station`. Its `importantRoomDef` is the core, `roomDefs` furnish the rest, `exteriorDoorDef` sets outer doors. Leave `wallDef`, `doorDef` and `shouldDamage` empty |
| `walls` / `doors` | candidates, cheapest first. The first that holds the zone's pressure is built, with the cheapest stuff that holds. One entry = fixed |
| `coreDoorDefName` | empty = the core is walled in |
| `sizeX`, `sizeZ` | size |
| `dryRooms` | every room dry, not only the core |
| `wallHealth` | `FloatRange`, default 1~1: share of hit points walls start with |
| `breaches` | `IntRange`, default 0: holes cut into hull walls, never near the core |
| `powerChance`, `powerSourceDefName`, `conduitDefName` | chance of a fuelled generator wired to everything. Use `WaterproofConduit` if rooms are flooded |
| `defenders`, `defenderPointsFactor` | a settlement group of the site faction, which then owns the station |
| `stockpileLoot`, `roomLoot`, `roomLootCount`, `roomLootStack` | loot |
| `occupants` | hostile groups from `options` (`kind` Predators, Mechanoids, Entities with `groupKind`, Insects; `weight` or `weightByDepth`). `groups` times `pointsFactor` of the threat points is the budget. Kinds that cannot survive the zone are left out. `chanceByDepth` optionally gates the whole budget |

Furniture that would not survive the pressure is rebuilt in a stuff that does, or left out. Items held
by the site part (`SitePartWorker_ItemStash`) end up in the core.

For your `LayoutRoomDef`s, `horizons.deepsea.MapGen.RoomPart_HDS_CornerInside` and
`RoomPart_HDS_Inside` (as `workerClass` of a `RoomPart_ThingDef`) keep multi-cell things fully inside
the room, unlike vanilla's `RoomPart_CornerThing`.

### Other site parts

- `horizons.deepsea.Events.SitePartWorker_HDS_DiveStation`: vanilla's outpost worker, limited to
  humanlike factions with a settlement group. Choose owners with
  `horizons.deepsea.Events.DiveStationOwnersExtension` on the site part: `factions` (a `FactionDef`
  list) and `allowOceanFactions` (default `true`: also every faction with `HDS_Layer_Ocean` in its
  `layerWhitelist`). Owners that are aquatic or immune at every depth get a flooded station.
- Add every site part to `allowedSiteParts` ([Quest sites](#quest-sites-on-the-sea-floor)).
- Vanilla scatter steps (`GenStep_DownedRefugee`, `GenStep_ItemStash`, ...) need the
  [`GenStep_HDS_Vanilla` wrapper](#running-a-vanilla-gen-step-on-the-sea-floor).

### A research project that needs a studied item

Use vanilla `requiredAnalyzed` with `CompProperties_CompAnalyzableUnlockResearch` on the item
(`requiresMechanitor` `false`). Vanilla removes `requiredAnalyzed` without Biotech; HDS puts it back
for every project whose items all carry that comp. Nothing to add. Example: `HDS_AbyssalElevator` and
`HDS_DepthCore`.

**Good to know**

- `QuestNode_Set` with a def name as `value` works: the string is converted when a node reads it as a
  `ThingDef`.
- `generatedItemStashThings.Despawned` fires every time the item is picked up. As a success signal
  that is fine, since the quest ends on the first.

---

# C# API

**What it does.** Lets a mod that already ships code ask HDS questions at runtime: is this map
underwater, how protected is this pawn, how much water stands in this cell.

**Prefer XML wherever both work.** The XML recipes above keep working across HDS versions.

**Steps**

1. Reference `Mod/HorizonsDeepsea/1.7/Assemblies/HorizonsDeepsea.dll` (reference only, do not copy it). It
   targets net10.0, so your project does too.
2. Call `horizons.deepsea.Api.HorizonsDeepseaApi` and nothing else. It is the only type with frozen
   signatures; everything behind it moves between builds.
3. Keep your HDS calls in a class of their own. A single HDS call in a class makes HDS a hard
   dependency for that whole class.

```csharp
using horizons.deepsea.Api;
using Verse;

public static class AF_DeepseaBridge
{
    public static bool NeedsHelmet(Pawn pawn)
    {
        return HorizonsDeepseaApi.IsUnderwaterMap(pawn.Map)
            && HorizonsDeepseaApi.GetPawnProtection(pawn) == 0f;
    }
}
```

Every method accepts `null` and answers with the harmless value (`false` / `0`), so calling one before
HDS has finished loading never throws.

**Maps and tiles**

| You want to know | Call |
|---|---|
| Is the map underwater? | `IsUnderwaterMap(map)` |
| Is the world tile sea floor you can land on? | `IsUnderwaterTile(tile)` |
| Is it the bare crust rock below the sea floor? | `IsOceanCrustTile(tile)` |
| Is it on the ocean layer at all (either of the two)? | `IsOceanLayerTile(tile)` |
| How much water stands over it, in metres? | `DepthMetersAtTile(tile)` |

**Water and pawns**

| You want to know | Call |
|---|---|
| Is the pawn in a flooded cell (any water at all)? | `IsPawnSubmerged(pawn)` |
| Is the pawn deep enough to swim? | `IsPawnSwimming(pawn)` |
| How much water is in a cell (0 to 1)? | `WaterLevelAtCell(map, cell)` |
| At which level does swimming start? | `SwimmingWaterLevel` |

**Protection**

| You want to know | Call |
|---|---|
| Is the pawn safe where it stands, pressure surge included? | `GetPawnProtection(pawn)`: `1` safe, `0` not; never a fraction |
| Does it have air, vacuum resistance included? | `GetPawnAirSupply(pawn)`: `0` to `1` |
| How many meters does one apparel def add when worn? | `ProtectionOfApparel(def)` / `ApparelSealsAgainstPressure(def)` (more than 0 m) |
| Is a species rated for every zone? | `IsAquaticRace(raceDef)` / `IsAquaticAnimal(pawn)` |
| Does a species ignore depth hazards in every zone? | `IsRaceImmuneToDepthHazards(raceDef)` |
| Does a pawn ignore them where it stands? | `IsImmuneToDepthHazards(pawn)` |
| Either of the two at one specific depth? | `IsRaceImmuneToDepthHazards(raceDef, depthMeters)` / `IsImmuneToDepthHazards(pawn, depthMeters)` |

**Ratings and lists**

Everything below reads the one stat, `HDS_SafeUnderwaterToMeters` (shown to players as "safe underwater down to", in meters). A def
without it reads `0` and does not survive underwater at all.

| You want to know | Call |
|---|---|
| The max dive depth of a race or plant def (number or `toZone`) | `MaxDiveDepthOf(def)`; for apparel use `ProtectionOfApparel(def)`, `MaxDiveDepthOf` reads `0` there |
| A pawn's max dive depth right now (gear, set bonuses, genes) | `GetPawnMaxDiveDepth(pawn)` (`float.PositiveInfinity` means any depth). A pressure surge does not lower it; `GetPawnProtection` already counts the surge |
| Is this weapon allowed underwater? | `IsWeaponAllowedUnderwater(weaponDef)` |
| Every weapon allowed underwater | `AllowedUnderwaterWeapons()` |
| Every animal race that survives underwater at all | `AquaticAnimals()` |
| Every animal race that survives a given depth | `AquaticAnimals(depthMeters)` |
| Every plant that survives underwater at all / at a given depth | `AquaticPlants()` / `AquaticPlants(depthMeters)` |
| Fresh or salt water only | `AquaticAnimals(depthMeters, WaterBodyType.Freshwater)` / `AquaticPlants(depthMeters, WaterBodyType.Saltwater)` (`WaterBodyType.None` = any water) |
| Which water a species belongs in | `WaterBodyTypeOf(def)` (`None` = both) |
| Must this plant stand in water? | `PlantNeedsWater(plantDef)` |

The lists are built fresh on every call: call them after defs have loaded and keep the result if you
need it more than once. "Aquatic" means two things here: `IsAquaticRace` / `IsAquaticAnimal` answer
`true` only for a species rated for every zone, `AquaticAnimals()` lists every species rated above
0 m. A seal is in the list but not "aquatic" to the two checks.

**Good to know**

- **Pass the `PlanetTile`, never an `int`.** `PlanetTile` converts to `int` silently, and the `int`
  overload of `WorldGrid` always answers from the surface layer. HDS reuses surface tile IDs, so you
  get a plausible wrong tile instead of an error.
- The tile calls only answer about HDS's ocean layer. A surface tile is never "underwater" to them,
  however much ocean is on it.
- `DepthMetersAtTile` returns `0` both off the layer and at sea level. Check `IsUnderwaterTile` before
  trusting a `0`.
- Use `IsPawnSwimming` for animations and movement, `IsPawnSubmerged` for damp floors and alerts.
  Compare against `SwimmingWaterLevel` instead of hard-coding a number.
- The apparel calls read only `equippedStatOffsets`. A set bonus counts only on a pawn; read it with
  `GetPawnMaxDiveDepth`.
- The two aquatic checks read the raw def, so air from `VacuumResistance` does not count.
- `GetPawnAirSupply` is never below `GetPawnProtection`; the difference is what vacuum resistance adds.
- "Immune" in the immunity calls means a race on the immune whitelist or an Anomaly entity. A pawn
  with the any-depth gene (`DepthImmunityExtension`) is not immune to them; its
  `GetPawnMaxDiveDepth` is `float.PositiveInfinity` instead.
- The two immunity calls answer different questions: the pawn version about its own map, the race
  version about every zone. For a species immune only down to some depth they disagree; the
  `depthMeters` overloads are unambiguous. A pawn off the map counts as being in the sunlight zone.

**Missing something? Ask.** The facade grows on request. If you need something HDS knows internally
(a map's zone, a room's pressure, what a gear set provides), open an issue and say what you are
building. A forwarding method is cheap; reflecting into internals that will move is not.

---

# Troubleshooting

| Symptom | Likely cause and fix |
|---|---|
| `X is not a Def type or could not be found` | wrong root node. The common slip is `HDS_AllowedWeaponsDef` instead of `HDS_BasicAllowedWeaponsDef`. Anything with the old `HRZDEEPSEA_` prefix is pre-release |
| `Could not find type named horizons.deepsea...` without HDS installed | HDS content outside the gated folder. See [Put all HDS-only content in one gated folder](#put-all-hds-only-content-in-one-gated-folder) |
| `Patch operation ... failed` without HDS or another mod | `MayRequire` on an `<Operation>` does nothing. Use the gated folder or a sequence ([Where `MayRequire` works](#where-mayrequire-works)) |
| My extension is ignored | `Class` needs the **full** name, e.g. `horizons.deepsea.Defs.WatertightExtension`. A typo fails silently |
| Animal spawns but dies at once | listed but not survivable: its race's `HDS_SafeUnderwaterToMeters` is too low for that zone ([table](#depth-zones-and-the-one-stat)) |
| Animal never spawns | survivable but not listed. The stat registers nothing - add it to a zone's `wildAnimals` ([Spawning an animal in a zone](#spawning-an-animal-in-a-zone)). Or listed with too low a stat |
| Gear does not protect deep enough | the pieces add up to less than the depth of the map (see the [table](#depth-zones-and-the-one-stat)). Also check nothing is at 0 HP if you use a set bonus |
| Terrain never appears | its fertility band is never reached (noise clusters around 0.5, so a band starting at 0.9 gets almost nothing), it is a water terrain, or your biome ships its own `terrainsByFertility` |
| Terrain is speckled, not patchy | `terrainVarietyFrequency` too high. 0.015 = large stretches, 0.04 = small blotches |
| Biome behaves like the sunlight zone | missing `BiomeUnderwaterExtension` ([Your own biome](#your-own-biome)) |
| Allowed incident never fires | a typo in the string (no log line), its skyfaller is not allowed, or it restricts itself by biome and needs `liftBiomeRestriction` |
| Weather allowed but never happens | no `commonalityByDepth` ([Weather](#weather), step 2) |
| Plant missing from the growing-zone or basin menu | it needs water and no cell is wet, or it is an HDS plant off its own zone ([Needing water](#needing-water)) |
| Plant dies in a sealed, drained room | it is on a zone list and no land biome's, so it needs water or a basin ([Needing water](#needing-water)) |
| Plant placed but never regrows | too little light or it dies leafless. The log names plant, biome and reason ([Making your plant regrow](#making-your-plant-regrow)) |
| My pocket map vanished although `destroyOnParentMapAbandoned` is false | its source map was an underwater map that got removed. HDS removes every pocket map of a removed underwater map first, so nothing points at a dead map. An underwater map is kept while the colony built on it, a colonist or colony-prisoner corpse lies on it or in a pocket map, or a player pawn or prisoner is in one of its pocket maps |

## Renamed fields

These XML fields have a new name. The old name still loads, so a def or patch written against
an older HDS keeps working; use the new name in new XML.

| Class | Old name | New name |
|---|---|---|
| `ApparelSetBonusExtension` | `protection` / `maxDepthBonusMeters` | `safeUnderwaterBonusMeters` |
| `CompProperties_OceanicElevator` | `maxDepth` | `reachMeters` |
| `HDS_MapFeatureDef` | `minRadius` / `maxRadius` | `minLumpCells` / `maxLumpCells` |
| `HDS_MaterialPressureRulesDef` entries | `threshold` / `grace` | `maxPressureFactor` / `graceTicks` |
| `TerrainWaterExtension` | `depth` | `depthTier` |
| `HDS_UnderwaterEventDef` | `deepSeaOnly` | `applyMinDepth` |
| `HDS_UnderwaterEventDef` | `depthCommonalityByDepth` | `commonalityByDepth` |
| `DiverLightExtension` | `requiresSealedGear` | `requiresDepthRatedGear` |
| `DiveStationOwnersExtension` | `oceanFactions` | `allowOceanFactions` |
| `GenStep_Underwater_ScatterSeabedThings` / `GenStep_Underwater_SealedVault` | `countByDepth` | `countFactorByDepthMeters` |
| `CompProperties_DeepseaSupportUnit` | `compensateRate` / `decayRate` | `compensationRate` / `compensationDecayRate` |
| `GenStep_Underwater_SurfaceShape` | `maxExpansion` / `smallBodyExpansion` | `largeBodyExpansionCells` / `smallBodyExpansionCells` |
| `GenStep_Underwater_SurfaceShape` | `tunnelWidth` | `tunnelRadius` |
| `GenStep_Underwater_SurfaceShape` | `minTunnelDepth` | `minTunnelRockDistanceCells` |
| `GenStep_Underwater_SurfaceShape` | `caveChance` / `caveChanceHilly` | `tunnelChance` / `tunnelChanceHilly` |
| `GenStep_Crust_Caves` | `minRockIslandCells` | `maxOpenedRockIslandCells` |
| `GenStep_HDS_UnderwaterVolcano` | `breachHalfAngle` | `breachHalfAngleDegrees` |
| `GenStep_HDS_UnderwaterVolcano` | `raggedness` | `raggednessCells` |
| `GenStep_HDS_Labyrinth` | `border` | `borderCells` |
| `GenStep_Underwater_LakeBorder` | `protrusionSize` | `protrusionCellsRange` |
| `SafeUnderwaterExtension` | `downToZone` | `toZone` |

The stat `HDS_DeepseaResistance` is now `HDS_SafeUnderwaterToMeters`. A stat is a def, not a field, so
the old name does **not** load: rename it in your `statBases`, `equippedStatOffsets`, `statOffsets`
and patch xpaths.

---

*Issues:* https://github.com/Klon501/BETA_HorizonsDeepsea/issues
