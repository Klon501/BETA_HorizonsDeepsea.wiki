# Horizons: Deepsea - Modder Guide

## What HDS is

Horizons: Deepsea (HDS) puts a playable ocean under the RimWorld planet surface: its own planet layer
(`HDS_Layer_Ocean`) with five depth zones, underwater maps where rooms flood and drain, depth
hazards and dive progression from dive gear to oceanic elevators.

Each depth zone is a vanilla `BiomeDef`. A single stat, `HDS_SafeUnderwaterToMeters`, protects
humanlikes, animals and plants against drowning and water pressure. So most content needs only
vanilla fields and this one stat.

**XML or C#.** For ordinary content (animals, plants, gear, buildings, factions, events), XML in your
own mod is usually enough. If your mod needs more, your C# code can query HDS at runtime through the
[HDS API](#c-api). You never edit an HDS file.

Snippets show only the lines HDS needs. `<!-- ... -->` marks where your def has its other, ordinary
content.

---

# Before you start

## Terms

| Term | Means |
|---|---|
| ocean layer | `HDS_Layer_Ocean`, the planet layer under the whole surface, made of depth-zone tiles and crust tiles. "Ocean" names the layer, not the water: lake and river maps lie on it too |
| depth zone | one of the five HDS biomes in the table below |
| depth-zone tile | an ocean-layer tile in a depth zone; `IsUnderwaterTile` |
| underwater map | any map on a depth-zone tile; `IsUnderwaterMap`. Each one is exactly one of the three kinds below |
| ocean map | an underwater map in salt water: below a sea or coast, or one HDS generates for an ocean-layer tile without a dive (faction base, quest site, caravan or gravship arrival, scenario start) |
| lake map, river map | an underwater map below a lake or a river, in fresh water. Together: freshwater maps |
| crust | `HDS_Ocean_Crust`, the rock tiles of the ocean layer, with cave maps of their own. A crust map is not an underwater map. Not a depth zone: never list it in `wildBiomes`, `zones` or zone limits |
| sea floor, seabed, ocean floor | not terms of HDS; they survive only in fixed names such as `GenStep_Underwater_SeabedVegetation`, `HDS_Incident_SeabedTremor` or `HDS_Scenario_OceanFloor`. Such a name is not limited to ocean maps |
| depth rating | the `HDS_SafeUnderwaterToMeters` value of a pawn, animal, plant or apparel piece, in meters |
| flooded cell | a cell with water in it, i.e. one that is not in a sealed, drained room |
| HDS-only folder | a folder of **your** mod that loads only when HDS is active ([Setup](#setup)) |

---

## Zones and the stat

| Zone | defName | Map depth | Rating for every map of the zone | With surge reserve | Depth gen steps compare | Reached by |
|---|---|---|---|---|---|---|
| Sunlight | `HDS_Underwater_Sunlight` | 0 - 199 m | `200` | `263` | 100 m | dive gear |
| Twilight | `HDS_Underwater_Twilight` | 200 - 999 m | `1000` | `1303` | 600 m | modern dive gear, oceanic elevator Tier I |
| Midnight | `HDS_Underwater_Midnight` | 1000 - 3999 m | `4000` | `5203` | 2500 m | oceanic elevator Tier II |
| Abyssal | `HDS_Underwater_Abyssal` | 4000 - 5999 m | `6000` | `7803` | 5000 m | oceanic elevator Tier III |
| Hadal | `HDS_Underwater_Hadal` | 6000 - 9999 m | `10000` | `13003` | 8000 m | oceanic elevator Tier IV, gravship (Odyssey) |

- A pawn is safe on a map when the map's depth is **at most** its depth rating. One meter short
  counts as no protection at all.
- Every map has the real depth of its world tile, somewhere inside its zone's range. To be safe on
  every map of a zone, use the value in the column "Rating for every map of the zone".
- A pressure surge (an event) raises the pressure by 30 % for a while, so a map counts as deeper.
  Gear meant for a whole zone needs the "With surge reserve" value.
- `minDepthMeters` / `maxDepthMeters` on **gen steps** compare one fixed depth per zone (column
  "Depth gen steps compare"), not the tile's real depth. `minDepthMeters` `2500` therefore means
  "midnight, abyssal and hadal maps".
- `toZone`, `minZone` and `maxZone` take the short name (`Abyssal`); fields named after a biome, such
  as `deepestZone` or `zones` of a mutator, take the defName (`HDS_Underwater_Abyssal`).
- **Animals and plants need both a biome entry and a depth rating.** The entry (`race.wildBiomes` /
  `plant.wildBiomes` on your def, or the zone's own `wildAnimals` / `wildPlants`) says where it may
  appear; the rating decides whether it spawns there and lives. Without a rating that covers the
  map's depth it does not spawn at all.
- The five zones are fixed in HDS's code. A deeper or an additional zone cannot be added by XML;
  open an issue if your mod needs one.

---

## Setup

**Content on your own defs needs no patch.** Put `MayRequire="horizons.deepsea"` on every entry that
names something from HDS. Without HDS, RimWorld then skips the entry:

```xml
<!-- ... -->
<ThingDef>
  <defName>AF_ReefEel</defName>
  <!-- ... -->
  <statBases>
    <!-- ... -->
    <HDS_SafeUnderwaterToMeters MayRequire="horizons.deepsea">4000</HDS_SafeUnderwaterToMeters>
  </statBases>
  <!-- ... -->
</ThingDef>
<!-- ... -->
```

**HDS defs and patches on HDS defs** go into your HDS-only folder, here `Mods/HorizonsDeepsea` inside
your mod:

```xml
<loadFolders>
  <v1.7>
    <li>/</li>
    <li IfModActive="horizons.deepsea">Mods/HorizonsDeepsea</li>
  </v1.7>
</loadFolders>
```

**Common pitfalls**

- `MayRequire` works on a def, a `<li>` or a stat entry, but **not on `<Operation>`**. A patch on an
  HDS def therefore belongs in the HDS-only folder.
- `Class="..."` needs the full name, e.g. `horizons.deepsea.Defs.WatertightExtension`. A typo or a
  short name logs a red `Could not find type named ...` at startup (vanilla).
- A field of type `string` silently ignores a defName that does not exist. That is HDS's choice: it
  looks the name up and skips it without a log line, so content from a mod that may be missing needs
  no `MayRequire`, but a typo stays invisible. A typed field (`ThingDef`, `FactionDef`, ...) logs a red
  error instead (vanilla's cross-reference check). Tables with a Type column mark which is which.
- HDS whitelist defs of the same type (such as `HDS_SkyfallerWhitelistDef`) are merged: your entries
  add to HDS's. Exception: `HDS_UnderwaterRaidDef` ([Underwater raids](#underwater-raids)).
- `IntRange` is written `3~6` (tilde). `ColorInt` uses 0 - 255, `Color` 0.0 - 1.0.
- Old field names still load ([Renamed fields](#renamed-fields)).

Examples use the fictional mod Abyssal Frontier (prefix `AF_`).

---

# What you can do

| Topic | Recipes |
|---|---|
| [Animals](#animals) | [your animal underwater](#your-animal-underwater) - [immune races](#races-immune-to-depth-hazards) - [fresh or salt water](#fresh-or-salt-water) - [how many](#how-many-animals-a-zone-holds) |
| [Plants](#plants) | [your plant underwater](#your-plant-underwater) - [which plants need water](#which-plants-need-water) - [sea crops](#sea-crops) - [growing in the deep](#light-and-cold) - [how many](#how-many-plants-a-zone-holds) - [what ships](#plants-hds-ships) - [C# lookups](#plant-lookups-from-c) |
| [Colonists and gear](#colonists-and-gear) | [apparel](#apparel) - [vacuum gear](#vacuum-gear-and-your-own-air-system) - [suit and helmet set](#suit-and-helmet-as-a-set) - [diver light](#the-diver-light) - [genes](#genes) - [own depth hazard](#your-own-depth-hazard) - [hediffs from pressure](#hediffs-from-pressure) - [diseases](#diseases) - [NPC dive gear](#dive-gear-for-npcs) - [scenarios](#a-scenario-that-starts-underwater) |
| [Terrain, rock and ore](#terrain-rock-and-ore) | [terrain](#terrain) - [rock and ore](#rock-and-ore) |
| [Map features](#map-features) | [where a gen step runs](#where-a-gen-step-runs) - [themed map types](#themed-map-types) - [thing clusters](#thing-clusters-on-a-map) - [landmarks on the globe](#landmarks-on-the-world-map) - [loot](#loot-in-sealed-vaults) - [your own biome](#your-own-biome) |
| [Buildings](#buildings) | [outdoors and power](#buildings-outdoors) - [dry storage](#storage-that-keeps-its-contents-dry) - [watertight walls](#watertight-walls-and-materials) |
| [Weapons and abilities](#weapons-and-abilities) | [weapons](#weapons) - [abilities](#abilities) |
| [Factions and raids](#factions-and-raids) | [bases on the ocean layer](#bases-on-the-ocean-layer) - [raids](#underwater-raids) |
| [Incidents, events and weather](#incidents-events-and-weather) | [incidents](#incidents) - [skyfallers](#skyfallers) - [your own event](#your-own-ambient-event) - [weather](#weather) - [game conditions](#game-conditions) - [rituals](#rituals) |
| [Quests](#quests) | [keep a quest off the ocean layer](#keep-a-quest-off-the-ocean-layer) - [sites](#quest-sites-on-the-ocean-layer) - [chains and research](#quest-chains-and-research) |
| Reference | [C# API](#c-api) - [Troubleshooting](#troubleshooting) - [Renamed fields](#renamed-fields) |

---

# Animals

## Your animal underwater

Three things on the race `ThingDef`: the zones it spawns in, how deep it survives, and that it swims.

> **`wildBiomes` alone is not enough.** Without a depth rating that covers the map's depth, HDS does
> not spawn the animal, and one brought there suffocates. Plants follow the same rule
> ([Your plant underwater](#your-plant-underwater)).

The rating is the same stat as on [apparel](#apparel), `HDS_SafeUnderwaterToMeters` in meters, here in
`statBases`:

```xml
<!-- ... -->
<ThingDef ParentName="AnimalThingBase">
  <defName>AF_LanternFish</defName>
  <!-- ... -->
  <statBases>
    <!-- ... -->
    <HDS_SafeUnderwaterToMeters MayRequire="horizons.deepsea">4000</HDS_SafeUnderwaterToMeters>
  </statBases>
  <race>
    <!-- ... -->
    <waterCellCost>1</waterCellCost>
    <wildBiomes>
      <HDS_Underwater_Twilight MayRequire="horizons.deepsea">2.0</HDS_Underwater_Twilight>
      <HDS_Underwater_Midnight MayRequire="horizons.deepsea">1.0</HDS_Underwater_Midnight>
    </wildBiomes>
  </race>
</ThingDef>
<!-- ... -->
```

| Field | Meaning |
|---|---|
| `HDS_SafeUnderwaterToMeters` | meters: the animal lives on every map down to this depth. `4000` covers the whole midnight zone and all shallower ones ([zone table](#zones-and-the-stat)); `700` only twilight maps no deeper than 700 m |
| `wildBiomes` | vanilla: one element per zone, named after the zone's defName. The value is the commonality: the animal's weight against the zone's other animals. HDS's own animals use 0.5 to 2.0 |
| `waterCellCost` | vanilla path cost of a water cell: `1` swims freely, `10` wades. Left out, water costs like any other terrain |

**Optional: name the zone instead of meters.** `toZone` means "down to the bottom of this zone".

```xml
<!-- ... -->
<modExtensions>
  <li Class="horizons.deepsea.Defs.SafeUnderwaterExtension" MayRequire="horizons.deepsea">
    <toZone>Midnight</toZone>
  </li>
</modExtensions>
<!-- ... -->
```

- `toZone` is one of `Sunlight`, `Twilight`, `Midnight`, `Abyssal`, `Hadal`. One zone is enough: it
  covers every shallower zone too.
- **Meters beat `toZone`.** When `statBases` holds the stat (also inherited from a parent), `toZone`
  is ignored. So a child of a zone-rated parent becomes shallower with a number.
- **Several `toZone`: the last one counts.** A child def's entry comes after its parent's, so the
  child overrides. Two `<toZone>` inside one `<li>` are a red error
  (vanilla).

- Do not list the same animal in `wildBiomes` **and** in the zone's `wildAnimals`: vanilla throws an
  error for an animal listed twice for one biome.
- HDS's events send predators (`race.predator` `true`) as predator attacks and the others as fish
  swarms. `canArriveManhunter` `false` on the `PawnKindDef` keeps it out of manhunter packs.

---

## Races immune to depth hazards

A race that ignores every depth hazard, either everywhere or down to a given zone. Meant for races
like insectoids or Anomaly entities, which need no oxygen and no rating.

```xml
<!-- ... -->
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
<!-- ... -->
```

- Without `deepestZone` the race is immune at every depth.
- Already immune: vanilla and Odyssey insectoids in the sunlight and twilight zones, Anomaly entities
  at every depth. Mechanoids take no depth hazard in the sunlight and twilight zones and never
  suffocate. Shamblers are humanlike, not entities, so they need dive gear like colonists.
- Immunity does not make the race spawn anywhere.

---

## Fresh or salt water

Restricts where an animal or plant spawns wild: only on freshwater maps (lake and river maps), or
only on ocean maps.

```xml
<!-- ... -->
<ThingDef>
  <defName>AF_Trout</defName>
  <!-- ... -->
  <modExtensions>
    <li Class="horizons.deepsea.Defs.WaterBodyExtension" MayRequire="horizons.deepsea">
      <waterBodyType>Freshwater</waterBodyType>
    </li>
  </modExtensions>
</ThingDef>
<!-- ... -->
```

| `waterBodyType` | Spawns wild on |
|---|---|
| not set | both |
| `Freshwater` | freshwater maps: lake and river maps |
| `Saltwater` | ocean maps |

It only affects wild spawning. Nothing takes damage in the wrong kind of water.

---

## How many animals a zone holds

Your entry adds a kind of animal to a zone, not more animals. The amount is the zone's
`animalDensity`, the total `ecoSystemWeight` per 10 000 cells: 1.7, 1.3, 0.8, 0.5 and 0.5 from
Sunlight to Hadal. The higher your animal's `ecoSystemWeight`, the fewer of it spawn. Use the value
vanilla gives an animal of the same size:

| `baseBodySize` | `ecoSystemWeight` |
|---|---|
| below 0.25 | about 0.2 |
| up to 0.45 | 0.3 |
| up to 1.5 | 0.5 |
| above 1.5 | 1.0 |

---

# Plants

## Your plant underwater

The same two things as for an animal: the zones it spawns in, and how deep it survives.

> **`wildBiomes` alone is not enough.** Without a depth rating that covers the map's depth, HDS does
> not spawn the plant, and one sown or placed in a flooded cell dies within about a day. Animals
> follow the same rule ([Your animal underwater](#your-animal-underwater)).

The rating is the same stat as on [apparel](#apparel) and animals, `HDS_SafeUnderwaterToMeters` in
meters in `statBases`:

```xml
<!-- ... -->
<ThingDef ParentName="PlantBase">
  <defName>AF_SeaFan</defName>
  <!-- ... -->
  <statBases>
    <!-- ... -->
    <HDS_SafeUnderwaterToMeters MayRequire="horizons.deepsea">1000</HDS_SafeUnderwaterToMeters>
  </statBases>
  <plant>
    <!-- ... -->
    <growMinGlow>0</growMinGlow>
    <wildBiomes>
      <HDS_Underwater_Sunlight MayRequire="horizons.deepsea">1.5</HDS_Underwater_Sunlight>
      <HDS_Underwater_Twilight MayRequire="horizons.deepsea">0.8</HDS_Underwater_Twilight>
    </wildBiomes>
  </plant>
</ThingDef>
<!-- ... -->
```

| Field | Meaning |
|---|---|
| `HDS_SafeUnderwaterToMeters` | meters: the plant lives in flooded cells on every map down to this depth. `1000` covers the whole twilight zone and the sunlight zone ([zone table](#zones-and-the-stat)) |
| `wildBiomes` | one element per zone; the value is the commonality, the plant's weight against the zone's other plants. HDS's own plants use 0.1 to 2.5 |
| `growMinGlow` | vanilla, 0 to 1, default 0.51: below this light the plant does not grow. The midnight zone and deeper need `0` ([Light and cold](#light-and-cold)) |

**Optional: name the zone instead of meters**, with the same rules as for an
[animal](#your-animal-underwater) (meters beat `toZone`, the last `toZone` counts):

```xml
<!-- ... -->
<modExtensions>
  <li Class="horizons.deepsea.Defs.SafeUnderwaterExtension" MayRequire="horizons.deepsea">
    <toZone>Twilight</toZone>
  </li>
</modExtensions>
<!-- ... -->
```

*Listed for a zone* means: the zone is in the plant's `wildBiomes`, or the plant is in the zone's
`wildPlants`. Being listed decides where it spawns and whether it needs water
([Which plants need water](#which-plants-need-water)); it never protects the plant.

---

## Which plants need water

HDS decides from the biome lists whether a plant must stand in water. Pick the row that matches your
plant:

| Your plant is | Write | Result |
|---|---|---|
| a sea plant (kelp, coral) | only depth zones in `wildBiomes`, plus a depth rating | spawns wild in those zones. Lives **only** in flooded cells and hydroponics basins; in a dry cell it stops growing and dies within about a day |
| a sea crop | the same, plus `sowTags` `Ground` ([Sea crops](#sea-crops)) | the player sows it in flooded cells or hydroponics basins |
| a land plant that also grows underwater | depth zones **and** land biomes in `wildBiomes`, plus a depth rating | spawns wild on land maps and on the listed zones' maps; grows in dry and in flooded cells |
| a land plant that should survive when its room floods | no depth zone; a depth rating | survives flooded cells on maps down to that depth. HDS never spawns it wild on underwater maps, and it cannot be sown in flooded cells |

Every row needs the depth rating: without one that covers the map, a plant dies within about a day
in a flooded cell, listed or not. Special trees (`plant.treeCategory` `Super`) never die from this,
but still need light to grow.

---

## Sea crops

A sea crop is a plant with the `Ground` sow tag that is listed for a zone and has a depth rating.

```xml
<!-- ... -->
<ThingDef ParentName="PlantBase">
  <defName>AF_SeaLettuce</defName>
  <!-- ... -->
  <statBases>
    <!-- ... -->
    <HDS_SafeUnderwaterToMeters MayRequire="horizons.deepsea">200</HDS_SafeUnderwaterToMeters>
  </statBases>
  <plant>
    <!-- ... -->
    <sowTags>
      <li>Ground</li>
    </sowTags>
    <fertilityMin>0.05</fertilityMin>
    <growMinGlow>0</growMinGlow>
    <wildBiomes>
      <HDS_Underwater_Sunlight MayRequire="horizons.deepsea">0.2</HDS_Underwater_Sunlight>
    </wildBiomes>
  </plant>
</ThingDef>
<!-- ... -->
```

The rating also decides where the crop can be sown: a crop rated 200 m cannot be sown in flooded
cells of a twilight map, even if it is listed there. **Optional:** `toZone` `Sunlight` instead of the
200 m, as for any [plant](#your-plant-underwater).

| Field | Meaning |
|---|---|
| `sowTags` `Ground` | vanilla: the plant can be sown in a growing zone |
| `fertilityMin` | vanilla, default 0.9: the lowest soil fertility it can be sown on. Vanilla `Sand` on underwater maps has 0.10, so stay below that |
| `growMinGlow` | as for any [sea plant](#your-plant-underwater) |
| `wildBiomes` value | commonality in the wild. `0` hides the crop from that zone's sow menu; for a crop that is rare in the wild, use a small value instead |

| Where the growing zone is | What the player can sow there |
|---|---|
| in a sealed, drained room | the normal vanilla crops |
| in flooded cells | only the sea crops listed for the map's depth zone |

- Leave `interferesWithRoof` `false`: from the midnight zone down, every map is roofed.
- `mustBePermanentDarknessToSow` works: the midnight zone and deeper get no sunlight.

---

## Light and cold

Plants on underwater maps grow by vanilla's rules. What the sea changes is the light and the
temperature:

| | Sunlight and twilight zone | Midnight zone and deeper |
|---|---|---|
| roof | open | every cell under a natural roof |
| light | daylight | none, apart from lamps and diver lights |
| water temperature | about 30 C in the tropics down to freezing inside the polar circle | 4 to 1.5 C |

Cold and hot currents (events) can push a map down to -20 C or up for a while.

| Plant field (vanilla) | Default | What it does underwater |
|---|---|---|
| `growMinGlow` | 0.51 | below this light (0 to 1) the plant does not grow. When a map is generated, HDS places a plant in a roofed cell only if the cell's light reaches this value. Set `0` for the midnight zone and deeper |
| `minGrowthTemperature` | 0 C | the plant grows only above this temperature |
| `minOptimalGrowthTemperature` | 6 C | full growth speed from here; between the two it grows slower. For the cold deep zones, lower both |
| `dieIfLeafless` | `false` | `true`: the plant dies when cold water makes it leafless |

Wild plants grow back through vanilla's wild plant spawner, under the deep zones' natural roof too.
How fast is the zone's `wildPlantRegrowDays`.

---

## How many plants a zone holds

Your entry adds a kind of plant, not more plants. The amount is the zone's `plantDensity` (share of
cells): 0.07, 0.014, 0.0045, 0.0015 and 0.0022 from Sunlight to Hadal. A
[themed map type](#themed-map-types) can change it on single maps with `plantDensityFactor`.

---

## Plants HDS ships

| Plant | Zones | Notes |
|---|---|---|
| `HDS_Plant_Kelp` | Sunlight, Twilight | sea crop, yields 8 `HDS_RawKelp` |
| `HDS_Plant_Seagrass` | Sunlight | not sowable, grazing animals eat it |
| `HDS_Plant_TallSeagrass` | Sunlight | tall variant of seagrass |
| seven corals | various | scenery: not sowable, no yield |

---

## Plant lookups from C#

Static methods on `horizons.deepsea.Defs.HDS_BiomeContent`, usable once defs have loaded. This class
is internal to HDS and may change with any update; where the [HDS API](#c-api) has a call
(`PlantNeedsWater`, `AquaticPlants`), use that instead.

| Method | Answers |
|---|---|
| `IsSowableInBiome(ThingDef, string biomeDefName)` | is the plant a sea crop of that zone? |
| `IsSowableAnywhere(ThingDef)` | is it a sea crop of any zone? |
| `IsNativeToAnyOceanBiome(ThingDef)` | is it listed for any zone? |
| `IsNativeToBiome(ThingDef, string biomeDefName)` | is it listed for that zone? |
| `HasPlantList(string biomeDefName)` | does that biome have plants HDS knows about? |
| `LowestSowableFertilityMin(string biomeDefName)` | lowest `fertilityMin` among that zone's sea crops |

---

# Colonists and gear

A colonist's depth rating comes from apparel, genes and hediffs, and all of them add up. A race that
breathes water by nature is rated like an [animal](#your-animal-underwater).

## Apparel

```xml
<!-- ... -->
<ThingDef ParentName="ApparelMakeableBase">
  <defName>AF_RebreatherMask</defName>
  <!-- ... -->
  <equippedStatOffsets>
    <HDS_SafeUnderwaterToMeters MayRequire="horizons.deepsea">300</HDS_SafeUnderwaterToMeters>
  </equippedStatOffsets>
</ThingDef>
<!-- ... -->
```

| Source | Where the stat goes |
|---|---|
| apparel | `equippedStatOffsets` |
| gene | `statOffsets` on the `GeneDef` ([Genes](#genes)) |
| hediff, implant, surgery | `statOffsets` on the hediff stage |

- Apparel, genes and hediffs only take meters; `toZone` is for a race (animal or humanlike) and for
  plants. Worn pieces add up, and a zone cannot be added to a number.
- There is no cap. HDS's modern kit: suit 700 + helmet 300 + tank 100 = 1100 m. The brass kit: suit
  200 + helmet 300 = 500 m.
- For a kit meant for a whole zone, use the "With surge reserve" value from the
  [zone table](#zones-and-the-stat).
- Keep pawn gear at about 1100 m or less. Deeper work is meant for elevators, dry habitats and
  machines.
- Ratings from old HDS versions were 0 to 1 (1.0 = 500 m). A value between 0 and 1 is now read as
  meters, and HDS logs a startup warning naming each such def: multiply old values by 500.

---

## Vacuum gear and your own air system

Odyssey's `VacuumResistance` supplies **air only**, never pressure protection.

| The pawn has | Underwater |
|---|---|
| vacuum gear, or `VacuumResistance` from a gene or hediff | air at any depth, but no pressure protection: fine in the sunlight zone, crushed from the twilight zone down |
| vacuum gear with a depth rating | air, and pressure protection down to the rating |

- Everything that asks "is this pawn equipped for diving?" reads only the depth rating: caravans,
  auto-dress, path costs, NPC gear. A pawn in a vacsuit counts as unequipped there.

---

## Suit and helmet as a set

A bonus that counts only while both pieces are worn. Use it only when one piece worn alone must give
no protection; otherwise give each piece its own meters. It goes on one of the two pieces.

```xml
<!-- ... -->
<ThingDef ParentName="ApparelMakeableBase">
  <defName>AF_HardsuitBody</defName>
  <!-- ... -->
  <modExtensions>
    <li Class="horizons.deepsea.Defs.ApparelSetBonusExtension" MayRequire="horizons.deepsea">
      <requiredCompanion>AF_HardsuitHelmet</requiredCompanion>
      <safeUnderwaterBonusMeters>500</safeUnderwaterBonusMeters>
    </li>
  </modExtensions>
</ThingDef>
<!-- ... -->
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `requiredCompanion` | `ThingDef` | - | the other piece |
| `safeUnderwaterBonusMeters` | `float` | `500` | meters added on top of both pieces' own values |

---

## The diver light

Works without XML: a pawn whose worn apparel adds up to at least 200 m lights up its surroundings on
underwater maps. Genes, hediffs and a lone oxygen tank give no light. To change the light, put the
extension on one apparel def:

```xml
<!-- ... -->
<ThingDef ParentName="ApparelMakeableBase">
  <defName>AF_HardsuitHelmet</defName>
  <!-- ... -->
  <modExtensions>
    <li Class="horizons.deepsea.Defs.DiverLightExtension" MayRequire="horizons.deepsea">
      <glowRadius>14</glowRadius>
      <!-- ... -->
    </li>
  </modExtensions>
</ThingDef>
<!-- ... -->
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `emitsLight` | `bool` | `true` | `false` on any worn piece switches off the light of the whole outfit |
| `requiresDepthRatedGear` | `bool` | `true` | `false`: a headlamp that shines without 200 m of gear |
| `glowRadius` | `float` | 9 | radius in cells |
| `overlightRadius` | `float` | 3 | fully lit core in cells |
| `glowColor` | `ColorInt` | warm white | e.g. `(190,225,255,0)` |

With several such pieces worn, the largest `glowRadius` wins. To change the light of every diver at
once, patch `HDS_DiverLightGlower`.

---

## Genes

```xml
<!-- ... -->
<GeneDef MayRequire="Ludeon.RimWorld.Biotech">
  <defName>AF_Gillfolk</defName>
  <!-- ... -->
  <exclusionTags>
    <li>HDS_AbyssalAdaptation</li>
  </exclusionTags>
  <statOffsets>
    <HDS_SafeUnderwaterToMeters MayRequire="horizons.deepsea">300</HDS_SafeUnderwaterToMeters>
  </statOffsets>
</GeneDef>
<!-- ... -->
```

A gene that protects at **any** depth uses a marker instead of a number:

```xml
<!-- ... -->
<GeneDef MayRequire="Ludeon.RimWorld.Biotech">
  <defName>AF_AbyssBorn</defName>
  <!-- ... -->
  <modExtensions>
    <li Class="horizons.deepsea.Defs.DepthImmunityExtension" MayRequire="horizons.deepsea" />
  </modExtensions>
</GeneDef>
<!-- ... -->
```

| HDS gene | Rating | Cpx | Met | Arc |
|---|---|---|---|---|
| `HDS_AbyssalAdaptation_Partial` | 300 m | 1 | -1 | - |
| `HDS_AbyssalAdaptation_Total` | any depth | 3 | 0 | 1 |

- The exclusion tag `HDS_AbyssalAdaptation` makes your gene replace HDS's genes instead of stacking.
- `DepthImmunityExtension` only works on genes.

---

## Your own depth hazard

Makes a `HediffDef` build up while the pawn is deeper than a set depth, and removes it when the pawn
is shallower.

```xml
<!-- ... -->
<HediffDef>
  <defName>AF_AbyssalDread</defName>
  <hediffClass>HediffWithComps</hediffClass>
  <!-- ... -->
  <comps>
    <li Class="HediffCompProperties_SeverityPerDay">
      <severityPerDay>-0.50</severityPerDay>
    </li>
  </comps>
  <modExtensions>
    <li Class="horizons.deepsea.Defs.HediffUnderwaterHazardExtension" MayRequire="horizons.deepsea">
      <depthThreshold>600</depthThreshold>
      <maxSeverityDepth>2500</maxSeverityDepth>
      <protectionSource>Oxygen</protectionSource>
      <!-- ... -->
    </li>
  </modExtensions>
</HediffDef>
<!-- ... -->
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `depthThreshold` | `float` | `0` | meters; shallower than this the hediff is removed |
| `severityPerCheck` | `float` | `0.01` | added about every 250 ticks while the pawn is unprotected |
| `maxSeverityDepth` | `float` | `200` | depth at which the cap reaches `maxSeverity`; shallower, the cap is lower |
| `maxSeverity` | `float` | `1.0` | highest severity at any depth |
| `protectionSource` | enum | `None` | what protects: `Oxygen` (air supply), `Pressure` (depth rating), `None` (nothing) |
| `individualSensitivity` | `FloatRange` | `1~1` | per-pawn factor on rate and cap, rolled once |
| `invertProtection` | `bool` | `false` | protection causes the hazard instead of preventing it |

- The comp with a negative `severityPerDay` is required (`-0.50` takes 0.5 severity off per day). It lets the hediff heal while the pawn is
  protected or above the cap; HDS has no recovery of its own.
- `maxSeverityDepth` must be deeper than `depthThreshold`, or the hazard never builds up.
- To start a hediff from high or falling pressure instead, see [hediffs from pressure](#hediffs-from-pressure).

---

## Hediffs from pressure

Gives your `HediffDef` to a pawn while the pressure on it is high, or after it fell fast. This is a
vanilla `HediffGiver`, so it reaches the races whose `hediffGiverSets` hold it. Adding it to
`OrganicStandard` reaches every flesh race:

```xml
<!-- ... -->
<Operation Class="PatchOperationFindMod">
  <mods>
    <li>Horizons: Deepsea</li>
  </mods>
  <match Class="PatchOperationAdd">
    <xpath>Defs/HediffGiverSetDef[defName="OrganicStandard"]/hediffGivers</xpath>
    <value>
      <li Class="horizons.deepsea.Hazards.HediffGiver_Underwater">
        <hediff>AF_Bends</hediff>
        <minPressureDropMeters>300</minPressureDropMeters>
        <pressureDropHours>6</pressureDropHours>
        <mtbDays>0.5</mtbDays>
        <sendLetter>true</sendLetter>
      </li>
      <li Class="horizons.deepsea.Hazards.HediffGiver_Underwater">
        <hediff>AF_DepthNarcosis</hediff>
        <minPressureMeters>2500</minPressureMeters>
        <severityPerDay>0.40</severityPerDay>
        <skipIfDepthRated>true</skipIfDepthRated>
      </li>
    </value>
  </match>
</Operation>
<!-- ... -->
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `minPressureMeters` | `float` | `0` (off) | the pressure on the pawn, in meters of water, is at least this |
| `minPressureDropMeters` | `float` | `0` (off) | the pressure fell by at least this many meters within `pressureDropHours` |
| `pressureDropHours` | `float` | `6` | the window for the drop, in in-game hours, at most 24 |
| `mtbDays` | `float` | `0` (off) | random onset while the conditions hold, mean days between onsets, as `HediffGiver_Random` |
| `severityPerDay` | `float` | `0` (off) | severity added per day while the conditions hold and the pawn has the hediff |
| `skipIfDepthRated` | `bool` | `false` | a pawn whose max dive depth, genes or race make it safe at that pressure gets nothing |
| `sendLetter` | `bool` | `false` | the vanilla health letter when the hediff starts |

`hediff`, `partsToAffect`, `canAffectAnyLivePart`, `countToAffect` and the `allowOn...` filters work as
on every vanilla `HediffGiver`; so does the gene filter `HediffGiversCanGive`.

- **The pressure on a pawn** is the map depth, raised by a pressure surge. In a sealed room it
  shrinks by the room's depth compensation, so a fully compensated habitat counts as 0. On land
  and on a map without sea it is 0. A caravan on a depth-zone tile feels the depth of its zone.
- **An ascent** lowers it evenly over the travel time, from the depth of the map left to the depth
  of the map arrived at (0 at the surface). The travel time follows the tile's real depth within
  its zone at 1500 m per day. A tile near the top of its zone rises in an hour or less, so the
  whole difference falls almost at once. A tile near the bottom of its zone takes as long as
  rising through the whole zone. A compensator switched on, or a step from an uncompensated room
  into a compensated one, drops the pressure at once.
- The drop is the highest pressure within the window minus the current pressure. Each hour's
  highest value is kept, so the window ends on a whole hour and is up to one hour longer than set.
- **Both conditions** set: both must hold. At least one of them, and at least one of `mtbDays` and
  `severityPerDay`, must be above 0, otherwise the game reports a config error.
- **Onset:** with `mtbDays`, the hediff starts at random. Without it, the hediff starts as soon as the
  conditions hold. It starts at the hediff's `initialSeverity`, and `severityPerDay` raises it from then on.
- **Recovery:** HDS never takes severity off. Give the hediff a `HediffCompProperties_SeverityPerDay`
  with a negative value, or another way to heal.
- `skipIfDepthRated` with a drop compares the pawn's max dive depth with the highest pressure in the
  window, so a diver rated for the depth they came up from is spared.
- The giver runs on vanilla's 60-tick health check of every pawn of those races, also in caravans.

---

## Diseases

Name the zones on your own disease, with vanilla `diseaseBiomeRecords`:

```xml
<!-- ... -->
<IncidentDef>
  <defName>AF_Disease_PressureBends</defName>
  <!-- ... -->
  <diseaseBiomeRecords>
    <li MayRequire="horizons.deepsea">
      <biome>HDS_Underwater_Abyssal</biome>
      <diseaseInc>AF_Disease_PressureBends</diseaseInc>
      <commonality>40</commonality>
    </li>
  </diseaseBiomeRecords>
</IncidentDef>
<!-- ... -->
```

`diseaseInc` names this same IncidentDef. `commonality` 100 is as likely as flu in a temperate
forest; how often any disease strikes is set by the zone's `diseaseMtbDays`.

---

## Dive gear for NPCs

A complete dive kit that raiders, visitors and site pawns are dressed in on underwater maps.

```xml
<!-- ... -->
<HDS_DiveGearSetDef>
  <defName>AF_DiveKit</defName>
  <label>abyssal dive kit</label>
  <apparel>
    <li>AF_HardsuitBody</li>
    <li>AF_HardsuitHelmet</li>
  </apparel>
  <!-- ... -->
</HDS_DiveGearSetDef>
<!-- ... -->
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `apparel` | `List<ThingDef>` | empty | the pieces; a piece from another mod needs `MayRequire` on its `<li>` |
| `usableUnderwater` | `bool` | `true` | `false` keeps the set out of the NPC pool |
| `selectionWeight` | `float` | `1.0` | relative weight in the pool |
| `minTechLevel` / `maxTechLevel` | `TechLevel` | no limit | faction tech levels the set fits |

- For each NPC, HDS picks a set whose pieces cover the map depth, surge included, and that fits the
  faction's tech level. If no set reaches that deep, the NPC gets the deepest set its tech level
  allows and is unprotected.
- HDS's own sets reach 500 m and 1100 m. NPCs on deep twilight maps and below need a set of yours.
- Pawns protected by race, gene or their own gear are not re-dressed.

---

## A scenario that starts underwater

Start the colonists in a dive kit (a vanilla pawn modifier, so `context` and `chance` work):

```xml
<!-- ... -->
<li Class="horizons.deepsea.Colony.ScenPart_HDS_StartInDiveGear">
  <def>HDS_StartInDiveGear</def>
  <context>PlayerStarter</context>
  <chance>1</chance>
  <gearSet>AF_DiveKit</gearSet>
</li>
<!-- ... -->
```

Open the "Select starting site" page on the ocean layer, with a random sunlight-zone tile selected:

```xml
<!-- ... -->
<li Class="horizons.deepsea.Colony.ScenPart_HDS_StartOnOceanFloor">
  <def>HDS_StartOnOceanFloor</def>
</li>
<!-- ... -->
```

- Do not use vanilla `ScenPart_ForcedMap` for this: it removes the site page and can land in the
  abyssal zone.
- A vanilla `ScenPart_PlanetLayer` is not needed. If you have one, use
  `<layer>HDS_Layer_Ocean</layer>` with `<settingsDef>HDS_Ocean</settingsDef>`; any other settings
  def breaks the match between ocean-layer and surface tiles.
- `context` `PlayerStarter` means the starting colonists, `chance` (0 to 1) how many of them get the
  kit, `gearSet` your `HDS_DiveGearSetDef`.
- HDS's scenario `HDS_Scenario_OceanFloor` ("Sunken landing") is a complete example.

---

# Terrain, rock and ore

Terrain and rock exist only on the zone's `BiomeDef`. Here you patch the HDS zone, from the HDS-only
folder.

## Terrain

```xml
<!-- ... -->
<Operation Class="PatchOperationAdd">
  <xpath>Defs/BiomeDef[defName="HDS_Underwater_Midnight"]/terrainsByFertility</xpath>
  <value>
    <li>
      <terrain>AF_AbyssalOoze</terrain>
      <min>0.3</min>
      <max>0.4</max>
    </li>
  </value>
</Operation>
<!-- ... -->
```

| Field | Meaning |
|---|---|
| `terrain` | your `TerrainDef` |
| `min` / `max` | the band of the map's fertility noise (about 0 to 1) where it is placed. Use `-999` / `999` for an open end |

The noise clusters around 0.5: a band from 0.9 up gets almost no cells. The zone's other entries keep
their bands, so overlapping bands compete.

**How HDS treats a terrain as water.** HDS works it out from vanilla data (`waterBodyType`, the
`Water` / `Ocean` / `River` tags, path cost). Add the extension only where it guesses wrong:

```xml
<!-- ... -->
<TerrainDef>
  <defName>AF_AbyssalOoze</defName>
  <!-- ... -->
  <modExtensions>
    <li Class="horizons.deepsea.Defs.TerrainWaterExtension" MayRequire="horizons.deepsea">
      <depthTier>Deep</depthTier>
      <category>Ocean</category>
    </li>
  </modExtensions>
</TerrainDef>
<!-- ... -->
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `blocksContent` | `bool` | `false` | `true`: HDS spawns nothing on this terrain |
| `depthTier` | enum | derived | `None`, `Shallow`, `ChestDeep` or `Deep` |
| `category` | enum | derived | `Lake`, `River` or `Ocean`: which underwater map a pawn diving in gets |

A terrain with `<tags Inherit="False">` loses its parent's `Water` tag. Add `Water` back to its
`<tags>`, or set `depthTier` yourself.

---

## Rock and ore

Stone types are the zone's vanilla `extraRockTypes`:

```xml
<!-- ... -->
<Operation Class="PatchOperationAdd">
  <xpath>Defs/BiomeDef[defName="HDS_Underwater_Midnight"]/extraRockTypes</xpath>
  <value>
    <li>AF_Basalt</li>
  </value>
</Operation>
<!-- ... -->
```

Mineral lumps are `rareRocks` on the zone's `BiomeUnderwaterExtension`:

```xml
<!-- ... -->
<Operation Class="PatchOperationAdd">
  <xpath>Defs/BiomeDef[defName="HDS_Underwater_Midnight"]/modExtensions/li[@Class="horizons.deepsea.Defs.BiomeUnderwaterExtension"]/rareRocks</xpath>
  <value>
    <li>
      <rockDef>AF_MineableAbyssalite</rockDef>
      <rareChance>0.05</rareChance>
    </li>
  </value>
</Operation>
<!-- ... -->
```

`rareChance` (0 to 1) is the chance of one lump at each rock cluster; on hilly maps it also adds
about `rareChance` x 6 lumps per 10 000 cells. 0.1 is common, 0.03 scarce.

---

# Map features

## Where a gen step runs

Never add your step to a `MapGeneratorDef`: it would run on every map of that generator.

| Put the step in | It runs when |
|---|---|
| `TileMutatorDef.extraGenSteps` | the tile has that mutator |
| `BiomeDef.extraGenSteps` | the map has that biome |
| `GenStepDef.linkWithSite` | the map is a site with that `SitePart` |

Many vanilla gen steps do nothing on a flooded map. Wrap them in `GenStep_HDS_Vanilla`:

```xml
<!-- ... -->
<GenStepDef>
  <defName>AF_GenStep_Driftwood</defName>
  <!-- ... -->
  <genStep Class="horizons.deepsea.MapGen.GenStep_HDS_Vanilla">
    <maxDepthMeters>1000</maxDepthMeters>
    <inner Class="GenStep_ScatterThings">
      <thingDef>WoodLog</thingDef>
      <!-- ... -->
    </inner>
  </genStep>
</GenStepDef>
<!-- ... -->
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `inner` | `GenStep` | - | the vanilla gen step, with its own fields |
| `chance` | `float` | `1.0` | chance to run, fixed per map seed |
| `minDepthMeters` / `maxDepthMeters` | `float` | no limit | runs only in this band ([fixed depth per zone](#zones-and-the-stat)) |
| `pressureRatedStuff` | `bool` | `false` | swaps stuff that would break at this depth for the cheapest that holds |

Vanilla's `AncientQuarry`, `AncientRuins` and `AbandonedColony*` mutators never reach the ocean layer.

---

## Themed map types

A themed map type (kelp forest, urchin barren, wreck field) is a vanilla `TileMutatorDef`, plus an
entry on HDS's mutator whitelist.

```xml
<!-- ... -->
<GenStepDef>
  <defName>AF_GenStep_UrchinBarren</defName>
  <order>440</order>
  <genStep Class="horizons.deepsea.MapGen.GenStep_Underwater_SeabedVegetation">
    <keepFraction>0.2</keepFraction>
  </genStep>
</GenStepDef>

<TileMutatorDef>
  <defName>AF_Mutator_UrchinBarren</defName>
  <!-- ... -->
  <chanceOnNonLandmarkTile>0.12</chanceOnNonLandmarkTile>
  <biomeWhitelist>
    <li>HDS_Underwater_Sunlight</li>
  </biomeWhitelist>
  <extraGenSteps>
    <li>AF_GenStep_UrchinBarren</li>
  </extraGenSteps>
</TileMutatorDef>

<HDS_OceanMutatorWhitelistDef>
  <defName>AF_OceanMutators</defName>
  <allowedMutators>
    <li>AF_Mutator_UrchinBarren</li>
  </allowedMutators>
</HDS_OceanMutatorWhitelistDef>
<!-- ... -->
```

| Field | Meaning |
|---|---|
| `order` | vanilla gen step order; lower runs first |
| `keepFraction` | 0 to 1: share of the map's plants that stay (`0.2` removes 80 %) |
| `chanceOnNonLandmarkTile` | 0 to 1: chance per depth-zone tile without a landmark |
| `biomeWhitelist` | the zones the mutator may appear in |
| `extraGenSteps` | the gen steps it runs |
| `allowedMutators` | your mutators that may appear on the ocean layer |

Useful vanilla mutator fields: `preventGenSteps`, `animalDensityFactor`, `plantDensityFactor`,
`additionalWildPlants`. A mutator that a landmark requires needs no whitelist entry.

| Reusable gen step (`horizons.deepsea.MapGen`) | Does |
|---|---|
| `GenStep_Underwater_SeabedVegetation` | thins out the plants (`keepFraction`) |
| `GenStep_Underwater_ScatterSeabedThings` | scatters things from a weighted table (`thingDefs`, `countPer10kCells`, `countFactorByDepthMeters`, ...) |
| `GenStep_HDS_FloraPatches` | places plant patches (`floraToScatter`, `countPer10kCellsRange`, `minDepthMeters`, `maxDepthMeters`, ...) |
| `GenStep_Underwater_SealedVault` | [Loot in sealed vaults](#loot-in-sealed-vaults) |

Weighted tables such as `thingDefs` are vanilla `List<ThingOption>`: `<AF_Debris>1.0</AF_Debris>`.

---

## Thing clusters on a map

Scatters clusters of your things (HDS calls them deep landmarks; they are not Odyssey landmarks) on
some maps of a zone. Patch onto the HDS zone:

```xml
<!-- ... -->
<Operation Class="PatchOperationAddModExtension">
  <xpath>Defs/BiomeDef[defName="HDS_Underwater_Twilight"]</xpath>
  <value>
    <li Class="horizons.deepsea.Defs.HDS_DeepLandmarkConfigExtension">
      <landmarks>
        <li>
          <thingDefName>AF_SunkenBuoy</thingDefName>
          <maxCount>5</maxCount>
        </li>
      </landmarks>
      <!-- ... -->
    </li>
  </value>
</Operation>
<!-- ... -->
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `spawnChance` | `float` | `0.15` | chance per map that any cluster spawns |
| `maxClustersPerMap` | `int` | `1` | most clusters on one map |
| `thingDefName` | `string` | - | any non-pawn `ThingDef` |
| `weight` | `float` | `1.0` | relative chance of the entry; `0` disables it |
| `minCount` / `maxCount` | `int` | `1` / `1` | copies per cluster, within 5 cells |

---

## Landmarks on the world map

An Odyssey `LandmarkDef` reaches the ocean layer only through HDS's whitelist. Gate the landmark
with `MayRequire="Ludeon.RimWorld.Odyssey"`; without Odyssey vanilla generates no landmarks.

```xml
<!-- ... -->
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
<!-- ... -->
```

`zoneLimits` is optional. A landmark with its own map content: a `TileMutatorDef` with your gen step,
required by the `LandmarkDef`:

```xml
<!-- ... -->
<LandmarkDef MayRequire="Ludeon.RimWorld.Odyssey">
  <defName>AF_Landmark_RefineryWreck</defName>
  <!-- ... -->
  <mutatorChances>
    <AF_Mutator_SunkenRefinery Required="True"/>
  </mutatorChances>
</LandmarkDef>
<!-- ... -->
```

**Without a landmark**, also without Odyssey: HDS places your mutator on random tiles of the named
zones. Leave vanilla's `chanceOnNonLandmarkTile` at `0`.

```xml
<!-- ... -->
<TileMutatorDef>
  <defName>AF_Mutator_SpongeGarden</defName>
  <!-- ... -->
  <modExtensions>
    <li Class="horizons.deepsea.Defs.HDS_ZoneMutatorExtension" MayRequire="horizons.deepsea">
      <zones>
        <li>HDS_Underwater_Twilight</li>
      </zones>
      <chancePerTile>0.1</chancePerTile>
    </li>
  </modExtensions>
</TileMutatorDef>
<!-- ... -->
```

| Field | Type | Meaning |
|---|---|---|
| `zones` | `List<BiomeDef>` | the zones it may appear in (defNames) |
| `chancePerTile` | `float` | 0 to 1: chance per tile of those zones; `0` = never |

Only worlds generated after your mod was added get it.

---

## Loot in sealed vaults

Do not place openable loot (crates, safes) in the open on an underwater map, where the player gets it
without effort. Put it in a small sealed vault; hacking the door lets the sea in.

```xml
<!-- ... -->
<GenStepDef>
  <defName>AF_GenStep_MyVault</defName>
  <order>966</order>
  <genStep Class="horizons.deepsea.MapGen.GenStep_Underwater_SealedVault">
    <loot>
      <AncientSafe MayRequire="Ludeon.RimWorld.Odyssey">1.0</AncientSafe>
      <AF_SealedLocker>0.5</AF_SealedLocker>
    </loot>
    <!-- ... -->
  </genStep>
</GenStepDef>
<!-- ... -->
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `loot` | `List<ThingOption>` | empty | `<DefName>weight</DefName>`; empty skips the step |
| `countPer10kCells` | `float` | `0.35` | vaults per 10 000 cells |
| `countFactorByDepthMeters` | `SimpleCurve` | - | multiplier over depth |
| `maxPerMap` | `int` | `2` | cap |
| `interiorSize` | `IntRange` | `3~5` | inner edge length; keep it at 6 or less so the roof holds |
| `lootCellFraction` | `float` | `0.45` | share of inner cells with loot |
| `minDepthMeters` / `maxDepthMeters` | `float` | no limit | [fixed depth per zone](#zones-and-the-stat) |
| `wallDefName` / `doorDefName` / `floorDefName` | `string` | `HDS_AncientVaultWall` / `HDS_AncientVaultDoor` / `AncientConcrete` | the shell |

Run the step from a mutator, a biome or a site ([Where a gen step runs](#where-a-gen-step-runs)).

---

## Your own biome

Lets your surface biome continue on the ocean layer below it.

```xml
<!-- ... -->
<BiomeDef>
  <defName>AF_CoralCoast</defName>
  <!-- ... -->
  <modExtensions>
    <li Class="horizons.deepsea.Defs.BiomeUnderwaterExtension" MayRequire="horizons.deepsea">
      <zones>
        <li>Twilight</li>
        <li>Midnight</li>
      </zones>
    </li>
  </modExtensions>
</BiomeDef>
<!-- ... -->
```

- The ocean layer lies under the whole planet. For each ocean-layer tile, HDS looks at the surface
  tile above it: if that tile has your biome and the ocean-layer tile lies in a listed zone, that
  tile gets your biome. Depth, hazards and light follow the **first** listed zone.
- A biome only under water, with no surface tiles, is not possible yet.

On underwater maps of your biome, HDS leaves out every animal of the biome that has no depth rating. Plants are
not filtered. To filter further, use a whitelist or a blacklist for animals and for plants (not both
for the same one):

| Field | Type | Meaning |
|---|---|---|
| `animalWhitelist` / `animalBlacklist` | `List<PawnKindDef>` | which of the biome's animals stay |
| `plantWhitelist` / `plantBlacklist` | `List<ThingDef>` | which of the biome's plants stay |
| `waterTerrainReplacement` | `TerrainDef` | replaces surface water the biome would place |
| `allowSuffocatingAnimals` | `bool` | `true` turns the automatic animal filter off |

Complete examples are in HDS's mod folder: `Mods/ZWBLotusWilds/Patches/`.

---

# Buildings

Every building may be built on underwater maps. Water damages it afterwards: flooding, corrosion,
pressure, and generators that produce nothing.

## Buildings outdoors

```xml
<!-- ... -->
<ThingDef ParentName="BuildingBase">
  <defName>AF_TidalGenerator</defName>
  <!-- ... -->
  <modExtensions>
    <li Class="horizons.deepsea.Defs.BuildingResistWaterExtension" MayRequire="horizons.deepsea" />
  </modExtensions>
</ThingDef>
<!-- ... -->
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `allowOutdoors` | `bool` | `true` | a solar, wind or water generator keeps producing underwater |
| `immuneToWaterDamage` | `bool` | `true` | no water damage and no short circuits, even when wooden |
| `immuneToPressure` | `bool` | `false` | never deforms; for vital machines, not for walls |
| `immuneToShortCircuit` | `bool` | `false` | never arcs but still corrodes; only useful with `immuneToWaterDamage` `false` |
| `sealedDoor` | `bool` | `false` | doors only: holds back water even while open |

| Without the extension | Underwater |
|---|---|
| wind turbine (`CompPowerPlantWind`) | produces nothing |
| watermill (`CompPowerPlantWater`) | full power while its wheel cells are flooded |
| solar panel | as vanilla: little light, little power |
| charged batteries, cables, generators | short out in water |
| consumers (lamps, benches) | never short out; only pressure and corrosion |

A building without stuff deforms from the twilight zone down. To rate it like a stuff instead:

```xml
<!-- ... -->
<li Class="horizons.deepsea.Defs.PressureMaterialExtension" MayRequire="horizons.deepsea">
  <ratedAs>Plasteel</ratedAs>
</li>
<!-- ... -->
```

---

## Storage that keeps its contents dry

Items stored in this building do not deteriorate faster underwater. The building must be the main
building of its cell (`building.isEdifice`, as shelves are).

```xml
<!-- ... -->
<ThingDef ParentName="BuildingBase">
  <defName>AF_SealedCrate</defName>
  <!-- ... -->
  <modExtensions>
    <li Class="horizons.deepsea.Defs.PreserveContentsUnderwaterExtension" MayRequire="horizons.deepsea" />
  </modExtensions>
</ThingDef>
<!-- ... -->
```

---

## Watertight walls and materials

Watertight by default: everything Odyssey counts as airtight, plus stone (`Stony` stuff). That is
steel, plasteel, silver, gold, uranium, bioferrite, stone blocks, jade and obsidian. Wood, cloth,
leather and wool leak. To decide it yourself, on the material or on the wall def:

```xml
<!-- ... -->
<ThingDef ParentName="ResourceBase">
  <defName>AF_AbyssalAlloy</defName>
  <!-- ... -->
  <modExtensions>
    <li Class="horizons.deepsea.Defs.WatertightExtension" MayRequire="horizons.deepsea">
      <watertight>true</watertight>
    </li>
  </modExtensions>
</ThingDef>
<!-- ... -->
```

| `watertight` | Means |
|---|---|
| `true` | holds water |
| `false` | leaks |
| not set | HDS decides (airtight or `Stony`) |

A setting on the wall takes precedence over one on the material. Doors must also be closed;
`sealedDoor` holds even when open.

---

# Weapons and abilities

## Weapons

Ranged weapons, grenades and turret guns cannot be used underwater unless allowed. Melee weapons may
always be used. On the weapon itself:

```xml
<!-- ... -->
<ThingDef ParentName="BaseHumanMakeableGun">
  <defName>AF_HarpoonGun</defName>
  <!-- ... -->
  <modExtensions>
    <li Class="horizons.deepsea.Defs.WeaponAllowedUnderwaterExtension" MayRequire="horizons.deepsea">
      <isAllowedUnderwater>true</isAllowedUnderwater>
    </li>
  </modExtensions>
</ThingDef>
<!-- ... -->
```

Or in a list (the type is `HDS_BasicAllowedWeaponsDef`):

```xml
<!-- ... -->
<HDS_BasicAllowedWeaponsDef>
  <defName>AF_UnderwaterWeapons</defName>
  <allowedWeapons>
    <li>AF_HarpoonGun</li>
  </allowedWeapons>
</HDS_BasicAllowedWeaponsDef>
<!-- ... -->
```

- The extension takes precedence over every list; `false` bans a weapon that a list allows.
- An allowed weapon also goes into the pool NPCs are armed from on underwater maps. An unlisted melee
  weapon is never handed to anyone.
- Mechanoid weapons are allowed unless set to `false`.

---

## Abilities

HDS disables an ability underwater when its verb has `useableInVacuum` `false`, when its verb has
`useableInPocketMaps` `false` (typically strikes from orbit), or when it starts a weather or game
condition that HDS blocks underwater. To force it on (`true`) or off (`false`):

```xml
<!-- ... -->
<AbilityDef>
  <defName>AF_PressureBurst</defName>
  <!-- ... -->
  <modExtensions>
    <li Class="horizons.deepsea.Defs.VerbAllowedUnderwaterExtension" MayRequire="horizons.deepsea">
      <isAllowedUnderwater>true</isAllowedUnderwater>
    </li>
  </modExtensions>
</AbilityDef>
<!-- ... -->
```

For an ability granted by apparel, put it on the apparel `ThingDef`.

---

# Factions and raids

## Bases on the ocean layer

Pure vanilla: a faction gets bases on the ocean layer when its `layerWhitelist` names the ocean layer, and
visits underwater colonies when its `arrivalLayerWhitelist` does.

```xml
<!-- ... -->
<FactionDef>
  <defName>AF_ReaverFaction</defName>
  <!-- ... -->
  <layerWhitelist>
    <li>HDS_Layer_Ocean</li>
    <li>Surface</li>
  </layerWhitelist>
  <arrivalLayerWhitelist>
    <li>HDS_Layer_Ocean</li>
  </arrivalLayerWhitelist>
  <settlementGenerationWeight>1</settlementGenerationWeight>
</FactionDef>
<!-- ... -->
```

- Leave out `Surface` for a faction that lives only on the ocean layer. Do not set
  `settlementGenerationWeight` to `0`: that means no bases anywhere.
- The faction needs a leader (`fixedLeaderKinds` or a `factionLeader` kind), or comms and quests
  break.
- A `Trader` group needs at least one `<carriers>` entry; HDS turns the pack animals into a submarine.

---

## Underwater raids

Add your faction to HDS's raid def. HDS reads only the first `HDS_UnderwaterRaidDef` in load order,
its own, so do not ship a second one:

```xml
<!-- ... -->
<Operation Class="PatchOperationAdd">
  <xpath>Defs/HDS_UnderwaterRaidDef[defName="HDS_UnderwaterRaid_Default"]/factions</xpath>
  <value>
    <li>
      <factionDef>AF_ReaverFaction</factionDef>
      <maxPawns>18</maxPawns>
      <!-- ... -->
    </li>
  </value>
</Operation>
<!-- ... -->
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `factionDef` | `FactionDef` | - | another mod's faction needs `MayRequire` on the `<li>` |
| `weight` | `float` | `1.0` | relative chance |
| `minPawns` / `maxPawns` | `int` | `2` / `6` | floor and safety cap; the size itself comes from threat points, as in vanilla. Set the cap well above it |

- The faction needs [bases on the ocean layer](#bases-on-the-ocean-layer) and a `Combat` group in
  `pawnGroupMakers`.
- Raiders without their own protection get a [dive kit](#dive-gear-for-npcs).

---

# Incidents, events and weather

## Incidents

On underwater maps the categories `ThreatBig`, `ThreatSmall`, `Misc`, `OrbitalVisitor` and
`FactionArrival` are blocked unless allowed. Your own incident counts as allowed when its
`layerWhitelist` names the ocean layer:

```xml
<!-- ... -->
<IncidentDef>
  <defName>AF_SubmarineAssault</defName>
  <!-- ... -->
  <layerWhitelist>
    <li>HDS_Layer_Ocean</li>
  </layerWhitelist>
</IncidentDef>
<!-- ... -->
```

Another mod's incident, or one limited by depth, goes in a list:

```xml
<!-- ... -->
<HDS_AllowedIncidentsDef>
  <defName>AF_UnderwaterIncidents</defName>
  <allowedIncidents>
    <li>AF_PlanktonBloom</li>
    <li>
      <incident>ResourcePodCrash</incident>
      <maxDepthMeters>600</maxDepthMeters>
      <!-- ... -->
    </li>
  </allowedIncidents>
</HDS_AllowedIncidentsDef>
<!-- ... -->
```

| Entry field | Type | Default | Meaning |
|---|---|---|---|
| `incident` | `string` | - | `IncidentDef` defName |
| `maxDepthMeters` | `float` | no limit | never fires on maps deeper than this |
| `chanceAtZeroDepth` / `chanceAtMaxDepth` | `float` | `1.0` / `1.0` | chance changes linearly from 0 m to `maxDepthMeters` |
| `liftBiomeRestriction` | `bool` | `false` | adds the depth zones to the incident's `allowedBiomes` |

`<target>Bedrock</target>` on the def (not on an entry) makes the whole list apply to the crust's
cave maps instead.

- An incident that arrives as a skyfaller also needs its [skyfaller allowed](#skyfallers).
- `HerdMigration` underwater picks only races with `herdAnimal` `true`.
- HDS's own list, with a reason per entry, is in HDS's mod folder:
  `Defs/Whitelists/HDS_Whitelist_Incidents.xml`.

**An eruption for your own volcano (Odyssey).** `HDS_Mutator_UnderwaterVolcano`, required by your
landmark, builds the cone. An eruption of your own fires only where `ventDef` stands on one of the
`volcanicTerrains`. Allow it like any incident (above).

```xml
<!-- ... -->
<IncidentDef>
  <defName>AF_SmokerBurst</defName>
  <!-- ... -->
  <workerClass>horizons.deepsea.Events.IncidentWorker_VolcanicEruption</workerClass>
  <modExtensions>
    <li Class="horizons.deepsea.Defs.HDS_VolcanicEruptionExtension" MayRequire="horizons.deepsea">
      <ventDef>HDS_HydrothermalVent</ventDef>
      <volcanicTerrains><li>CooledLava</li></volcanicTerrains>
      <!-- ... -->
    </li>
  </modExtensions>
</IncidentDef>
<!-- ... -->
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `newVentCountRange` | `IntRange` | `1~2` | vents opened per eruption |
| `ventSearchRadius` | `int` | `8` | how far from an existing vent a new one may open |
| `minVentSpacing` | `int` | `3` | free cells between vents |
| `magnitudeFactor` | `float` | `1.4` | strength relative to `HDS_Incident_SeabedTremor` at this depth, capped at 1 |

---

## Skyfallers

All skyfallers except drop pods are blocked on underwater maps.

```xml
<!-- ... -->
<HDS_SkyfallerWhitelistDef>
  <defName>AF_AllowedSkyfallers</defName>
  <allowedSkyfallers>
    <li>AF_TorpedoIncoming</li>
  </allowedSkyfallers>
</HDS_SkyfallerWhitelistDef>
<!-- ... -->
```

---

## Your own ambient event

An event on underwater maps that gives a mood thought, starts a game condition, spawns pawns or drops
resources, with an optional bad variant. Allow the incident like any [incident](#incidents).

```xml
<!-- ... -->
<HDS_UnderwaterEventDef>
  <defName>AF_Event_PlanktonSurge</defName>
  <thought>AF_Thought_PlanktonSurge</thought>
  <negativeChance>0.25</negativeChance>
  <negativeThought>AF_Thought_PlanktonSurge_Choking</negativeThought>
  <!-- ... -->
</HDS_UnderwaterEventDef>

<IncidentDef>
  <defName>AF_Incident_PlanktonSurge</defName>
  <!-- ... -->
  <workerClass>horizons.deepsea.Events.IncidentWorker_UnderwaterMood</workerClass>
  <modExtensions>
    <li Class="horizons.deepsea.Defs.HDS_EventLinkExtension" MayRequire="horizons.deepsea">
      <eventDef>AF_Event_PlanktonSurge</eventDef>
    </li>
  </modExtensions>
</IncidentDef>
<!-- ... -->
```

| Worker (`horizons.deepsea.Events`) | Does | Also needs |
|---|---|---|
| `IncidentWorker_UnderwaterMood` | mood thought and letter | - |
| `IncidentWorker_UnderwaterCondition` | starts a game condition | `gameCondition`, `durationDays` on the IncidentDef |
| `IncidentWorker_UnderwaterSpawn` | spawns pawns | `HDS_SpawnEventExtension` |
| `IncidentWorker_MineralUpwelling` | scatters resources | `HDS_ResourceEventExtension` |
| `IncidentWorker_AncientWreckDebris` | drops ship chunks | optional `HDS_ResourceEventExtension` |

| `HDS_UnderwaterEventDef` field | Meaning |
|---|---|
| `thought`, `negativeThought` | mood thoughts of the good and the bad variant |
| `negativeChance` | chance of the bad variant |
| `negativeLetterLabel`, `negativeLetterText`, `negativeLetterDef` | letter of the bad variant |
| `maxDepthMeters`, `minDepthMeters` | depth band; `minDepthMeters` is used only when `applyMinDepth` is `true` |
| `commonalityByDepth` | weight over depth, instead of the band |
| `sound`, `negativeSound` | one-shot sound when the event fires |

| Extension | Fields |
|---|---|
| `HDS_SpawnEventExtension` | `pawnKindDefs`; `minCount` / `maxCount` (3 / 8); `manhunter`; `useBiomePredators` / `useBiomeNonPredators` draw from the zone's own animals |
| `HDS_ResourceEventExtension` | `thingDefs`; `minCount` / `maxCount` piles (2 / 5); `minStack` / `maxStack` (10 / 40); `sourceDefs` and `sourceRadius` (6): the event fires only near one of these things |

**Sounds.** A clip that may be missing: use
`<li Class="horizons.deepsea.Defs.AudioGrain_HDS_OptionalClip"><clipPath>...</clipPath></li>` in the
sub-sound's `<grains>`; it plays a short silence instead of logging an error. A sound that should fade
out during HDS's deep-sea silence event: map
`<inParam Class="horizons.deepsea.Defs.SoundParamSource_HDS_OceanSilence" />` onto
`SoundParamTarget_Volume`.

---

## Weather

Underwater weather needs a whitelist entry and an `HDS_WeatherEffectExtension` with a
`commonalityByDepth` curve and an `overlay`.

```xml
<!-- ... -->
<HDS_WeatherWhitelistDef>
  <defName>AF_AllowedWeather</defName>
  <allowedWeathers>
    <li>AF_BlackSmokerPlume</li>
  </allowedWeathers>
</HDS_WeatherWhitelistDef>

<WeatherDef>
  <defName>AF_BlackSmokerPlume</defName>
  <!-- ... -->
  <modExtensions>
    <li Class="horizons.deepsea.Defs.HDS_WeatherEffectExtension" MayRequire="horizons.deepsea">
      <commonalityByDepth>
        <points>
          <li>(0, 0.0)</li>
          <li>(2000, 0.2)</li>
        </points>
      </commonalityByDepth>
      <overlay>
        <materialPath>Weather/FogOverlayWorld</materialPath>
        <!-- ... -->
      </overlay>
      <!-- ... -->
    </li>
  </modExtensions>
</WeatherDef>
<!-- ... -->
```

| Without | Result |
|---|---|
| the whitelist entry | the weather is swapped for the default as soon as it starts |
| `commonalityByDepth` | allowed but never picked; `baseWeatherCommonalities` is ignored underwater |
| `overlay` | runs but draws nothing; `overlayClasses` does not work underwater |

| Field | Type | Default | Meaning |
|---|---|---|---|
| `temperatureTarget` | `float?` | - | water temperature the map drifts toward |
| `oxygenSupplyFactor` | `float` | `1` | multiplies life support in sealed rooms |
| `killsMarineLife` | `bool` | `false` | animals in the water suffocate, plants in flooded cells die |
| `plantDeathChancePerCheck` | `float` | `0.08` | with `killsMarineLife`: chance per plant every 2500 ticks |
| `currentStrength` | `float` | `0.25` | how much the water sways plants |
| `overlay` | block | - | `materialPath`, `color`, `opacity`, `panDirection`, `panSpeed`, `panDirection2`, `panSpeed2` |

`commonalityByDepth` points are `(depth in m, weight)`; between two points the weight is
interpolated. The weight competes with the other underwater weathers of the map. `materialPath` is a
vanilla weather material such as `Weather/FogOverlayWorld`, `Weather/SnowOverlayWorld` or
`Weather/RainOverlayWorld`.

Do not force weather with `GameCondition.ForcedWeather()`: it blocks every other weather while it
runs.

---

## Game conditions

Every game condition also runs on underwater maps by default. To block it on every underwater map,
add `HDS_Layer_Ocean` to the condition's vanilla `layerBlacklist`. To block it only from a depth down:

```xml
<!-- ... -->
<HDS_OceanConditionGateDef>
  <defName>AF_OceanConditionGate</defName>
  <depthLimitedConditions>
    <li>
      <condition>AF_SunFlicker</condition>
      <maxDepthMeters>1000</maxDepthMeters>
    </li>
  </depthLimitedConditions>
</HDS_OceanConditionGateDef>
<!-- ... -->
```

The condition runs on maps shallower than `maxDepthMeters` and is blocked at that depth and deeper.
1000 m is where daylight ends. A surface colony keeps the condition either way.

---

## Rituals

Rituals may start underwater. To keep yours off the ocean layer (every underwater map and crust map):

```xml
<!-- ... -->
<RitualPatternDef>
  <defName>AF_SkyWatch</defName>
  <!-- ... -->
  <layerBlacklist>
    <li MayRequire="horizons.deepsea">HDS_Layer_Ocean</li>
  </layerBlacklist>
</RitualPatternDef>
<!-- ... -->
```

To block only one outcome effect (`RitualAttachableOutcomeEffectDef`) underwater, such as a herd
arriving:

```xml
<!-- ... -->
<HDS_RitualOutcomeWhitelistDef>
  <defName>AF_RitualOutcomes</defName>
  <gatedOutcomes>
    <li>AF_HerdArrives</li>
  </gatedOutcomes>
</HDS_RitualOutcomeWhitelistDef>
<!-- ... -->
```

Existing ideoligions pick up the change only when the ritual precept is regenerated.

---

# Quests

## Keep a quest off the ocean layer

For a quest whose pawns cannot reach an underwater colony. Without it the log says
`could not find a legal arrival mode` and nobody arrives.

```xml
<!-- ... -->
<QuestScriptDef>
  <defName>AF_BeggarsAtTheGate</defName>
  <!-- ... -->
  <layerBlacklist>
    <li MayRequire="horizons.deepsea">HDS_Layer_Ocean</li>
  </layerBlacklist>
</QuestScriptDef>
<!-- ... -->
```

Quests whose pawns arrive by drop pod or shuttle, and quests that take place on a site, work
underwater without this.

---

## Quest sites on the ocean layer

Which site parts may appear on the ocean layer, and how deep a quest may go:

```xml
<!-- ... -->
<HDS_OceanQuestSiteDef>
  <defName>AF_OceanQuestSites</defName>
  <allowedSiteParts>
    <li>AF_SitePart_SunkenCache</li>
    <li>
      <sitePart>AF_SitePart_DeepSentinels</sitePart>
      <minZone>Midnight</minZone>
    </li>
  </allowedSiteParts>
  <questZoneLimits>
    <li>
      <quest>AF_OpportunitySite_SunkenCache</quest>
      <maxZone>Twilight</maxZone>
    </li>
  </questZoneLimits>
  <!-- ... -->
</HDS_OceanQuestSiteDef>
<!-- ... -->
```

| Field | Meaning |
|---|---|
| `allowedSiteParts` | site parts allowed on the ocean layer, optionally within `minZone` / `maxZone`. A part a quest picks by tag and that is not listed is dropped from an ocean-layer site |
| `questZoneLimits` | the deepest zone a quest's site may be in. For a quest whose script names a fixed site part, this is the only depth gate |
| `lumpZones` | `mineable` with `minZone` / `maxZone`: where the long-range mineral scanner may find that ore |

- Humanlike site pawns get dive gear automatically; animals and mechanoids do not.
- A part with `requiresFaction` needs a faction with [bases on the ocean layer](#bases-on-the-ocean-layer).

---

## Quest chains and research

HDS's quest chains are complete examples, in HDS's mod folder:
`Defs/HDS_BasicContent/Quests/HDS_Quests_Kepler.xml` and `HDS_Quests_WreckHunters.xml`.

| Quest node (`horizons.deepsea.Events`) | Fields | Does |
|---|---|---|
| `QuestNode_HDS_GetOceanSiteTile` | `storeAs`, `minZone`, `maxZone`, `distance` (tiles, `4~30`) | picks a depth-zone tile in the zone band that the player can reach |
| `QuestNode_HDS_RequireQuestSucceeded` | `questDef` | runs only after that quest succeeded |
| `QuestNode_HDS_RequireStudied` | `thingDef`, `studied` | runs only while the item's study state matches |
| `QuestNode_HDS_GetOceanFaction` | `storeAs`, `storeLeaderAs` | picks a friendly humanlike faction with a base on the ocean layer |
| `QuestNode_HDS_BreachDiveGear` | `pawn`, `inSignal` | destroys the pawn's helmet on the signal |
| `QuestNode_HDS_AddFollowupQuest` | `inSignal`, `questDef`, `enemyFaction` | starts the follow-up quest on the signal |

- Put `QuestNode_HDS_AddFollowupQuest` after the `QuestNode_End` that listens to the same signal.
- Run `QuestNode_HDS_BreachDiveGear` in a short `QuestNode_Delay` after `site.MapGenerated`: gear is
  handed out after generation.

**A sealed station on the site map:** `horizons.deepsea.MapGen.GenStep_HDS_SealedStation`, linked to
your site part with `linkWithSite`, order 975.

| Field | Meaning |
|---|---|
| `layout` | a `StructureLayoutDef` with `workerClass` `horizons.deepsea.MapGen.LayoutWorker_HDS_Station`; its `importantRoomDef` is the dry core. Leave `wallDef`, `doorDef`, `shouldDamage` empty |
| `walls` / `doors` | candidates, cheapest first; the first that holds the zone's pressure is built |
| `coreDoorDefName` | the core's door; empty = the core has no door |
| `sizeX`, `sizeZ` | station size in cells |
| `dryRooms` | every room dry, not only the core |
| `wallHealth` (`FloatRange`), `breaches` (`IntRange`) | share of hit points the walls start with; holes cut into the hull |
| `powerChance`, `powerSourceDefName`, `conduitDefName` | a fuelled generator wired to everything |
| `defenders`, `defenderPointsFactor` | a group of the site faction, which then owns the station |
| `stockpileLoot`, `roomLoot`, `roomLootCount`, `roomLootStack` | loot |
| `occupants` | hostile groups (`Predators`, `Mechanoids`, `Entities`, `Insects`); kinds that cannot survive the zone are left out |

- `horizons.deepsea.Events.SitePartWorker_HDS_DiveStation` builds vanilla's outpost for a humanlike
  owner faction. Choose the owners with `DiveStationOwnersExtension` (`factions`,
  `allowOceanFactions`) on the site part.
- Vanilla scatter steps such as `GenStep_ItemStash` need the `GenStep_HDS_Vanilla` wrapper
  ([Where a gen step runs](#where-a-gen-step-runs)).
- A research project that needs a studied item: vanilla `requiredAnalyzed` with
  `CompProperties_CompAnalyzableUnlockResearch` (`requiresMechanitor` `false`) on the item. HDS keeps
  it working without Biotech.

---

# C# API

For mods that ship code. Reference `HorizonsDeepsea.dll` from HDS's `1.7/Assemblies` folder with
`<Private>false</Private>`, so it is not copied into your mod; HDS targets net10.0, so your project
does too. Call only `horizons.deepsea.Api.HorizonsDeepseaApi`: it is the only type whose signatures
stay stable.

Keep the calls in a class of their own and call that class only while HDS is active, so your mod
still loads without HDS:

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

```csharp
bool needsHelmet = ModsConfig.IsActive("horizons.deepsea") && AF_DeepseaBridge.NeedsHelmet(pawn);
```

A method that gets `null` returns `false` or `0`.

| Maps and tiles | Call |
|---|---|
| is the map underwater? | `IsUnderwaterMap(map)` |
| is the tile a depth-zone tile (not crust), the tile under every underwater map? | `IsUnderwaterTile(tile)` |
| is it a crust tile? | `IsOceanCrustTile(tile)` |
| is it on the ocean layer at all? | `IsOceanLayerTile(tile)` |
| water depth over the tile, in meters | `DepthMetersAtTile(tile)` |

| Water and pawns | Call |
|---|---|
| is the pawn in a flooded cell? | `IsPawnSubmerged(pawn)` |
| is the water deep enough to swim? | `IsPawnSwimming(pawn)` |
| water in a cell, 0 to 1 | `WaterLevelAtCell(map, cell)` |
| level at which swimming starts | `SwimmingWaterLevel` |

| Protection | Call |
|---|---|
| is the pawn safe on its map, surge included? | `GetPawnProtection(pawn)`: `1` or `0` |
| share of full air, vacuum resistance included | `GetPawnAirSupply(pawn)`: `0` to `1` |
| the pawn's depth rating now (gear, set bonuses, genes) | `GetPawnMaxDiveDepth(pawn)`; `float.PositiveInfinity` = any depth |
| meters one apparel def adds | `ProtectionOfApparel(def)` |
| does one apparel def add any meters? | `ApparelSealsAgainstPressure(def)` |
| a race or plant def's depth rating | `MaxDiveDepthOf(def)` (reads `0` for apparel) |
| is the species rated for every zone? | `IsAquaticRace(raceDef)` / `IsAquaticAnimal(pawn)` |
| immune to depth hazards? | `IsRaceImmuneToDepthHazards(raceDef[, depthMeters])` / `IsImmuneToDepthHazards(pawn[, depthMeters])` |

| Lists and lookups | Call |
|---|---|
| is the weapon allowed underwater? | `IsWeaponAllowedUnderwater(weaponDef)` |
| every allowed weapon | `AllowedUnderwaterWeapons()` |
| animal races rated above 0 m, optionally for a depth and a kind of water | `AquaticAnimals([depthMeters[, WaterBodyType]])` |
| the same for plants | `AquaticPlants([depthMeters[, WaterBodyType]])` |
| which water a species belongs in | `WaterBodyTypeOf(def)` (`None` = both) |
| must this plant stand in water? | `PlantNeedsWater(plantDef)` |

- **Pass a `PlanetTile`, never an `int`.** An `int` is always read as a surface tile, and you get a
  plausible wrong answer instead of an error.
- `DepthMetersAtTile` also returns `0` off the ocean layer. Check `IsUnderwaterTile` first.
- The lists are built on every call. Call them after defs have loaded and keep the result.
- Missing a call? Open an issue and say what you are building. A new API method is cheap; reflection
  into HDS internals can break with any update.

---

# Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `X is not a Def type or could not be found` | wrong root node; usually `HDS_AllowedWeaponsDef` instead of `HDS_BasicAllowedWeaponsDef` |
| `Could not find type named horizons.deepsea...` when HDS is not loaded | HDS content outside the HDS-only folder, or an entry without `MayRequire` ([Setup](#setup)) |
| `Patch operation ... failed` when HDS is not loaded | `MayRequire` on an `<Operation>` does nothing; move the patch into the HDS-only folder |
| `Could not find type named ... from node ...` with HDS loaded | a typo in `Class`, or a short name: write the full name, e.g. `horizons.deepsea.Defs.WatertightExtension` |
| an entry in an HDS list has no effect, without any log line | a typo in a `string` defName field: HDS skips unknown names silently |
| an error about a duplicate key while maps generate | the animal or disease is listed on its own def **and** in the zone's list; keep one |
| animal never spawns | not listed for the zone (`wildBiomes` on the race, or the zone's `wildAnimals`) |
| animal listed for the zone never spawns | it has no depth rating, or one below the map's depth ([Your animal underwater](#your-animal-underwater)); the dev log names the first refused kind per map |
| gear does not protect deep enough | the pieces add up to less than the map's depth; during a pressure surge, less than the "With surge reserve" value ([table](#zones-and-the-stat)) |
| terrain never appears | its fertility band is rarely reached (values cluster around 0.5) |
| biome behaves like the sunlight zone | no `BiomeUnderwaterExtension` ([Your own biome](#your-own-biome)) |
| allowed incident never fires | typo in the defName, skyfaller not allowed, or it needs `liftBiomeRestriction` |
| weather allowed but never happens | no `commonalityByDepth` ([Weather](#weather)) |
| plant missing from the sow menu | it needs water and no cell of the growing zone is flooded ([Which plants need water](#which-plants-need-water)), or its `wildBiomes` value for the zone is `0` |
| plant dies in a sealed, dry room | it is a sea plant: listed only for depth zones, so it needs a flooded cell or a hydroponics basin |
| plant listed for the zone never spawns, or dies in flooded cells | it has no depth rating, or one below the map's depth ([Your plant underwater](#your-plant-underwater)) |
| plant is placed but never grows | too little light (`growMinGlow`) or too cold (`minGrowthTemperature`) ([Light and cold](#light-and-cold)) |
| a pocket map vanished | its source was an underwater map that HDS removed; HDS removes the pocket maps of a removed map first |

## Renamed fields

The old name still loads; new XML should use the new name.

| Class | Old name | New name |
|---|---|---|
| `ApparelSetBonusExtension` | `protection` or `maxDepthBonusMeters` | `safeUnderwaterBonusMeters` |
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

The stat `HDS_DeepseaResistance` is now `HDS_SafeUnderwaterToMeters`. A stat is a def, not a field,
so the old name does **not** load: rename it everywhere, patch xpaths included. The stats
`HDS_OxygenSupply` and `HDS_PressureResistance` are gone; use `HDS_SafeUnderwaterToMeters` instead.
HDS logs a red error naming every def that still uses one of them.

---

*Issues:* https://github.com/Klon501/BETA_HorizonsDeepsea/issues
