# Horizons: Deepsea - Modder Guide

Everything here is XML in **your own mod**. No assembly, no patching of HDS files.
Copy a recipe, change the defNames, done.

- Extensions live in `horizons.deepsea.Defs` (every extension, event ones included).
  Always write the full namespace in `Class="..."`.
- HDS defs from different mods **merge**. You never overwrite anyone.
- HDS does not have to be installed: unknown `modExtensions` are ignored by RimWorld.
  See [About the examples](#about-the-examples).

## Contents

Looking for a recipe by task rather than by chapter? [I want to ...](#i-want-to-) is the same page
indexed the other way round.

**Start here**
[About the examples](#about-the-examples) -
[Field types](#field-types) -
[The five zones](#the-five-zones) -
[What a zone asks for](#what-a-zone-asks-for) -
[I want to ...](#i-want-to-)

**[Pawns and gear](#pawns-and-gear)**
[Apparel: oxygen and pressure](#apparel-oxygen-and-pressure) -
[Vacuum gear and your own air system](#vacuum-gear-and-your-own-air-system) -
[Suit and helmet as a set](#suit-and-helmet-as-a-set) -
[The diver light](#the-diver-light) -
[Genes](#genes) -
[Aquatic species](#aquatic-species) -
[Your own depth hazard](#your-own-depth-hazard) -
[Dive gear sets for NPCs](#dive-gear-sets-for-npcs)

**[World content](#world-content)**
[Animals](#animals) -
[Plants, terrain, rocks, ores](#plants-terrain-rocks-ores) -
[How much life a zone holds](#how-much-life-a-zone-holds) -
[Underwater crops](#underwater-crops) -
[Making your plant regrow](#making-your-plant-regrow) -
[Diseases](#diseases) -
[Tell HDS how a terrain behaves as water](#tell-hds-how-a-terrain-behaves-as-water) -
[Landmarks on a map](#landmarks-on-a-map) -
[Landmarks on the world map](#landmarks-on-the-world-map) -
[Gen steps: where they may run](#gen-steps-where-they-may-run) -
[Seabed shapes](#seabed-shapes) -
[Where loot belongs](#where-loot-belongs) -
[Your own biome](#your-own-biome)

**[Buildings, weapons, threats](#buildings-weapons-threats)**
[Buildings outdoors](#buildings-outdoors) -
[Watertight walls and materials](#watertight-walls-and-materials) -
[Weapons](#weapons) -
[Abilities and targeters](#abilities-and-targeters) -
[Settle a faction on the sea floor](#settle-a-faction-on-the-sea-floor) -
[Underwater raids](#underwater-raids) -
[Let an incident fire underwater](#let-an-incident-fire-underwater) -
[Rituals underwater](#rituals-underwater) -
[World conditions](#world-conditions) -
[Weather](#weather) -
[Skyfallers](#skyfallers) -
[Your own ambient event](#your-own-ambient-event) -
[Keep a quest off the sea floor](#keep-a-quest-off-the-sea-floor) -
[Quest sites on the sea floor](#quest-sites-on-the-sea-floor) -
[Quest chains and research parts](#quest-chains-and-research-parts) -
[Your own hull](#your-own-hull)

**Reference**
[C# API](#c-api) -
[Troubleshooting](#troubleshooting)

## About the examples

Every example on this page is from one imaginary mod, so the defNames fit together and you can see
what refers to what:

| | |
|---|---|
| Mod name | **Abyssal Frontier** |
| Package ID | `yourname.abyssalfrontier` |
| Def prefix | `AF_` |
| Textures folder | `Textures/AbyssalFrontier/` |

Two other mods appear where a cross-mod patch is being shown: **Deepwater Fish**
(`nessie.deepwaterfish`, prefix `DWF_`) and **HabTech** (`orbital.habtech`, prefix `HT_`).
Neither is real - substitute the mod you are actually patching.

**Examples show the HDS-specific parts only.** Ordinary RimWorld fields - `graphicData`, `statBases`,
`costList`, `race` and so on - are left out and marked with a comment. Write those the way you
always do; this page does not restate vanilla.

**Attaching an extension to a def you do not own.** Use `PatchOperationAddModExtension`: it creates
the `<modExtensions>` node when the target has none and appends when it already has one, so you never
have to know which case you are in.

```xml
<Operation Class="PatchOperationAddModExtension" MayRequire="orbital.habtech">
  <xpath>Defs/ThingDef[defName="HT_ObservationBuoy"]</xpath>
  <value>
    <li Class="horizons.deepsea.Defs.BuildingResistWaterExtension">
      <immuneToWaterDamage>true</immuneToWaterDamage>
    </li>
  </value>
</Operation>
```

**`MayRequire` on the `<Operation>` node itself does nothing.** RimWorld builds and runs every
operation in a `Patches/` file. It gates only on an `<li>` inside a `PatchOperationSequence`, or -
cleaner - per folder in `LoadFolders.xml`, because a folder that is not listed is never opened at
all. On ordinary list entries both the vanilla `MayRequire="Author.Mod"` attribute and the
`<mayRequire>` child element several HDS entry types accept are safe; the attribute is cleaner.

## Field types

Every field table below has a **Type** column. Two of them behave differently and it matters:

| Type | Written as | If the def does not exist |
|---|---|---|
| `string` (defName) | `<animal>AF_Cod</animal>` | **silently ignored**, no log line. Safe to name content from mods that may not be installed |
| A def reference (`ThoughtDef`, `LetterDef`, ...) | same XML, but resolved at load | **red error**, and it can break the surrounding list. Only name defs you know are there |

Almost everything HDS takes is a `string`. The typed exceptions are marked in the tables.

The rest are vanilla XML types:

| Type | Written as | Note |
|---|---|---|
| `float` / `int` / `bool` | `0.75`, `4`, `true` | |
| `IntRange` / `FloatRange` | `3~6`, `0.8~1.2` | tilde, not a dash |
| `ColorInt` | `(255,244,210,0)` | components **0 - 255** |
| `Color` | `(0.9, 0.9, 1.0, 1.0)` | components **0.0 - 1.0**. Not the same as `ColorInt` |
| `enum` | `Ocean`, `Industrial` | allowed values are listed per field |
| `List<T>` | `<li>` children | |
| `SimpleCurve` | `<li>(0, 1)</li>` points | |

---

## The five zones

| defName | Depth range | Nominal depth | Reached by |
|---|---|---|---|
| `HDS_Underwater_Sunlight` | 0 - 200 m | **100** | dive gear |
| `HDS_Underwater_Twilight` | 200 - 1000 m | **600** | dive gear |
| `HDS_Underwater_Midnight` | 1000 - 4000 m | **2500** | oceanic elevator tier I (2500 m) |
| `HDS_Underwater_Abyssal` | 4000 - 6000 m | **5000** | elevator tier II (5000 m) |
| `HDS_Underwater_Hadal` | 6000 - 11000 m | **8000** | elevator tier III (8000 m), both ways |

A gravship or submarine on the map is an additional route into and out of Midnight, Abyssal and Hadal.
No zone is vehicle-only: an elevator def whose `maxDepth` reaches a zone's nominal
depth opens that zone, Hadal included.

That is the complete list. `HDS_Ocean_Crust` is the world-map sea-floor biome, not a playable zone - do not target it.

**The nominal depth is a fallback, not the depth a map has.** A map takes its own surface tile's
depth clamped into the zone's range, so two Twilight maps can lie nearly 800 m apart. The nominal
value is only what HDS falls back to when the tile carries no depth of its own. Everything that
reads depth - `depthThreshold`, the hazard curves, the depth readout - sees the map's real value,
so pick your numbers off the **range**, not off the bold column.

---

## What a zone asks for

One stat, `HDS_DeepseaResistance` in `statBases`, is the whole protection for a plant and for an
animal alike. It is read against the zone the map sits in, and it is rated for the **deepest** zone
the thing should hold out in - everything shallower is covered by the same number.

| Zone | Pressure load | A plant needs | An animal needs |
|---|---|---|---|
| Sunlight | `0.125` | `0.125` | anything above `0` |
| Twilight | `0.225` | `0.225` | `0.34` |
| Midnight | `0.500` | `0.50` | `0.71` |
| Abyssal | `0.750` | `0.75` | `0.81` |
| Hadal | `1.000` | `1.0` | `0.86` |

The two columns differ because the two are asked different questions. A plant has to **match** the
load (`resistance >= load`), so its column is the load itself. An animal only has to bring the
hazard under the harmless threshold of `0.15` (`load * (1 - resistance) < 0.15`), which a shallow
zone is already under on its own and a deep one never is. Both comparisons run off the same
`ZonePressureLoad` table in `Ocean/HDS_OceanDepth.cs`.

The animal side is a **strict** less-than, so the tabled value is already the rounded-up safe one -
`0.70` in the midnight zone lands exactly on `0.15` and fails. There is no partial credit either
way: an animal below the bar spawns nowhere in that zone and suffocates if it is put there, a plant
below it dies of exposure over about a day in any cell open to the sea.

**An animal** - on the race `ThingDef`, never the `PawnKindDef`:

```xml
<ThingDef ParentName="AnimalThingBase">
  <defName>AF_LanternFish</defName>
  <label>lantern fish</label>
  <statBases>
    <HDS_DeepseaResistance MayRequire="horizons.deepsea">0.71</HDS_DeepseaResistance>
  </statBases>
  <race>
    <waterCellCost>1</waterCellCost>
  </race>
</ThingDef>
```

Patching someone else's animal is the same stat, reached by xpath. Patches run before inheritance, so
an animal that takes `statBases` from its parent has no node of its own to add to; the `nomatch`
branch creates it, and inheritance merges it with the parent's list:

```xml
<Patch>
  <Operation Class="PatchOperationConditional" MayRequire="nessie.deepwaterfish">
    <xpath>Defs/ThingDef[defName="DWF_Hatchetfish"]/statBases</xpath>
    <match Class="PatchOperationAdd">
      <xpath>Defs/ThingDef[defName="DWF_Hatchetfish"]/statBases</xpath>
      <value>
        <HDS_DeepseaResistance>0.86</HDS_DeepseaResistance>
      </value>
    </match>
    <nomatch Class="PatchOperationAdd">
      <xpath>Defs/ThingDef[defName="DWF_Hatchetfish"]</xpath>
      <value>
        <statBases>
          <HDS_DeepseaResistance>0.86</HDS_DeepseaResistance>
        </statBases>
      </value>
    </nomatch>
  </Operation>
</Patch>
```

One operation per def: a conditional over `defName="A" or defName="B"` takes the `match` branch as
soon as one of them has the node and skips the others.

**A plant** - `1.0` is the coral case, good at every depth:

```xml
<ThingDef ParentName="PlantBase">
  <defName>AF_SeaFan</defName>
  <label>sea fan</label>
  <statBases>
    <HDS_DeepseaResistance MayRequire="horizons.deepsea">0.50</HDS_DeepseaResistance>
  </statBases>
  <plant>
    <growMinGlow>0</growMinGlow>
  </plant>
</ThingDef>
```

**Gotchas**

- The stat protects; it does not place. What spawns in a zone is that zone's `wildAnimals` /
  `wildPlants` list, and neither half implies the other - see [Animals](#animals) and
  [Plants, terrain, rocks, ores](#plants-terrain-rocks-ores). For animals the two are checked
  against each other, so an underrated animal on a zone list simply never appears there.
- Putting a plant on a zone's `wildPlants` makes it **need** water everywhere HDS applies, unless a
  land biome lists it too. If you want a plant that grows wet and dry, the stat alone is the recipe -
  [Needing water](#needing-water).
- A plant is also spared by `treeCategory` `Super` and by zone list membership, so the stat is only
  one of several routes for flora. For an animal it is the only one short of the immunity whitelist,
  [Species the sea cannot touch](#species-the-sea-cannot-touch).
- `race.waterCellCost` is pathing, not survival. A duck that paddles a river still drowns at 4000 m.

---

## I want to ...

**Pawns and gear**

| | Recipe |
|---|---|
| Apparel gives air / resists pressure | [Apparel: oxygen and pressure](#apparel-oxygen-and-pressure) |
| Gene, hediff or implant gives protection | the same stat, [Genes](#genes) |
| Suit only works with its helmet | [Suit and helmet as a set](#suit-and-helmet-as-a-set) |
| My dive suit should light the seafloor | nothing to do, [The diver light](#the-diver-light) |
| Turn that light off or retune it | [The diver light](#the-diver-light) |
| My species breathes water | [Aquatic species](#aquatic-species) |
| Protect my animal or plant against the depth | [What a zone asks for](#what-a-zone-asks-for) |
| Which resistance value a zone needs | [What a zone asks for](#what-a-zone-asks-for) |
| My vacuum gear or air system should count | [Vacuum gear and your own air system](#vacuum-gear-and-your-own-air-system) |
| My own depth-scaled illness | [Your own depth hazard](#your-own-depth-hazard) |
| Raiders should wear my dive kit | [Dive gear sets for NPCs](#dive-gear-sets-for-npcs) |

**World content**

| | Recipe |
|---|---|
| Register animals in a zone | [Animals](#animals) |
| Change how much life a zone holds | [How much life a zone holds](#how-much-life-a-zone-holds) |
| Add plants / terrain / rocks / ores | [Plants, terrain, rocks, ores](#plants-terrain-rocks-ores) |
| Make a plant a crop | [Underwater crops](#underwater-crops) |
| Make a plant grow only in water | [Needing water](#needing-water) |
| Make a plant grow wet and dry | `HDS_DeepseaResistance` in `statBases`, [Needing water](#needing-water) |
| Add diseases to a zone | [Diseases](#diseases) |
| Keep HDS content off a terrain | `blocksContent`, [Tell HDS how a terrain behaves as water](#tell-hds-how-a-terrain-behaves-as-water) |
| Spawn my things on a zone's maps | [Landmarks on a map](#landmarks-on-a-map) |
| My landmark on the sea-floor globe | [Landmarks on the world map](#landmarks-on-the-world-map) |
| Run my GenStep only on some tiles | [Gen steps: where they may run](#gen-steps-where-they-may-run) |
| A themed map layer (wreck field, nest) | [Seabed shapes](#seabed-shapes) |
| Loot crates that are not free to pick up | [Where loot belongs](#where-loot-belongs) |
| My biome should be a depth zone / variant / world region | [Your own biome](#your-own-biome) |

**Buildings, weapons, threats**

| | Recipe |
|---|---|
| Build my thing outdoors underwater | [Buildings outdoors](#buildings-outdoors) |
| My weapon usable underwater | [Weapons](#weapons) |
| My ability greyed out underwater | [Abilities and targeters](#abilities-and-targeters) |
| My faction settles the sea floor | [Settle a faction on the sea floor](#settle-a-faction-on-the-sea-floor) |
| My faction raids underwater | [Underwater raids](#underwater-raids) |
| My incident may fire underwater | [Let an incident fire underwater](#let-an-incident-fire-underwater) |
| My ritual may run underwater | [Rituals underwater](#rituals-underwater) |
| My world condition reaches down | [World conditions](#world-conditions) |
| My weather may run underwater | [Weather](#weather) |
| My skyfaller may land underwater | [Skyfallers](#skyfallers) |
| My ambient event / mood event | [Your own ambient event](#your-own-ambient-event) |
| Keep my quest off the sea floor | [Keep a quest off the sea floor](#keep-a-quest-off-the-sea-floor) |

Other: [C# API](#c-api) - [Troubleshooting](#troubleshooting)

---

# Pawns and gear

## Apparel: oxygen and pressure

```xml
<ThingDef ParentName="ApparelMakeableBase">
  <defName>AF_RebreatherMask</defName>
  <label>rebreather mask</label>
  <equippedStatOffsets>
    <HDS_DeepseaResistance MayRequire="horizons.deepsea">0.60</HDS_DeepseaResistance>
  </equippedStatOffsets>
</ThingDef>
```

**Putting a number on that one stat is the whole API.** Nothing to register.

| Stat | Stops | Range |
|---|---|---|
| `HDS_DeepseaResistance` | hypoxia, drowning and water pressure alike | 0 to 1, at 1 gone |

Older versions used two stats, `HDS_OxygenSupply` and `HDS_PressureResistance`. They are gone.
If your def sets them, nothing reads them any more - rename to `HDS_DeepseaResistance` and keep the
sealing number, not the air number, because that was always the binding one.

You will not miss it. A `StatModifier` naming a StatDef that no longer exists keeps a null `stat`,
and vanilla's own error for it names the stat but not the def that wanted it - the crash then
surfaces much later as a `NullReferenceException` in `GeneDef.GetDescriptionFull`, which is what
draws every gene and xenotype tooltip. So HDS sweeps `statBases`, `equippedStatOffsets`, gene
`statOffsets`/`statFactors` (conditional affecters included) and hediff stage stat lists at startup,
drops the dead entries, and logs one red error naming every def and its mod. Pair that list with
vanilla's `Could not resolve cross-reference` lines to get def and stat together.

Same stat, different field depending on the source:

| Source | Field |
|---|---|
| Worn apparel | `<equippedStatOffsets>` on the ThingDef |
| A species, always on | `<statBases>` on the race ThingDef |
| A gene | `<statOffsets>` on the GeneDef |
| A hediff / implant / surgery | `<statOffsets>` on the HediffDef stage |

**Gotchas**

- Everything **adds up** and caps at 1. HDS splits dive suit 0.70, helmet 0.30, tank 0.15.
- Broken apparel (0 HP) still gives its `equippedStatOffsets`. Only [set bonuses](#suit-and-helmet-as-a-set) check HP.
- Vacuum protection supplies **air only**, never pressure. See [Vacuum gear and your own air system](#vacuum-gear-and-your-own-air-system).
- **It is a depth rating.** Each zone demands a share of the full water column - Sunlight 0.125, Twilight 0.225, Midnight 0.50, Abyssal 0.75, Hadal 1.00 - and anything short of the local demand slows the harm rather than stopping it. 0.5 is a comfortable midnight-zone suit and a death sentence in the hadal.
- No mod extension anywhere can set this value. Only the stat.

`MayRequire="horizons.deepsea"` makes the line vanish when HDS is absent, so the same def ships to everyone.

Loose apparel is colonist gear. NPCs are dressed from [dive gear sets](#dive-gear-sets-for-npcs) instead, and every loaded set joins that pool by itself.

## Vacuum gear and your own air system

**Vacuum resistance is air, not a hull.** The pawn's `VacuumResistance` (Odyssey) feeds the oxygen channel, and only that channel. A vacsuit holds 1 atm in against 0 atm out, never 300 atm in the other direction, so it lets a pawn breathe at any depth but does nothing against the pressure.

The two channels read:

| Channel | Reads |
|---|---|
| Pressure, crush, pressure shock | `HDS_DeepseaResistance` |
| Oxygen, hypoxia, drowning while downed | the higher of `HDS_DeepseaResistance` and `VacuumResistance` |

What that means for you:

- **Vacuum gear breathes under water by itself.** Nothing to patch. Vanilla's vacsuit (0.32) and vacsuit helmet (0.69) together give full air.
- **Vacuum gear is not dive gear.** A full vacsuit is enough in the sunlight zone, whose pressure (0.125) sits below the crush floor (0.15). From the twilight zone on it crushes. Everything that asks "is this pawn geared?" (caravan gate, auto-dress, flood path cost, NPC dive gear, the retreat-to-air job) keeps reading `HDS_DeepseaResistance` alone, so a vacsuit wearer counts as ungeared there.
- **Want your vacuum gear to hold pressure too?** Add `HDS_DeepseaResistance` to its `equippedStatOffsets`, the same line dive gear uses. HDS no longer patches vanilla's vacsuits; `HDS_Patch_VacsuitPressure.xml` is gone.
- **Genes count as well.** `VacuumResistance` from a gene or hediff gives air the same way, because the pawn's stat is read, not the gear.
- **Without Odyssey** the stat does not exist and the oxygen channel reads `HDS_DeepseaResistance` alone.
- **One direction only.** A rebreather grants no vacuum resistance in space.
- **Pawns only.** A def-level `VacuumResistance 1` still is not an aquatic species.
- **Mechs never reach this code**; they take no underwater hazard above the midnight zone, and no hypoxia at any depth.

**If your mod has its own air system** that should not seal against pressure, give it `VacuumResistance`. If it should do both, give it `HDS_DeepseaResistance`. Read the result with `HorizonsDeepseaApi.GetPawnAirSupply(pawn)` (air) and `GetPawnProtection(pawn)` (pressure).

## Suit and helmet as a set

Only when half a kit must be worth **exactly nothing**. Put it on one piece (normally the body):

```xml
<ThingDef ParentName="ApparelMakeableBase">
  <defName>AF_HardsuitBody</defName>
  <modExtensions>
    <li Class="horizons.deepsea.Defs.ApparelSetBonusExtension">
      <requiredCompanion>AF_HardsuitHelmet</requiredCompanion>
      <protection>1.0</protection>
    </li>
  </modExtensions>
</ThingDef>
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `requiredCompanion` | `ThingDef` | *(unset)* | the apparel that must also be worn. Typed reference: the def must exist, so a companion from another mod belongs in a patch that only loads with that mod |
| `protection` | `float` | `1.0` | added once the set is complete |

**Gotchas**

- Both pieces must be intact (above 0 HP).
- The bonus is added **on top of** the normal apparel pass.
- Usually you do **not** want this: splitting 0.4 / 0.6 across `equippedStatOffsets` already means "only the pair seals", and each piece then reports what it does. No HDS kit uses the set bonus.

---

## The diver light

**Free.** Worn apparel supplying at least `0.75` oxygen **and** `0.75` pressure lights up on its own. Half a kit stays dark on purpose. Genes and hediffs light nothing - only worn gear.

To retune or opt out:

```xml
<ThingDef ParentName="ApparelMakeableBase">
  <defName>AF_HardsuitHelmet</defName>
  <modExtensions>
    <li Class="horizons.deepsea.Defs.DiverLightExtension">
      <glowRadius>14</glowRadius>
      <overlightRadius>5</overlightRadius>
      <glowColor>(190,225,255,0)</glowColor>
    </li>
  </modExtensions>
</ThingDef>
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `emitsLight` | `bool` | `true` | `false` kills the light for the **whole outfit**, overriding every other piece |
| `requiresSealedGear` | `bool` | `true` | `false` = headlamp that burns regardless of sealing |
| `glowRadius` | `float` | `-1` (= def default 9) | cells. Any negative value keeps the default |
| `overlightRadius` | `float` | `-1` (= def default 3) | fully-lit core, cells. Any negative value keeps the default |
| `glowColor` | `ColorInt` | *(unset = def default, warm near-white)* | **0 - 255** components, `(255,244,210,0)` |

**Gotchas**

- Put it on the piece carrying the lamp (both HDS helmets do, the suits do not).
- Several lamps: largest radius wins. A second lamp never dims a diver.
- Broken apparel contributes nothing.
- Patch `HDS_DiverLightGlower` to retune every diver light at once.

---

## Genes

> **Biotech only.** Put `MayRequire="Ludeon.RimWorld.Biotech"` on every `GeneDef` / `GeneCategoryDef`.

The `exclusionTags` entry is shared with HDS's own two genes, so yours replaces them instead of
stacking with them.

```xml
<GeneDef MayRequire="Ludeon.RimWorld.Biotech">
  <defName>AF_Gillfolk</defName>
  <label>gillfolk</label>
  <biostatCpx>2</biostatCpx>
  <biostatMet>-2</biostatMet>
  <exclusionTags>
    <li>HDS_AbyssalAdaptation</li>
  </exclusionTags>
  <statOffsets>
    <HDS_DeepseaResistance MayRequire="horizons.deepsea">0.60</HDS_DeepseaResistance>
  </statOffsets>
</GeneDef>
```

At 0.60 / 0.40 a gillfolk pawn cannot dive unaided - they still want a helmet or half a kit on top,
the same way a partially vacuum-resistant pawn still wants a suit in space.

Balance against the two shipped genes:

| Gene | Both stats | Cpx | Met | Arc | Vanilla counterpart |
|---|---|---|---|---|---|
| `HDS_AbyssalAdaptation_Partial` | 0.45 | 1 | -1 | - | `VacuumResistance_Partial` |
| `HDS_AbyssalAdaptation_Total` | 1.0 | 3 | 0 | 1 | `VacuumResistance_Total` |

**Gotchas**

- Carry the shared `exclusionTags` entry `HDS_AbyssalAdaptation` if yours should not stack with them. There is no prerequisite between the two, on purpose. When a pawn carries both, vanilla's override rule decides: a xenogene beats an endogene, and of two of the same kind the one with the lower `displayOrderInCategory` wins. Total is listed first (10, Partial 20), so it beats Partial of the same kind.
- `statOffsets` **add**. To lift a species from 0.50 to 0.75, declare `0.25`.
- Genes move oxygen **and** pressure together, unlike the vacuum rule which only ever grants air.
- `statOffsets` is drawn by RimWorld itself, so your numbers show in the gene tooltip and xenotype editor. Doing it in code leaves the tooltip empty.

---

## Aquatic species

One stat on the **race ThingDef** decides whether anything - animal or humanlike - survives down
here, and it is the same one a colonist's dive gear supplies. Never a PawnKindDef.

| Stat | Default | Means |
|---|---|---|
| `HDS_DeepseaResistance` | `0` | how much of the deep sea its body shrugs off. Exactly `1.0` is "this species belongs in water at any depth"; below that it is safe down to the zone its rating covers and suffers deeper |

```xml
<ThingDef ParentName="AnimalThingBase">
  <defName>AF_ReefEel</defName>
  <label>reef eel</label>
  <statBases>
    <HDS_DeepseaResistance MayRequire="horizons.deepsea">0.50</HDS_DeepseaResistance>
  </statBases>
</ThingDef>
```

It defaults to `0`, so a land animal that wanders onto an ocean map suffocates without any list
naming it. That is the whole "may this live underwater" gate: no tag, no blacklist, nothing else to
declare.

Deepsea exposure climbs to `1.0` on both channels and **never plateaus**. Protection scales the
*rate* and nothing else, exactly as `VacuumResistance` does in Odyssey: `0.9` means the creature
takes ten times as long to die, not that it survives. Only a full `1.0` stops a channel outright.

For animals that is a binary question, so it is answered once and up front rather than by a ceiling.
`ToleratesZone` clears a creature whose rating leaves a zone harmless, and a cleared creature is
skipped by the hazard layer entirely - the same shape as vanilla's `HarmedByVacuum`. It is the same
predicate the spawn gate uses, so what may spawn in a zone and what survives it cannot drift apart.
The zone term in it is the pressure load `0.125 / 0.225 / 0.50 / 0.75 / 1.0` by depth, which is why
a shallow-water mammal needs far less resistance than an abyssal fish.

The resistance that keeps a creature comfortable in its deepest zone, next to the plant column for
comparison:

| Deepest zone it is listed for | An animal needs | A plant needs |
|---|---|---|
| Sunlight | anything above `0` | `0.125` |
| Twilight | `0.34` | `0.225` |
| Midnight | `0.71` | `0.50` |
| Abyssal | `0.81` | `0.75` |
| Hadal | `0.86` | `1.0` |

Why the two columns differ, and the copy-paste snippets for both, are in
[What a zone asks for](#what-a-zone-asks-for).

**How it swims is a separate, vanilla field.** The stats decide survival, `race.waterCellCost`
decides pathing. HDS reports flooded cells to the pathfinder as water, so vanilla's per-pawn water
cost applies on our maps as well:

```xml
<race>
  <waterCellCost>1</waterCellCost>
</race>
```

`1` is a swimmer and water costs it nothing, `10` is a wader (vanilla gives that to bears and
sheep), and leaving the field out means the pawn pays the plain terrain cost and has no reason to
prefer or avoid water at all. Anything you ship at full oxygen wants the `1`. A Biotech
`GeneDef.waterCellCost` wins over the race value, and the number feeds both halves at once - it
picks the route and it pays the move ticks.

HDS adds exactly one thing to that: a cell the flood sim reports as wet answers with the pawn's own
water cost, so a breached hull costs a swimmer what a real water tile costs it. Nothing multiplies
`MoveSpeed`, here or anywhere else - slow water is vanilla's path cost, not a stat.

**Gotchas**

- This is about **survival**, not spawning. Where an animal appears is [Animals](#animals), and
  neither half implies the other: an unlisted species survives fine and never turns up, a listed one
  without the stats spawns and then suffocates.
- It must stand **on the def**. A pawn reading 100% oxygen at runtime (insect, drone, Anomaly entity) is still not an aquatic species.
- `race.waterCellCost` is never read as a survival signal. It marks surface swimmers, and a duck that paddles across a river still drowns at 4000 m.
- Submarine traders and visitors bring **no animals** at all, aquatic or not. The vehicle is the pack animal.

HDS patches the vanilla sea mammals itself in `DLC/Odyssey/Patches/HDS_Patch_AquaticRaceStats.xml` - seals, sea
lions, walruses and otters sit just above the harmless threshold with low pressure resistance, so a
colony can keep them on a shallow map and the deeper zones stay lethal for them. `docs/architecture/cross-mod-biomes.md`,
"Where the aquatic stat numbers come from", derives every value in that file.

### Species the sea cannot touch

A race on the immunity whitelist ignores depth hazards - no oxygen channel, no pressure channel, no
drowning. `deepestZone` says how far down that holds: leave it out and the race is untouchable
anywhere, name an ocean zone biome and the hazards start in the zone below it. HDS ships the vanilla
and Odyssey insectoids immune down to the twilight zone, so they shrug off the first 1000 m and then
take the ordinary flesh hazards like anything else.

Anomaly entities are immune everywhere without a whitelist entry - anything vanilla counts as
`RaceProperties.IsAnomalyEntity` is covered in code. Shamblers and other mutants are humanlike and
are not: they need sealing gear like a colonist.

This is a **whitelist, not a rule about insects**: your own insectoid is not immune until it is
written down. Ship your own def and it merges with ours, exactly like the other whitelists.

```xml
<HDS_HazardImmuneRaceWhitelistDef>
  <defName>MyMod_HazardImmuneRaces</defName>
  <immuneRaces>
    <li>
      <race>AF_TrenchMite</race>
      <deepestZone>HDS_Underwater_Abyssal</deepestZone>
    </li>
    <li>AF_VoidCrawler</li>
  </immuneRaces>
</HDS_HazardImmuneRaceWhitelistDef>
```

**Gotchas**

- Entries are **race ThingDef** defNames, not PawnKindDefs, and they are compared literally. A typo
  is silently ignored - there is no log line.
- `deepestZone` is an **ocean zone biome** defName (`HDS_Underwater_Sunlight`, `_Twilight`,
  `_Midnight`, `_Abyssal`, `_Hadal`), the same names the depth tolerance extension takes. A name
  that resolves to nothing logs a warning and leaves the race immune everywhere.
- Two defs listing the same race keep the **deepest** of the two ceilings.
- Immune is not aquatic. The pawn reads 100% on the stat, but it is not a sea creature and
  nothing spawns it in the ocean for you - that is [Animals](#animals).
- It covers the pawn, not its corpse. A corpse rots and deteriorates by the ordinary submerged
  rules whatever the race was.

---

## Your own depth hazard

Any HediffDef can be depth-scaled. HDS applies, scales and removes severity every ~250 ticks; stages are yours.

HDS drives `severity`. Your `stages` decide what each severity level does - ordinary RimWorld. The
`HediffCompProperties_SeverityPerDay` comp is **required**: HDS has no recovery rate of its own, so
without it the hediff never heals.

```xml
<HediffDef>
  <defName>AF_AbyssalDread</defName>
  <label>abyssal dread</label>
  <hediffClass>HediffWithComps</hediffClass>
  <isBad>true</isBad>
  <comps>
    <li Class="HediffCompProperties_SeverityPerDay">
      <severityPerDay>-0.50</severityPerDay>
    </li>
  </comps>

  <modExtensions>
    <li Class="horizons.deepsea.Defs.HediffUnderwaterHazardExtension">
      <depthThreshold>600</depthThreshold>
      <severityPerCheck>0.012</severityPerCheck>
      <maxSeverityDepth>2500</maxSeverityDepth>
      <maxSeverity>0.80</maxSeverity>
      <protectionSource>Oxygen</protectionSource>
    </li>
  </modExtensions>
</HediffDef>
```

What those numbers do: nothing above 600 m. Below it severity climbs by 0.012 per check, reduced by
the diver's oxygen gear, and the climb tops out at 2500 m where it caps at 0.80 - so depth alone
never reaches full severity. Back above 600 m the hediff is removed; otherwise `severityPerDay`
walks it down.

| Field | Type | Default | Meaning |
|---|---|---|---|
| `depthThreshold` | `float` | `0` | metres before it activates. Below it the hediff is removed |
| `severityPerCheck` | `float` | `0.01` | added per check, scaled by `1 - protection`. Useful 0.005 - 0.05 |
| `maxSeverityDepth` | `float` | `200` | depth at which `maxSeverity` is reached |
| `maxSeverity` | `float` | `1.0` | hard cap regardless of depth |
| `protectionSource` | `enum` | `None` | `None` / `Oxygen` / `Pressure` |
| `individualSensitivity` | `FloatRange` | `1~1` | per-pawn susceptibility, rolled once and stable for life. Scales rate **and** cap |
| `invertProtection` | `bool` | `false` | flips the protection into the **cause** of the hazard |

Thresholds are metres, not zones - see the [zone depth ranges](#the-five-zones). `600` starts the
example halfway into Twilight rather than at its top edge; `200` would make it bite on every
Twilight map.

**Gotchas**

- **Ship a negative `severityPerDay` comp.** HDS has no recovery number of its own; without it the hediff never heals.
- `severityPerCheck` is a **net** rate. While exposed, HDS adds your `severityPerDay` back on top. Do **not** pre-compensate.
- Severity above the current cap is walked down by `severityPerDay`, so a pawn carries the illness up with them. Without the comp it is hard-clamped instead.

---

## Dive gear sets for NPCs

No apparel defName is hardcoded in HDS. Every loaded set joins the pool raiders, site pawns and the Ideology ritual recruit draw from; `usableUnderwater` `false` is the opt-out.

```xml
<HDS_DiveGearSetDef>
  <defName>AF_DiveKit</defName>
  <label>my dive kit</label>
  <usableUnderwater>true</usableUnderwater>
  <fullProtection>true</fullProtection>
  <minTechLevel>Industrial</minTechLevel>
  <selectionWeight>1.0</selectionWeight>
  <apparel>
    <li>AF_Suit</li>
    <li>AF_Helmet</li>
  </apparel>
</HDS_DiveGearSetDef>
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `apparel` | `List<ThingDef>` | empty | the pieces. Typed references: a piece from a DLC or another mod needs `MayRequire` on its `<li>` |
| `usableUnderwater` | `bool` | `true` | `false` keeps the set out of the NPC pool |
| `fullProtection` | `bool` | `true` | claims the set reaches 1.0 / 1.0. Verified at startup, see below |
| `selectionWeight` | `float` | `1.0` | relative weight in the pool |
| `minTechLevel` | `enum TechLevel` | `Undefined` (= no bound) | `Neolithic`, `Medieval`, `Industrial`, `Spacer`, ... |
| `maxTechLevel` | `enum TechLevel` | `Undefined` (= no bound) | upper bound, same values |

A set is always applied **whole**, and its protection comes from the pieces' own stats, not from this def. `fullProtection` is verified at startup: pieces that fall short of 1.0 / 1.0 produce a config error naming the real numbers, and the set is never handed out. Pawns already sealed by a race, a gene or their own gear are skipped.

**Starting colonists in a set.** A scenario of your own can dress its starting pawns in any set with the HDS scenario part; it is a vanilla pawn modifier, so `context` and `chance` work as usual:

```xml
<li Class="horizons.deepsea.Colony.ScenPart_HDS_StartInDiveGear">
  <def>HDS_StartInDiveGear</def>
  <context>PlayerStarter</context>
  <chance>1</chance>
  <gearSet>HDS_DiveGearSet_Modern</gearSet>
</li>
```

`HDS_Scenario_OceanFloor` ("Sunken landing") is the worked example.

---
---

# World content

## Animals

There is no HDS def for this. A zone's `wildAnimals` list **is** the whitelist: an animal spawns on
an ocean-floor map if, and only if, some BiomeDef there names it. Patch the zone you want.

```xml
<Patch>
  <Operation Class="PatchOperationAdd">
    <xpath>Defs/BiomeDef[defName="HDS_Underwater_Twilight"]/wildAnimals</xpath>
    <value>
      <li><animal>AF_LanternFish</animal><commonality>2.0</commonality></li>
      <li MayRequire="nessie.deepwaterfish"><animal>DWF_Hatchetfish</animal><commonality>1.1</commonality></li>
    </value>
  </Operation>
</Patch>
```

That is vanilla `BiomeAnimalRecord`, nothing of ours. The five zone defNames are in
[The five zones](#the-five-zones).

**What HDS derives instead of asking you**

| Used for | Read from |
|---|---|
| Predator Activity pool | `race.predator` |
| Migrating Fish Swarm pool | everything on the list that is not a predator |
| Manhunter pack candidates | the same zone list |
| Group size | `PawnKindDef.wildGroupSize` |
| How much spawns | `animalDensity` on the zone BiomeDef |

There is no `predator`, `schooling` or `aquatic` field to set, and no per-animal spawn
extension. Set `canArriveManhunter false` on your PawnKindDef if you do not want
manhunter packs.

Cross-mod work goes in one folder per target mod under `Mod/HorizonsDeepsea/Mods/`, gated in
`LoadFolders.xml`; the folder only loads when that mod is active, so `MayRequire` inside it is
belt and braces.

Being on that list only gets a creature **spawned**. Whether it then survives the depth is the
stat in [Aquatic species](#aquatic-species) - separate machinery, and neither implies the other.

---

## Plants, terrain, rocks, ores

All four are vanilla `BiomeDef` fields now. Patch the zone, the same way you would patch any biome:

| What | Field | Notes |
|---|---|---|
| Plants | `wildPlants` | `<li><plant/><commonality/></li>` |
| Terrain | `terrainsByFertility` | `<li><terrain/><min/><max/></li>`, plus `terrainPatchMakers` |
| Rocks | `extraRockTypes`, `forceRockTypes` | plain `ThingDef` lists |
| Diseases | `diseases` | `<li><diseaseInc/><commonality/></li>` |

```xml
<Patch>
  <Operation Class="PatchOperationAdd">
    <xpath>Defs/BiomeDef[defName="HDS_Underwater_Sunlight"]/wildPlants</xpath>
    <value>
      <li><plant>AF_SeaFan</plant><commonality>1.5</commonality></li>
    </value>
  </Operation>
</Patch>
```

Cluster radius comes from `plant.wildClusterRadius` on your plant def, and whether a plant is
**sowable** comes from `plant.sowTags` on your plant def. You never restate either in a list.

### Ore veins and rock density

The two things vanilla has no field for live on `BiomeUnderwaterExtension`, next to `zones`:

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

`rareRocks` seeds mineral lumps; ordinary stone comes from `extraRockTypes` above.

Whole-zone geology is a naming convention rather than an API: the GenStepDefs
`HDS_GenStep_Rocks_<Zone>`, with `<Zone>` one of `Sunlight`, `Twilight`, `Midnight`, `Abyssal`,
`Hadal`, run on every map of that zone. Patch those and you have changed the seabed for all of them
at once. Ore deposits are not per zone: every `HDS_MapFeatureDef` with `spawnType` `Ore` is scattered
on every sea-floor map by `HDS_GenStep_OresDispatcher`, so a new deposit is one more such def.

---

## How much life a zone holds

Registering species says **what** can spawn, never **how much**. Any number of mods can widen a
zone's pool without any of them raising how much life it holds, because both quantities are vanilla
`BiomeDef` fields on the zone:

| Field | Unit |
|---|---|
| `animalDensity` | ecosystem weight per 10 000 cells. Vanilla fills to a total `ecoSystemWeight`, so this is **biomass, not headcount** |
| `plantDensity` | share of cells. `1.00` = 10 000 plants per 10 000 cells (vanilla Grasslands) |

What the five zones ship:

| Zone | `animalDensity` | `plantDensity` |
|---|---|---|
| Sunlight | 1.7 | 0.07 |
| Twilight | 1.3 | 0.014 |
| Midnight | 0.8 | 0.0045 |
| Abyssal | 0.5 | 0.0015 |
| Hadal | 0.5 | 0.0022 |

Do not compare these to vanilla biomes (TropicalSwamp 6.50, Grasslands 3.70) without correcting for
body size: a muffalo is 1.1 and a guppy 0.2, so the same density buys several times as many fish.
When you add a fish, give its `PawnKindDef` the `ecoSystemWeight` vanilla gives an animal of the
same `baseBodySize`: about 0.2 below 0.25, 0.3 up to 0.45, 0.5 up to 1.5, 1.0 above.
The derivation and the real-ocean depth curve behind the numbers are in `1_HDS_BiomeDef_Sunlight.xml`.

---

## Underwater crops

There is **one** growing zone, vanilla's. HDS does not add a second designator. What it changes is
*which plants that zone offers*, and it decides that per cell rather than per map.

A cell is **exposed** when the room it sits in is flooded or still carries a pressure or oxygen
hazard - that is `HDS_RoomEnvironmentState` from `HDS_RoomEnvironmentCalculator`, the same
state the pawn hazards read. A sealed, drained, pressurised, oxygenated room is *not* exposed, and
inside it vanilla farming works unchanged: potatoes, rice, healroot, anything the fertility of the
floor carries.

Outside such a room the zone only offers plants that are on the zone's `wildPlants` list **and**
carry `sowTags`. Everything else is filtered out of the plant menu.

| Situation | What the player gets |
|---|---|
| Zone in a sealed, safe room | full vanilla plant list |
| Zone open to the sea | only that zone's sowable plants |
| Zone open to the sea, set to a plant that is not sowable there | **allow sowing** is forced off and greyed out, with the reason in the tooltip |
| Sealed again | the toggle comes back; the player's own setting was never overwritten |

The forced-off toggle is display and enforcement only - `Zone_Growing.allowSow` itself is left
alone, so a breach that is repaired does not cost the player their zone settings.

### Declaring a crop

| Where | What |
|---|---|
| Plant def | `plant.sowTags` containing `Ground` - this is what makes it a crop, in every biome that lists it |
| Plant def | `plant.sowResearchPrerequisites` - optional, enforced by vanilla; HDS adds no second research gate |
| Plant def | `plant.mustBePermanentDarknessToSow` - needs a permanent `GameCondition_NoSunlight`; HDS registers `HDS_NoDaylight` on Midnight-and-deeper and crust maps |
| Plant def | `plant.interferesWithRoof` - a hard refusal on any roofed cell, and Midnight downwards is roofed wall to wall |
| Plant def | `plant.fertilityMin` - keep it at or near 0, sea floor sand sits at 0.10 |
| Zone BiomeDef | an entry in `wildPlants` - which zones claim it |

Vanilla builds `AllWildPlants` from `CommonalityOfPlant > 0`, so a commonality of `0` removes the
plant from the menu entirely. Use a small commonality for something that should be farmable but
rare in the wild.

**Cross-mod crops belong on an HDS zone, not on the other mod's biome.** Add them as
`<li MayRequire="their.package.id">` entries to the zone's `wildPlants`. Patching *their* biome
instead makes HDS treat that biome's flora as its own, and from that moment every plant of theirs
that is not on the list dies on any flooded map of it - see [Surviving exposure](#surviving-exposure).

Vanilla refuses to *place* a growing zone below potato's `fertilityMin` 0.9. HDS lowers that bar on
its own maps to the lowest `fertilityMin` among the zone's declared crops, and only then - the rest
of vanilla's cell check (fogged, map edge, zone overlap, blocking things) still runs untouched.

### Surviving exposure

A plant standing in an exposed cell **stops growing at once and dies over about a day** through
vanilla's own dying channel (`Plant.CurrentDyingDamagePerTick`), so it shows up as *dying* in the
inspect pane and takes rot damage like a light-starved cave plant. The rate is scaled to the plant's
own `MaxHitPoints` so the day holds for a kelp frond and a coral head alike
(`HDS_EnvironmentConfig.ExposedPlantDeathDays`). Reseal the room in time and the plant recovers.

A plant is spared when any of these holds:

| Spared because | Meaning |
|---|---|
| `HDS_DeepseaResistance` | the plant's own depth rating in `statBases`, read against the map's zone; also what the dead-zone weather honours |
| `plant.treeCategory` is `Super` | the five special trees - anima, gauranlen, polux, harbinger, archean - and the `subplant` of any `CompProperties_SpawnSubplant` on one (anima grass, gauranlen moss). Derived from the vanilla flag, not from a list you can edit |
| listed in the zone's `wildPlants` | it belongs on this sea floor, wild or sown |
| sowable in any ocean zone | a declared deep-sea crop stays valid off its home zone |
| the biome has no plant list at all | HDS keeps its hands off maps it does not own |

The `Super` row is the one you cannot opt into by declaring something. `HDS_UnderwaterFlora` (in `Habitat/HDS_UnderwaterLife.cs`)
derives it from `plant.treeCategory` once after defs load, so a modded special tree that sets the
vanilla flag is covered automatically and one that does not is not. To make an ordinary plant of
yours survive open water, put it on the zone's `wildPlants` and give it `sowTags`.

The same list feeds `HDS_Hazard_DeadZone`, so a super tree is not picked off by dead-zone weather
either. What it does **not** buy is light: a super tree obeys `growMinGlow` like every other plant,
so a sapling below the sunlight zone still needs a lamp. Nor does it say anything about whether the
plant *needs* water, which is the next section.

### Needing water

Surviving open water is only half the question. The mirror of it is **needing** water, and a plant
answers yes to that when it stands in the `wildPlants` of any HDS depth zone **and** in the
`wildPlants` of no land biome. There is no field for it: the lists are the declaration, and a wild
entry is enough - `sowTags` play no part in it. A plant that both a depth zone and a land biome list
is dual-use and grows wet or dry.

| | |
|---|---|
| Who needs water | anything on a depth zone's `wildPlants` (`IsNativeToAnyOceanBiome`) that no land biome lists |
| Where it may be sown | a **submerged** cell (any flood water at all, threshold 0.01), or a cell carrying a `Building_PlantGrower`: a hydroponics basin brings its own medium and counts even in a dry, sealed room |
| What happens anywhere else | growth stops and the plant dies over `ExposedPlantDeathDays`, the same channel and the same day as exposure |

The question is asked of the **plant and the cell**, never of the map, so a single dry cell inside a
wet zone is skipped rather than sown, and a basin works on any floor. Only the dying half is gated
on the map being a registered underwater environment: a water plant does not wilt on a dry surface
map, it simply never reaches a plant menu there.

The two halves cover different ground, and a plant on a zone's list gets both at once:

| | `SurvivesExposure` | `NeedsWater` |
|---|---|---|
| Asks | may it stand in water? | must it? |
| Comes from | `HDS_DeepseaResistance` covering the map's zone, `treeCategory` `Super`, any zone's `wildPlants`, sowable in any zone | any zone's `wildPlants`, minus every plant a land biome lists |

So pick the recipe by what you want:

| I want | Do |
|---|---|
| A crop that only grows underwater | put it on the zone's `wildPlants` and give it `sowTags` - see [Declaring a crop](#declaring-a-crop) |
| Wild sea flora, never farmable | same list, no `sowTags` |
| A plant that grows wet **and** dry | keep it off every zone's `wildPlants` and give it `HDS_DeepseaResistance` in `statBases`. That is what spares it in open water without ever making it demand water. It will not spawn wild on the sea floor, because that is the same list. Rate it for the deepest zone it should survive: 0.125 sunlight, 0.225 twilight, 0.50 midnight, 0.75 abyssal, 1.0 hadal |

**Adding a land plant to a zone list keeps it a land plant.** A plant a land biome already lists
stays free of the water rule, so patching a vanilla flora block onto a zone makes it spawn on the sea
floor without making it demand water. A plant only a depth zone lists needs a wet cell or a basin
everywhere the mod applies; every sea plant HDS ships is on zone lists only and means it that way.

When sowing is refused, the reason the player reads says which rule spoke:

| Key | Refused because |
|---|---|
| `HDS.Farming.SowBlockedDry` | the plant needs water and no cell of the zone is wet or carries a basin |
| `HDS.Farming.SowBlockedExposed` | the plant does not survive exposure and the zone is open to the sea |
| `HDS.Farming.SowBlockedBiome` | an HDS plant off its own zone. Your plants are never refused for this reason - the check only looks at defs from the HDS package |

### Reading it back

All static, safe after defs load, on `horizons.deepsea.Defs.HDS_BiomeContent`:

| Method | Answers |
|---|---|
| `IsSowableInBiome(ThingDef, string biomeDefName)` | is this plant a crop of that zone? |
| `IsSowableAnywhere(ThingDef)` | cheap "belongs in water" test |
| `IsNativeToAnyOceanBiome(ThingDef)` | is it on any depth zone's plant list? It needs water only if no land biome lists it too - see [Needing water](#needing-water) |
| `IsNativeToBiome(ThingDef, string biomeDefName)` | is it on that zone's plant list at all? |
| `HasPlantList(string biomeDefName)` | does that biome have flora HDS knows about? |
| `LowestSowableFertilityMin(string biomeDefName)` | lowest `fertilityMin` among that zone's crops |
| `AnimalsForBiome` / `PredatorAnimalsForBiome` / `NonPredatorAnimalsForBiome` | the zone's `PawnKindDef`s, already filtered |

`horizons.deepsea.Habitat.HDS_UnderwaterCrops` wraps all of it against a live map, and
`HDS_SubmergedCellUtility.IsSubmerged(map, cell)` still tells flooded floor from a drained room.

### What ships

| Plant | Zones | Yield | Gate |
|---|---|---|---|
| `HDS_Plant_Kelp` | Sunlight, Twilight | 8 `HDS_RawKelp`, raw-edible | none - the starting sea-floor food crop |

The seven corals are wild scenery only: no `sowTags` and no `harvestedThingDef`, so they never reach
a growing zone and a cut coral leaves nothing behind.

`HDS_Plant_Seagrass` is unsowable in the same way, but it is not scenery: it carries `Nutrition` with
an empty `<ingestible />` the way vanilla moss does, so grazing fauna feed on it. It spawns only in
the Sunlight zone (`HDS_DeepseaResistance` 0.125, weight 2.5 in `wildPlants`) and only on a floor
of at least `fertilityMin` 0.05, which keeps the meadows on sand and soil instead of on bare rock.

---

## Making your plant regrow

Vanilla compares the cell's **current** temperature against the plant's growth range. In the shallow zones that passes by itself.

Water temperature is built from **depth and latitude** together (`OceanTemperature` in `Ocean/`): a sunlit reef runs from about 30 degrees in the tropics down to the freezing point inside the polar circle; from Midnight down every map reads 4 to 1.5 degrees wherever it lies. A Cold Current drives the map to -20 degrees, a Hot Current the other way; plants go leafless and `dieIfLeafless` ones die, exactly as on the surface.

The per-species check happens once at startup and has no tile to ask, so it judges against the zone's **reference** temperature (20 / 8 / 4 / 2 / 1.5 degrees):

| Your plant needs | Or it is rejected because |
|---|---|
| `plant.growMinGlow` at or below the zone's daylight glow (0.90 / 0.50 / 0.40 / 0.30 / 0.20), or `cavePlant true` | the zone never gets that bright |
| not `plant.dieIfLeafless`, if the zone is colder than the leafless threshold | it would go leafless and die |

A rejected plant is not lost: HDS's own spawner still places it at a fixed growth stage, it just never regrows. Set `growMinGlow` to 0 if you want it back.

## Diseases

`BiomeDef.diseases`, vanilla, same as any biome:

```xml
<Patch>
  <Operation Class="PatchOperationAdd">
    <xpath>Defs/BiomeDef[defName="HDS_Underwater_Abyssal"]/diseases</xpath>
    <value>
      <li><diseaseInc>AF_Disease_PressureBends</diseaseInc><commonality>40</commonality></li>
    </value>
  </Operation>
</Patch>
```

`commonality` is vanilla's scale: 100 = as likely as flu in a temperate forest. You contribute
**which**, never **how often** - `diseaseMtbDays` lives on the zone BiomeDef (55 / 70 / 85 / 100 /
120 by depth). HDS deliberately ships no insect-vector and no livestock diseases. Worth matching.

---

## Tell HDS how a terrain behaves as water

One extension answers every terrain question HDS asks: is it water, how deep, may HDS spawn things on it. Works for terrain you own and, by patch, for terrain you do not.

```xml
<TerrainDef>
  <defName>AF_AbyssalOoze</defName>
  <modExtensions>
    <li Class="horizons.deepsea.Defs.TerrainWaterExtension">
      <depth>Deep</depth>
      <category>Ocean</category>
      <depthFraction>0.95</depthFraction>
    </li>
  </modExtensions>
</TerrainDef>
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `blocksContent` | `bool` | `false` | keeps every HDS spawner off this terrain |
| `depth` | `HDS_WaterDepth?` | derived | `None` / `Shallow` / `ChestDeep` / `Deep` |
| `category` | `WaterCategory?` | derived | `Lake` / `River` / `Ocean`, picks the dive target's map generator |
| `depthFraction` | `float?` | derived | 0..1, how submerged a pawn standing in it counts as |

Every field except `blocksContent` is nullable and **omitting it means "derive it"**. You only declare what HDS would get wrong.

**How derivation works, so you know when you need an override**

- **Water at all**: `waterBodyType != None`, or `takeSplashes`, or one of the `Water` / `Ocean` / `River` tags.
- **`Deep`**: `passability` is `Impassable`, or `pathCost >= 200`.
- **`Shallow`**: it carries the `ShallowWater` affordance.
- **`ChestDeep`**: water, and neither of the above.
- **`category`**: the `Ocean` / `River` tag, else `Saltwater` reads as `Ocean`, else `Lake`.

**Gotchas**

- **A re-declared `<tags>` list replaces the parent's, it does not extend it.** This bites derivation both ways: `WaterOceanDeep` loses the inherited `Water` tag that way, and your own `ParentName="WaterDeepBase"` terrain loses it too if you declare tags of your own. Add `<li>Water</li>` back, or set `depth` explicitly.
- The same applies to `<affordances>`. Dropping `ShallowWater` from a shallow terrain makes it derive as `ChestDeep`, which makes it divable. HDS patches `WaterMovingShallow` and `ToxicWaterMovingShallow` for exactly this reason.
- `ChestDeep` **is divable** but does not put a pawn in the swimming pose. Wading and diving are different questions.
- The other way to opt a terrain out of content is to declare no affordance beyond Walkable, the way the abyss brink does. That only works for terrain you own; `blocksContent` also covers vanilla terrain such as Marsh.
- This extension only describes how a terrain *behaves*. Where a terrain is **generated** is `terrainsByFertility` on the zone BiomeDef.

---

## Landmarks on a map

Attach to the **zone BiomeDef**, normally by patch:

```xml
<Operation Class="PatchOperationAddModExtension" MayRequire="horizons.deepsea">
  <xpath>Defs/BiomeDef[defName="HDS_Underwater_Twilight"]</xpath>
  <value>
    <li Class="horizons.deepsea.Defs.HDS_DeepLandmarkConfigExtension">
      <spawnChance>0.15</spawnChance>
      <maxClustersPerMap>2</maxClustersPerMap>
      <landmarks>
        <li>
          <thingDefName>AF_SunkenBuoy</thingDefName>
          <weight>1.0</weight>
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
| `spawnChance` | `float` | `0.15` | per-map probability that any cluster spawns |
| `maxClustersPerMap` | `int` | `1` | separate placements per map |
| `landmarks` | `List<HDS_LandmarkEntry>` | empty | the entries below |
| `landmarks` `>` `thingDefName` | `string` | *(required)* | missing defs skipped with a dev log line |
| `landmarks` `>` `weight` | `float` | `1.0` | relative selection weight |
| `landmarks` `>` `minCount` / `maxCount` | `int` | `1` / `1` | cluster size range |

**Where it runs.** The gen step `HDS_GenStep_ZoneLandmarks` (order 955, after vents and sunken
cargo, before sealed vaults) is part of the `HDS_Underwater_Ocean`, `HDS_Underwater_Lake` and
`HDS_Underwater_FactionBase` generators. River maps and crust maps get no zone landmarks. The
extension is read from the map's content biome first and from its canonical zone biome second, so a
cross-mod biome without its own block inherits the zone's list.

**How a cluster is placed.** Per map: one roll against `spawnChance`, then 1 to `maxClustersPerMap`
clusters. Each cluster picks one entry by `weight`, finds a centre away from the map edge, and puts
`minCount`..`maxCount` copies within 5 cells of it. Every occupied cell must be standable, free of
buildings, outside the abyss drop, on terrain that allows content, and clear of used rects, landing
blockers and layout sketches. A placed landmark claims its rect in `MapGenerator.UsedRects`, so later
steps (sealed vaults) do not build on top of it.

**Rules for entries.**

- `thingDefName` must name a non-pawn `ThingDef`. A pawn race (`Mech_*`, an animal) is skipped: a
  race def spawned through `ThingMaker` is a broken pawn.
- A name that does not resolve is skipped silently (dev log only), so entries for DLC or optional
  mods need no `MayRequire`.
- Entries with `weight` 0 or less are ignored. A stuff-made def gets its default stuff.

---

## Landmarks on the world map

Odyssey `LandmarkDef`s are whitelisted during world generation, or they never reach the sea floor.
Landmarks exist only with Odyssey: vanilla's `WorldGenStep_Landmarks` returns at once without it,
so a landmark def of yours belongs behind `MayRequire="Ludeon.RimWorld.Odyssey"` or in your own
Odyssey load folder. The HDS seabed-feature mutators do not depend on it - see "Running without
Odyssey" in `docs/architecture/compatibility.md` for how they reach the sea floor then.

```xml
<Defs>
  <HDS_OceanLandmarkWhitelistDef>
    <defName>AF_OceanLandmarks</defName>
    <allowedLandmarks>
      <li>AF_Landmark_HydrothermalField</li>
    </allowedLandmarks>
  </HDS_OceanLandmarkWhitelistDef>
</Defs>
```

`allowedLandmarks` is `List<string>` of `LandmarkDef` defNames - a typo is silently ignored.

### A map feature for certain zones, without a landmark

Give a `TileMutatorDef` an `HDS_ZoneMutatorExtension` and HDS places it itself, after the zones are
known, on landmark-free ocean-floor tiles of the zones you name. Works with and without Odyssey.

```xml
<Defs>
  <TileMutatorDef>
    <defName>AF_Mutator_SpongeGarden</defName>
    <label>sponge garden</label>
    <description>Glass sponges cover the sea floor here.</description>
    <extraGenSteps>
      <li>AF_GenStep_SpongePatches</li>
    </extraGenSteps>
    <modExtensions>
      <li Class="horizons.deepsea.Defs.HDS_ZoneMutatorExtension">
        <zones>
          <li>HDS_Underwater_Twilight</li>
        </zones>
        <chancePerTile>0.1</chancePerTile>
      </li>
    </modExtensions>
  </TileMutatorDef>
</Defs>
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `zones` | `List<BiomeDef>` | empty | the five `HDS_Underwater_*` zone biomes. A cross-mod sub-biome counts as the zone it stands in |
| `chancePerTile` | `float` | `0` | chance per eligible tile. `0` or no zones = never placed |

**Gotchas**

- A tile gets at most one mutator owned by HDS: a tile that already has an HDS feature or a landmark is skipped, and the mutators are tried in database order, first hit wins. The check is `HDS_ModIdentity.IsOurs`, so your own mutators do not block each other.
- World state: only worlds generated after your mod is added get it.
- Leave `chanceOnNonLandmarkTile` at `0`. Vanilla rolls that before the zones exist and cannot tell Sunlight from Hadal.
- For plant patches use `horizons.deepsea.MapGen.GenStep_HDS_FloraPatches` (`countPer10kCellsRange`, `minSpacing`, `densityByDistance`, `floraToScatter`, `minDepthMeters` / `maxDepthMeters`, `seedPart`). For rock, `GenStep_Underwater_RockClusters` with `zoneFeatureClusters` `false` and your own `seedPart`.

---

## Gen steps: where they may run

**Do not put a structure gen step in a `MapGeneratorDef`** - it runs on *every* map that generator produces.

| Source | Runs when |
|---|---|
| `MapGeneratorDef.genSteps` | always |
| `TileMutatorDef.extraGenSteps` | the tile carries that mutator |
| `BiomeDef.extraGenSteps` | the map has that biome |
| `GenStepDef.linkWithSite` | the map's site carries that `SitePart` (quest content) |

So attach content to a mutator, and the mutator to a landmark:

`workerClass` is optional: `TileMutatorDef.Worker` returns null without one, and every vanilla call
site uses `Worker?`. The `LandmarkDef` also has to be whitelisted, see
[Landmarks on the world map](#landmarks-on-the-world-map), or it never reaches the ocean layer.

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

`GenStep_HDS_Vanilla` (wrapper that runs a vanilla GenStep on the sea floor with the dry-tile and gen-step scopes) adds these fields:

| Field | Type | Default | Meaning |
|---|---|---|---|
| `chance` | `float` | `1.0` | probability, from the seeded generation random - stable per map seed |
| `minDepthMeters` / `maxDepthMeters` | `float` | unbounded | the step is skipped outside the band. This is how ruins stay out of Hadal: no material survives 320 times the 15 m column, so a ruin generated there would collapse by itself |
| `pressureRatedStuff` | `bool` | `false` | while the inner step runs, any stuff it picks that the map depth would break is swapped for the cheapest one that holds. Stuffable things only, and only when vanilla's own pick fails the zone |

**Gotchas**

- All four sources work underwater: `map.TileInfo.Mutators` resolves per layer, and vanilla's `WorldGenStep_Mutators` runs per layer.
- Vanilla's `AncientQuarry`, `AncientRuins`, `AbandonedColony*` mutators are useless as a hook here - no `chanceOnNonLandmarkTile`, and their landmarks are not whitelisted.
- HDS ships site parts only for its own quest chains (`HDS_SitePart_KeplerSurvivor`, `HDS_SitePart_KeplerStation`, `HDS_SitePart_KeplerAnchor`, `HDS_SitePart_WreckHunterStation`); other quest sites reach the sea floor with their vanilla parts, see [Quest sites on the sea floor](#quest-sites-on-the-sea-floor). A `linkWithSite` step only runs on a site map, never on a plain dive. Vanilla's `GenStep_GravshipWreckage` dereferences `parms.sitePart` without a null check.

---

## Seabed shapes

A depth zone says how deep a map is. What that map *looks* like - open plain, kelp forest, trench,
wreck field - is a **`TileMutatorDef`**, vanilla's own mechanism, and HDS adds nothing to it.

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

Then whitelist it, or HDS drops it again:

```xml
<Operation Class="PatchOperationAdd">
	<xpath>Defs/HDS_OceanMutatorWhitelistDef[defName="HDS_OceanMutators_Default"]/allowedMutators</xpath>
	<value>
		<li>AF_Mutator_UrchinBarren</li>
	</value>
</Operation>
```

That whitelist is the one HDS-side gate. `HDS_OceanMutatorWhitelistDef` decides which mutators may
sit on an ocean-floor tile at all - vanilla ships plenty that make no sense down there. A mutator a
**landmark** requires (`mutatorChances` with `Required="True"`) passes without an entry.

| Want | Field |
|---|---|
| appears at random on plain tiles | `chanceOnNonLandmarkTile` |
| only in certain depth zones | `biomeWhitelist` / `biomeBlacklist` |
| runs your gen steps | `extraGenSteps` |
| suppresses a step HDS would run | `preventGenSteps` |
| more or fewer animals/plants | `animalDensityFactor`, `plantDensityFactor` |
| extra flora on top of the biome's | `additionalWildPlants` |
| named and drawn on the world map | bind it to a `LandmarkDef` |

The last row is the reason to prefer this over anything HDS-specific: a shape bound to a landmark
gets an icon, a generated name and a tooltip on the planet view, and the player can see it before
committing to the dive.

Three gen steps ship for reuse, all usable from any `GenStepDef` of yours:

| GenStep | Fields |
|---|---|
| `GenStep_Underwater_SeabedVegetation` | `keepFraction` thins existing plants |
| `GenStep_Underwater_ScatterSeabedThings` | `thingDefs` (`<DefName>weight</DefName>`), `prefixes`, `countPer10kCells`, `countByDepth` |
| `GenStep_Underwater_SealedVault` | `loot` (`<DefName>weight</DefName>`), `countPer10kCells`, `countByDepth`, `maxPerMap`, `interiorSize`, `lootCellFraction`, `wallDefName`, `doorDefName`, `floorDefName` |

The weighted tables are vanilla `List<ThingOption>`: one element per def, named after the def, the
weight as its text. A def from an optional mod takes `MayRequire` on its own element; a name that
resolves to nothing is a load-time cross-reference error for that entry only.

---

## Where loot belongs

Anything a pawn can open - a sealed crate, a safe, a supply pallet, a hermetic crate - does not go
on the open sea floor. Scattering it there is a reward for walking, not for surviving: the sea floor
is already reachable the moment the map exists, so the crate is free. The rule is one line long:

> **An openable container spawns inside a sealed, dry room, never on the seabed.**
> Broken and empty scenery - rusted crates, pipes, cranes, slag - stays outside.

`GenStep_Underwater_SealedVault` is the tool. It stamps a small pressure vault on free, flat sea
floor: a ring of `HDS_AncientVaultWall`, a constructed roof, one `HDS_AncientVaultDoor`, and the loot
inside. The vault is registered as a dry vault with `MapComponent_SurfaceApertures`, which is what
keeps the flood sim from filling it the way it fills every other sealed ruin room. The result is a
breathable air pocket at depth - and hacking the blast door open is what lets the sea in.

```xml
<GenStepDef>
  <defName>AF_GenStep_MyVault</defName>
  <order>966</order>
  <genStep Class="horizons.deepsea.MapGen.GenStep_Underwater_SealedVault">
    <minDepthMeters>2500</minDepthMeters>
    <countPer10kCells>0.35</countPer10kCells>
    <maxPerMap>2</maxPerMap>
    <interiorSize>3~6</interiorSize>
    <lootCellFraction>0.45</lootCellFraction>
    <loot>
      <AncientSafe MayRequire="Ludeon.RimWorld.Odyssey">1.0</AncientSafe>
      <AF_SealedLocker MayRequire="Author.OtherMod">0.5</AF_SealedLocker>
    </loot>
  </genStep>
</GenStepDef>
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `loot` | `List<ThingOption>` | empty | `<DefName>weight</DefName>` per entry; an empty table skips the step |
| `countPer10kCells` | `float` | `0.35` | vaults per 10k cells, rounded randomly |
| `countByDepth` | `SimpleCurve` | none | multiplier over map depth in metres |
| `maxPerMap` | `int` | `2` | hard cap after the area maths |
| `interiorSize` | `IntRange` | `3~5` | interior edge length per axis; keep it at 6 or under so the roof stays supported |
| `lootCellFraction` | `float` | `0.45` | share of interior cells to fill |
| `minDepthMeters` / `maxDepthMeters` | `float` | unbounded | depth band, same meaning as on the other steps |
| `wallDefName` / `doorDefName` / `floorDefName` | `string` | `HDS_AncientVaultWall` / `HDS_AncientVaultDoor` / `AncientConcrete` | swap in your own shell |

Placement needs the whole footprint plus a one-cell approach ring to be free, standable, `Heavy`-
affordance terrain, clear of apertures, used rects and the player start spot. If no spot passes in
60 tries the step places nothing and says so in the dev log - it never forces a vault.

---

## Your own biome

One extension, one question: which depth zones may my biome claim sea-floor tiles in? How a map of
it is *shaped* is a separate matter and belongs to [Seabed shapes](#seabed-shapes).

### Claiming sea-floor tiles

One field is the whole wiring. Without it a map falls back to Sunlight: wrong pressure, lighting and
gen steps.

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
| `zones` | `List<OceanZone>` | *(none)* | `Sunlight`, `Twilight`, `Midnight`, `Abyssal`, `Hadal`. Depth, hazards, lighting and the `HDS_GenStep_*_<Zone>` lookups all follow from the first entry. Empty = never picked, but the rest of the extension still applies |
| `weight` | `float` | `1.0` | a switch, not a share: `0` or less opts your biome out, any positive value behaves the same |

**Your biome claims the sea floor under its own surface tiles.** HDS reads the surface tile above
each ocean tile, and if that tile's biome names the zone being written, that biome is written below.
Nothing else can claim the tile, and where the surface biome names no zone the tile keeps the plain
HDS zone biome. So a reef coast has your reef beneath it, and a tile in the open ocean does not.

That means your `BiomeWorker` decides your sea floor after all - it just runs where it was written to
run, on the surface layer. HDS never calls it with an ocean tile, so there is no elevation offset to
guess: the ocean layer's `Tile.elevation` is seabed depth, not height above sea level, and a land
worker reading it would reject every tile.

A biome that is only meant to exist under water, with no surface tiles of its own, is not placeable
this way. Say so in an issue rather than working around it - the hook for that is not built yet.

Which biomes are registered per zone is readable from the `BiomeUnderwaterExtension` on each biome:
its `zones` list and its `weight`.

### Adopting a surface biome

A biome written for land brings a `wildAnimals` list full of things that cannot breathe under water.
HDS drops those automatically: on an adopted biome, anything without `HDS_DeepseaResistance` is filtered
out. Nothing to configure, and a biome built for the sea in the first place is unaffected because a
depth zone's own list is taken as curated.

When the automatic filter is not enough, the extension takes lists. Whitelist **or** blacklist per
channel, never both - declaring both is a config error:

| Field | Type | Meaning |
|---|---|---|
| `animalWhitelist` / `animalBlacklist` | `List<PawnKindDef>` | override which of the biome's animals survive the cut |
| `plantWhitelist` / `plantBlacklist` | `List<ThingDef>` | same for flora; plants get no automatic filter, because "can photosynthesise under water" is not derivable |
| `waterTerrainReplacement` | `TerrainDef` | what to put where the biome would have placed surface water |
| `allowSuffocatingAnimals` | `bool` | `true` turns the automatic filter off wholesale, if you really do want things to drown |

The two ZWB biomes HDS adopts are worked examples - see `Mods/ZWBLotusWilds/Patches/`.

---
---

# Buildings, weapons, threats

## Buildings outdoors

**Every building may stand on the open sea floor.** HDS refuses nothing on placement. Water is
punished afterwards - by the flood sim, by corrosion, and for a generator by producing no power at
all - never by the build menu.

A generator on the open sea floor. If it uses `CompPowerPlantSolar`, `CompPowerPlantWind` or
`CompPowerPlantWater` it is dead down here by default, and `allowOutdoors` is what keeps it
running.

```xml
<ThingDef ParentName="BuildingBase">
  <defName>AF_TidalGenerator</defName>
  <label>tidal generator</label>
  <modExtensions>
    <li Class="horizons.deepsea.Defs.BuildingResistWaterExtension" />
  </modExtensions>
</ThingDef>
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `allowOutdoors` | `bool` | `true` | keeps a solar / wind / water generator producing underwater. Placement is unrestricted either way, so this only matters for those generators |
| `immuneToWaterDamage` | `bool` | `true` | never takes water-exposure damage, even wooden. Covers the short circuit. Does **not** cover pressure |
| `immuneToPressure` | `bool` | `false` | never deforms under the water column, at any depth. For pressure-rated machinery whose failure would strand a colony, not for walls - a wall should earn its depth through its material |
| `immuneToShortCircuit` | `bool` | `false` | never arcs but still erodes. Only useful with `immuneToWaterDamage` false |
| `sealedDoor` | `bool` | `false` | doors only. Permanently watertight bulkhead for the flood sim, so walking through does not suspend the bilge pump |

The mere presence of the extension opts in, since both main fields default to `true`.

**Gotchas**

- **Nothing needs the extension to be built outdoors.** Any building may stand outside a roofed room; there is no whitelist, so plain buildings need no extension at all.
- **Wind generators produce nothing while submerged.** They stay buildable and cost the same; `PowerOutput` is forced to zero and the inspect string says why (`HDS.Building.PowerSourceDead`). Matched by walking the comp's base-type chain for `CompPowerPlantWind`, so a turbine deriving from it is covered without registering. `allowOutdoors` overrides it - that is the hook for a generator that *should* work down here. The solar panel needs no rule: its output is sky glow times unroofed area, and both already read the sea floor correctly.
- **Water generators run on the sea floor instead.** `CompPowerPlantWater` asks for `MovingFluid` terrain under its wheel; on a map in the environment registry HDS answers that with the flood grid, so a watermill whose five wheel cells are submerged is placeable there and produces full power. The current is the ocean, not a river - there is no moving-water terrain anywhere down here.
- **There is no "ban underwater" switch, for anything.** A building that would merely corrode stays buildable and corrodes; material decides via `HDS_MaterialPressureRulesDef`. If you want yours to be useless underwater rather than unbuildable, make it useless - that is the pattern the generators follow.
- What shorts out in water is what **makes or carries** current: charged batteries, cables (`CompPowerTransmitter`), and every generating `CompPowerPlant` except a watermill (`CompPowerPlantWater`, it is built for water) and a solar panel (`CompPowerPlantSolar`: on the sea floor it can only ever stand in water). Consumers never short, whatever `shortCircuitInRain` says; a flooded lamp or bench only takes pressure and corrosion damage. A dead net shorts nothing. Want your generator to run submerged? Give it `BuildingResistWaterExtension`, as `Patches/HDS_Patch_VanometricPowerCell.xml` does for the vanometric cell.

**Someone else's building:** same extension by patch, use `PatchOperationAddModExtension`. Copy `Patches/HDS_Patch_WaterproofConduit.xml`.

**A building without stuff or priced material** falls back to the `defaultMaterial` of
`HDS_MaterialPressureRulesDef` (threshold 10), so it deforms from Twilight on. To rate it like a
material instead, attach `horizons.deepsea.Defs.PressureMaterialExtension`:

| Field | Type | Default | Meaning |
|---|---|---|---|
| `ratedAs` | `ThingDef` (a stuff) | none | the pressure entry of this stuff is used for the building, instead of its cost list or the default. Takes precedence over the cost-list blend; a building that has real stuff is still rated by that stuff |

HDS itself rates the mechanoid auto charge turret and the high-explosive IED as `Plasteel` (metal:
threshold 53, grace 180000, 4 stages) in `Patches/HDS_Patch_DefensePressureRating.xml`.

---

## Storage that keeps its contents dry

A storage building whose contents should not rot or deteriorate faster under water - a sealed
crate, a deep-storage unit - carries a marker extension. Items lying in its cell then count as not
submerged for both decay paths (the faster rot and the extra deterioration); vanilla's normal decay
still applies.

```xml
<Operation Class="PatchOperationAddModExtension" MayRequire="horizons.deepsea">
  <xpath>Defs/ThingDef[defName="AF_SealedCrate"]</xpath>
  <value>
    <li Class="horizons.deepsea.Defs.PreserveContentsUnderwaterExtension" />
  </value>
</Operation>
```

**Gotchas**

- The building must be the cell's **edifice** (shelves and deep-storage units are). A storage that is not an edifice is not seen.
- Only the decay HDS adds is switched off. Whether the room floods, and what the water does to the building itself, is unchanged - see [Buildings outdoors](#buildings-outdoors) for that.
- Items inside a building's own `ThingOwner` (not spawned on the map) never took submerged decay in the first place.

---

## Watertight walls and materials

**A hull only keeps the ocean out if its material is watertight.** An undamaged wall built from the
wrong stuff floods anyway, and the bilge pump will report `wall not watertight` rather than damage.

HDS does not keep a list of materials. It derives the answer from the same data Odyssey uses for
vacuum, so a wall that vents in space also leaks under water:

1. `watertight` on the **building** def, if you set it. Wins over everything.
2. `watertight` on the **stuff** def, if you set it.
3. Otherwise vanilla: `building.isAirtight` on the def, then `stuffProps.isAirtight` on the material
   it was built from. `alwaysExchangeVacuum` always leaks.

In unmodded RimWorld that leaves **six watertight materials** - steel, plasteel, silver, gold,
uranium and bioferrite, which is the `Metallic` stuff category. Stone blocks, wood, jade, obsidian,
cloth, leather and wool are all porous. A def that says nothing at all about airtightness is treated
as watertight, so your walls do not silently spring a leak just because you never thought about
vacuum.

**A material of your own that should hold the sea back:**

```xml
<ThingDef ParentName="ResourceBase">
  <defName>AF_AbyssalAlloy</defName>
  <label>abyssal alloy</label>
  <stuffProps>
    <categories><li>Metallic</li></categories>
  </stuffProps>
  <modExtensions>
    <li Class="horizons.deepsea.Defs.WatertightExtension">
      <watertight>true</watertight>
    </li>
  </modExtensions>
</ThingDef>
```

**A wall that is watertight no matter what it is built from:**

```xml
<ThingDef ParentName="Wall">
  <defName>AF_PressureHull</defName>
  <label>pressure hull</label>
  <modExtensions>
    <li Class="horizons.deepsea.Defs.WatertightExtension">
      <watertight>true</watertight>
    </li>
  </modExtensions>
</ThingDef>
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `watertight` | `bool?` | unset | `true` holds water, `false` leaks. Unset falls through to the vanilla airtight data |

Set it to `false` on a building to make a decorative partition leak on purpose, or on a material to
carve one exception out of an otherwise watertight category.

**Gotchas**

- **It is a nullable bool.** Leaving the field out is not the same as `false` - out means "ask
  vanilla", `false` means "this leaks".
- **On a stuff, put it on the item def**, not inside `<stuffProps>`. `stuffProps` is not a `Def` and
  cannot carry `modExtensions`.
- **The player is told.** Every structure whose watertightness depends on its material gets a
  `Watertight` row in the info card, which also shows in the architect menu while picking a material,
  a warning at the cursor while placing on an underwater map, and a line in the inspect pane once
  built. You get all of that for free, including for a `watertight` you set yourself.
- **Doors follow the same rule**, plus being open. A steel door holds while shut; a wooden one never
  does. `sealedDoor` in `BuildingResistWaterExtension` is the separate, stronger promise: a bulkhead
  that blocks water even while open.
- **Natural rock is unrelated.** Mineable rock is airtight as a *building*, which has nothing to do
  with stone blocks as a construction material.

---

## Weapons

Blocked underwater unless allowed. Three tiers, first match wins.

**Tier 1, per weapon** (highest priority, overrides every list):

```xml
<ThingDef ParentName="BaseHumanMakeableGun">
  <defName>AF_HarpoonGun</defName>
  <label>harpoon gun</label>
  <modExtensions>
    <li Class="horizons.deepsea.Defs.WeaponAllowedUnderwaterExtension">
      <isAllowedUnderwater>true</isAllowedUnderwater>
    </li>
  </modExtensions>
</ThingDef>
```

Set `false` to explicitly ban a weapon even when a list allows it.

Weapons fired by a mechanoid are allowed without any list entry; only an explicit `false`
extension on the weapon bans them.

**Tier 2, merged whitelist** (note: `HDS_BasicAllowedWeaponsDef`, not `HDS_AllowedWeaponsDef`):

```xml
<Defs>
  <HDS_BasicAllowedWeaponsDef>
    <defName>AF_UnderwaterWeapons</defName>
    <allowedWeapons>
      <li>AF_HarpoonGun</li>
      <li>AF_UnderwaterBlade</li>
    </allowedWeapons>
  </HDS_BasicAllowedWeaponsDef>
</Defs>
```

`isAllowedUnderwater` is a `bool` (default `true`); `allowedWeapons` is `List<string>` of ThingDef defNames.

**Gotchas**

- Tiers 1 and 2 double as the pool arriving pawns are **re-armed** from. Only weapons named there are ever handed out - list yours in tier 2 and traders start carrying them.
- An unlisted melee weapon may be used underwater, but that permissive default never puts a weapon in anyone's hands.
- There is no third tier. `HDS_UnderwaterRaidDef.allowedWeapons` decides what a raider **spawns holding**, not what may be fired.
- Every verb class obeys the list, not just ordinary guns: beam weapons, grenades, flamethrowers and turrets all run through the same check, and a banned weapon is refused before it is ever selected rather than misfiring silently.

---

## Abilities and targeters

Abilities and one-use targeters stay usable underwater unless they need open sky. Two vanilla-derived
signals decide that, so most content needs nothing:

1. **`useableInVacuum` or `useableInPocketMaps` on the verb.** Anything vanilla already refuses to
   run in vacuum or on a pocket map is refused under water as well - flashstorm, the tornado
   generator, the orbital targeters, the Odyssey pod-calling abilities. The gizmo greys out and reads
   "Cannot function underwater.", exactly like the vacuum message.
2. **The weather or world condition it causes.** Comp properties are read for `WeatherDef` and
   `GameConditionDef` fields (single or list). If the weather is not on the map's
   [weather whitelist](#weather) or the condition is [blocked down here](#world-conditions), the
   ability greys out instead of firing into nothing.

Signal 2 is what covers a rain-calling psycast from another mod: its comp lists `RainyThunderstorm`
and `FoggyRain`, neither reaches the sea floor, so the gizmo is disabled before the psyfocus is spent.

**Overriding either signal**, in both directions:

```xml
<AbilityDef>
  <defName>AF_PressureBurst</defName>
  <modExtensions>
    <li Class="horizons.deepsea.Defs.VerbAllowedUnderwaterExtension">
      <isAllowedUnderwater>true</isAllowedUnderwater>
    </li>
  </modExtensions>
</AbilityDef>
```

The extension wins over both signals. `false` bans an ability that neither signal catches; `true`
keeps a vacuum-banned ability working down here. It goes on the `AbilityDef` for abilities and on the
`ThingDef` for apparel-worn targeters, and patches onto someone else's def with
`PatchOperationAddModExtension` - see `Patches/HDS_Patch_WaterproofConduit.xml`.

**Gotchas**

- **`useableInPocketMaps` is read even though an ocean floor map is not a pocket map.** Vanilla only
  ever checks it against `Map.IsPocketMap`, so on our maps the flag is otherwise dead, and everything
  carrying it is something that reaches down from orbit or the sky. The one vanilla exception is
  `CallDropPods`: drop pods do arrive down here (see [Skyfallers](#skyfallers)), so HDS hands that
  ability back with the extension. Yours works the same way if a flagged verb should stay usable.
- **Crust maps count too.** The same gate runs on the bedrock maps below the sea floor.
- The check hangs off `Ability.CanCast` and `CompApparelVerbOwner.CanBeUsed`, so a blocked ability is
  refused for AI casters as well, not just greyed in the UI.
- **Signal 2 only reads `comps`.** Public instance fields on the entries of `AbilityDef.comps`, or of
  `ThingDef.comps` for a worn targeter, are reflected once per def, and inside a list only direct
  `WeatherDef` / `GameConditionDef` entries are counted. A weather held one level deeper - in a nested
  properties object, on the verb, or looked up in code - is invisible to the scan. That is the case the
  extension with `false` exists for.

---

## Settle a faction on the sea floor

Vanilla handles this on its own - HDS ships no def and no extension for it. A `FactionDef` that
whitelists the ocean layer has its bases generated down there, and nowhere else:

```xml
<Defs>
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
</Defs>
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `layerWhitelist` | **`List<PlanetLayerDef>`** | empty | the layers this faction may exist on. `HDS_Layer_Ocean` alone means sea floor only |
| `layerBlacklist` | **`List<PlanetLayerDef>`** | empty | layers it may never exist on. Rarely needed, see the first gotcha |
| `settlementGenerationWeight` | `float` | `0` | must be **above 0**. It is the weight bases are handed out by |
| `requiredCountAtGameStart` | `int` | `0` | how many instances of the faction a new world starts with |

Both entries if it should live above and below:

```xml
<layerWhitelist>
  <li>Surface</li>
  <li>HDS_Layer_Ocean</li>
</layerWhitelist>
```

Such a faction exists **once**: the surface generation creates it, and the ocean layer only hands it
bases. Only a faction that cannot live on the surface gets its own instance when
the ocean layer is generated. HDS does this itself for the outlanders, the pirates and the Empire.

Patching a faction you do not own works the same way:

```xml
<Operation Class="PatchOperationAdd" MayRequire="horizons.deepsea">
  <xpath>Defs/FactionDef[defName="AF_ReaverFaction"]</xpath>
  <value>
    <layerWhitelist>
      <li>Surface</li>
      <li>HDS_Layer_Ocean</li>
    </layerWhitelist>
  </value>
</Operation>
```

**Gotchas**

- **For any layer that is not the surface the whitelist is mandatory.** `FactionGenerator.CanExistOnLayer`
  answers `layerWhitelist.Contains(layer.Def)` there, so a faction with no whitelist can never reach the
  sea floor - and nobody else's faction ends up down there by accident. You almost never need
  `layerBlacklist`; a whitelist naming `Surface` already excludes every other layer.
- **Do not zero `settlementGenerationWeight` to keep a faction off the planet.** Leaving `Surface` out of
  the whitelist is what does that. The weight is what bases are drawn by, so `0` means no bases on any
  layer, including yours.
- **You do not choose how many bases, or how deep.** The count comes from
  `PlanetLayerDef.settlementsPer100kTiles` and scales with planet coverage; the tile is drawn weighted by
  `BiomeDef.settlementSelectionWeight`, and the HDS zones are graded by depth - sunlit highest, hadal
  lowest, `HDS_Ocean_Crust` at `0` and never picked. Bases therefore favour the shallows on their own.
  There is no per-faction depth preference. The ocean layer asks for `15~20` bases per
  100k tiles instead of vanilla's `75~85`, shared by every faction allowed down there.
- **Give it a leader that can be generated.** A faction whose `pawnGroupMakers` contain no `factionLeader`
  kind and that has no `fixedLeaderKinds` ends up leaderless, which breaks comms and quests. Add
  `leaderForceGenerateNewPawn` if the leader must not be pulled from an existing base.
- **The base map is generated for you.** Vanilla's `Settlement` scatterer is blocked on the sea floor, so
  HDS lays the base out itself and lets vanilla's `SettlementPower` wire it. Nothing to configure. What your pawns *wear* down there
  is yours: see [Dive gear sets for NPCs](#dive-gear-sets-for-npcs), and
  [Underwater raids](#underwater-raids) for sending them at the player.
- **A `Trader` pawnGroupMaker needs at least one `<carriers>` entry**, even though no pack animal ever
  reaches the sea floor. The submarine trader runs vanilla's trader generation with no tile, and vanilla
  then picks a carrier unconditionally; an empty list is a NullReferenceException. Any pack animal will
  do (`<Muffalo>1</Muffalo>`) - HDS strips the carriers and hands their packs to the trader. A faction
  whose Trader group has no carriers is simply never picked for a submarine trader.
- **Submarine visits honour vanilla's arrival rules.** `arrivalLayerWhitelist`, `arrivalLayerBlacklist`,
  `neutralArrivalLayerWhitelist/Blacklist` and `allowedArrivalTemperatureRange` all apply, so a faction
  whose arrival whitelist lacks `HDS_Layer_Ocean` never visits the sea floor.

---

## Underwater raids

```xml
<Defs>
  <HDS_UnderwaterRaidDef>
    <defName>AF_UnderwaterRaid_Reavers</defName>
    <factions>
      <li>
        <factionDef>AF_ReaverFaction</factionDef>
        <weight>1.0</weight>
        <minPawns>3</minPawns>
        <maxPawns>18</maxPawns>
      </li>
    </factions>
    <allowedWeapons>
      <li>AF_HarpoonGun</li>
    </allowedWeapons>
    <arrivalMode>HDS_UnderwaterDrop</arrivalMode>
  </HDS_UnderwaterRaidDef>
</Defs>
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `factions` `>` `factionDef` | `FactionDef` | *(required)* | typed reference. A faction from a DLC or another mod needs `MayRequire` on the `<li>` of its entry |
| `factions` `>` `weight` | `float` | `1.0` | relative selection weight |
| `factions` `>` `minPawns` | `int` | `2` | **floor** on the raider count |
| `factions` `>` `maxPawns` | `int` | `6` | **safety cap**. Set well above the expected size |
| `allowedWeapons` | `List<ThingDef>` | empty | what these raiders spawn holding. Not what may be fired - see [Weapons](#weapons). Typed references: `MayRequire` on every `<li>` from a DLC or another mod |
| `arrivalMode` | **`PawnsArrivalModeDef`** | *(unset)* | typed reference, so the def must exist. HDS ships `HDS_UnderwaterDrop` |

**Gotchas**

- **Group size is not `minPawns..maxPawns`.** It is built from the incident's threat points through your faction's `pawnGroupMakers`, exactly like a vanilla raid.
- Give the faction a `pawnGroupMakers` entry with `kindDef` `Combat`. Without one the vanilla points path yields nothing and the raid does not fire (vanilla logs why); `minPawns` only tops up a group that exists.
- Tune `pawnGroupMakers`, not `maxPawns`: cheap kinds produce large boarding parties.
- Only the first `HDS_UnderwaterRaidDef` loaded is read. To change the shipped factions or weapons, patch `HDS_UnderwaterRaid_Default`.
- Pawns already sealed keep their loadout. Everyone else is dressed from a [dive gear set](#dive-gear-sets-for-npcs), rolled per pawn so a raid arrives mixed.
- The worker is a vanilla `IncidentWorker_RaidEnemy` underneath. Points, the `ImmediateAttack` lord and the story stats run the vanilla way; HDS only picks the faction and the arrival mode, clamps the count, dresses the raiders and sends its own letter. Raid loot is never generated for it.

---

## Let an incident fire underwater

Underwater maps are player homes, so every `Map_PlayerHome` incident can target them. `ThreatBig`, `ThreatSmall`, `Misc`, `OrbitalVisitor` and `FactionArrival` are suppressed unless whitelisted.

For **your own** IncidentDef the short way is vanilla's own layer whitelist - no HDS def needed:

```xml
<IncidentDef>
  <defName>AF_SubmarineAssault</defName>
  <category>ThreatBig</category>
  <layerWhitelist>
    <li>HDS_Layer_Ocean</li>
  </layerWhitelist>
</IncidentDef>
```

HDS honours that list and steps aside. Use `HDS_AllowedIncidentsDef` for incidents you do not own (vanilla, another mod), or when you want a depth gate, a chance falloff or a biome lift on top.

An entry is either a bare defName, or the long form below when you want a depth gate or a biome lift.

```xml
<Defs>
  <HDS_AllowedIncidentsDef>
    <defName>AF_UnderwaterIncidents</defName>
    <allowedIncidents>
      <li>AF_SubmarineAssault</li>
      <li>
        <incident>ResourcePodCrash</incident>
        <maxDepthMeters>600</maxDepthMeters>
        <chanceAtZeroDepth>1.0</chanceAtZeroDepth>
        <chanceAtMaxDepth>0.25</chanceAtMaxDepth>
        <liftBiomeRestriction>true</liftBiomeRestriction>
      </li>
    </allowedIncidents>
  </HDS_AllowedIncidentsDef>
</Defs>
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `allowedIncidents` | `List<`*entry*`>` | empty | a bare `<li>defName</li>` **or** the long form below |
| `incident` | `string` | *(required)* | IncidentDef defName |
| `maxDepthMeters` | `float` | `-1` (no limit) | never fires deeper. `600` = Sunlight and Twilight yes, Midnight down never |
| `chanceAtZeroDepth` | `float` | `1.0` | linear falloff, rolled per eligibility check |
| `chanceAtMaxDepth` | `float` | `1.0` | the other end of that falloff |
| `liftBiomeRestriction` | `bool` | `false` | appends every HDS underwater biome to that IncidentDef's own `allowedBiomes` at startup |
| `filteredCategories` | `List<string>` | *(shipped set)* | which `IncidentCategoryDef` names are gated at all. Merged across mods |
| `target` | `OceanFloor` / `Bedrock` | `OceanFloor` | `Bedrock` makes the def the whitelist of the oceanic crust caves instead (`Defs/OceanCrust/HDS_Whitelist_CrustIncidents.xml`). The two targets never mix; the shipped category defaults only apply to `OceanFloor`, so a `Bedrock` def gates exactly the categories it lists |

**Gotchas**

- **`layerWhitelist` beats the list.** An IncidentDef naming `HDS_Layer_Ocean` there is allowed even when no `HDS_AllowedIncidentsDef` mentions it, and no depth gate applies to it. That is the intended route for an incident you ship yourself.
- **Entries are plain strings.** A typo is silently ignored, no log line. That is deliberate: a typed list would make RimWorld resolve the reference at load time, so naming a def the player does not have would break the whole list - and that is the normal case when you whitelist content from mods that may not be installed.
- `liftBiomeRestriction` is needed for vanilla incidents that restrict themselves by biome (`BioluminescentSpores`, `HerdMigration`); vanilla rejects them before HDS sees the map. Behaviour on land is untouched.
- On an underwater map `HerdMigration` only picks kinds with `<herdAnimal>true</herdAnimal>` and may enter under the ocean roof. To let your aquatic species migrate down there, flag its race as a herd animal; it then also wanders in schools.
- An incident arriving as a skyfaller also needs its [skyfaller whitelisted](#skyfallers), or the letter fires and nothing lands.
- `HDS_AllowedIncidentsDef` covers **every** category. There is no separate def type for raids.
- Which categories are gated at all is XML too: `filteredCategories` on the same def, merged across mods so nobody can quietly punch a hole in it.
- Ungated by default: `GiveQuest`, `Special`, `ShipChunkDrop`, `DeepDrillInfestation`, `AllyAssistance`, diseases and the Anomaly assaults that carry no category of their own. 53 vanilla incidents reach underwater maps without ever passing the whitelist.
- `OrbitalVisitor` is gated with **nothing** whitelisted, so it is blocked outright. Whitelist by defName if yours is deliberately underwater-capable.

What HDS itself allows is listed with per-entry reasoning in `Defs/Whitelists/HDS_Whitelist_Incidents.xml`.

---

## Rituals underwater

Two gates, both merged across mods, both silent on surface maps.

**Which rituals may start.** Vanilla decides that: `RitualPatternDef.layerBlacklist`, checked by `RitualBehaviorWorker.CanStartRitualNow`. HDS adds `HDS_Layer_Ocean` to the few patterns that make no sense below the surface (`TreeConnection`, `CelebrationSkyLanterns`, both Ideology); every other pattern, yours included, may start on the ocean floor. To keep one of yours off it, put the layer into your own pattern:

```xml
<RitualPatternDef>
	<defName>AF_SkyWatch</defName>
	<layerBlacklist>
		<li MayRequire="horizons.deepsea">HDS_Layer_Ocean</li>
	</layerBlacklist>
</RitualPatternDef>
```

The oceanic crust sits on the same layer, so a blacklisted pattern is refused in the crust caves too. A precept keeps the list it was created with, so an ideo made before the pattern changed keeps its old answer until the precept is regenerated.

**Which outcomes may fire.** `HDS_RitualOutcomeWhitelistDef` judges `RitualAttachableOutcomeEffectDef` defNames at `CanApplyNow`. `gatedOutcomes` is what stops underwater; `allowedOutcomes` puts an entry back:

```xml
<Defs>
	<HDS_RitualOutcomeWhitelistDef>
		<defName>AF_RitualOutcomes</defName>
		<gatedOutcomes>
			<li>AF_HerdArrives</li>
		</gatedOutcomes>
	</HDS_RitualOutcomeWhitelistDef>
</Defs>
```

**Gotchas**

- The ritual list is an **allow** list. An unlisted ritual of yours cannot start down there even if it needs nothing from the surface, so a ritual mod that wants to work underwater has to say so.
- It keys on the pattern, not on the precept, so a player renaming the ritual changes nothing.
- The outcome pair is deliberately asymmetric: your def may gate more outcomes and may re-allow what it gated itself, but it cannot re-enable one HDS suppressed. That is dropped with a warning in the log rather than silently.
- HDS gates the six vanilla outcomes that assume open sky or a land route, and re-allows the three it could make work down there. What stays off: farm animals wandering in, the Gauranlen pod and the ancient-complex discovery.
- Both lists are built once and cached, so a `PatchOperation` on either is read at startup like any other def.
- Any ritual of yours that runs on the sea floor loses a participant once that pawn's deepsea exposure reaches the moderate stage, through vanilla's `GatheringsUtility.ShouldGuestKeepAttendingRitual`, exactly like a serious temperature injury. Nothing refuses an unsuited pawn at the start; that is the player's call. There is no `HDS_DryRoomRitualsDef` (an older version had one), so a def of that type fails to load.

---

## World conditions

`Eclipse`, `SolarFlare` and `Aurora` target `World`, not a map, so the incident whitelist never sees a map to reject them on. Vanilla filters them one layer down, in `GameCondition.MapExcludedByFilter`, which reads the `GameConditionDef`'s `layerWhitelist` and `layerBlacklist` and drops the condition on every map whose tile sits on an excluded layer.

That is per *layer*, and HDS puts all five depth zones on one layer, so the vanilla fields cannot say "an eclipse reaches the sunlit shallows but not the hadal". `HDS_OceanConditionGateDef` adds the missing axis, and `Patch_GameCondition_OceanDepthGate` enforces it as a postfix on that same vanilla method. HDS's own gate ships in `Defs/Whitelists/HDS_Gate_GameConditions.xml`:

```xml
<Defs>
	<HDS_OceanConditionGateDef>
		<defName>MyMod_OceanConditionGate</defName>
		<label>my ocean floor condition gate</label>
		<depthLimitedConditions>
			<li>
				<condition>MyMod_SunFlicker</condition>
				<maxDepthMeters>1000</maxDepthMeters>
			</li>
		</depthLimitedConditions>
	</HDS_OceanConditionGateDef>
</Defs>
```

**Gotchas**

- The default is **allowed**. A condition of yours that is not listed runs on the ocean floor like anywhere else; you only declare something to stop it.
- To block a condition at every depth, do not use this def: put `HDS_Layer_Ocean` into the `GameConditionDef`'s vanilla `layerBlacklist`. HDS does exactly that for `Aurora`, `ColdSnap`, `Flashstorm`, `HeatWave`, `ToxicFallout`, `VolcanicAsh`, `VolcanicDebris`, `VolcanicWinter`, `WeatherController` and `NoxiousHaze`. A `maxDepthMeters` of 0 or less is a config error for the same reason.
- `depthLimitedConditions` lets the condition through above `maxDepthMeters` and blocks it at or below. 1000m is where HDS's own light model stops varying with the time of day, which is why both sky conditions use it.
- Entries are plain strings and an unknown name is ignored, so a def from a DLC or another mod needs no `MayRequire`.
- The oceanic crust has no water column above it and counts as deeper than any zone: a listed condition never reaches it.
- Every instance of the def is merged, so your file adds to HDS's list instead of replacing it. Whoever names the greater depth for a condition wins.
- The vanilla fields still work and are checked first. `layerWhitelist` is the inverse of a blacklist - the condition then runs *only* on the layers you name - and using both vanilla lists on one def is a config error vanilla reports at startup. `canAffectAllPlanetLayers` does not override a blacklist; it only exempts the condition from a layer that whitelists conditions.
- The filter is per map, so the surface colony keeps the condition either way. The `World`-targeted incident still fires; only the ocean-floor map is excluded.
- HDS's own darkness and depth conditions are applied per map from code, so they are never in scope and can never be filtered out.

---

## Weather

Ocean-floor and crust maps filter their weather at `WeatherManager.TransitionTo`: a weather that is not on the map's whitelist is swapped for that whitelist's fallback before it ever starts. The picker itself is untouched, so an incident forcing a storm, a `GameConditionDef` carrying a weather, and another mod calling `TransitionTo` directly all funnel through the same gate.

```xml
<Defs>
  <HDS_WeatherWhitelistDef>
    <defName>AF_AllowedWeather</defName>
    <label>weather allowed on the ocean floor</label>
    <target>OceanFloor</target>
    <allowedWeathers>
      <li>AF_BlackSmokerPlume</li>
    </allowedWeathers>
  </HDS_WeatherWhitelistDef>
</Defs>
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `target` | `enum` | `OceanFloor` | `OceanFloor` for underwater maps, `Bedrock` for oceanic crust |
| `allowedWeathers` | `List<string>` | empty | `WeatherDef` defNames that may run on that target |
| `fallbackWeather` | `string` | none | what an unlisted weather is replaced by |

Every def naming the same `target` feeds one merged allow list, so **your def adds to HDS's rather than replacing it**. There is no deny side: you cannot take an HDS entry off the list through a def of your own, only through a `PatchOperationRemove` on the shipped file. The shipped ocean-floor list is `HDS_Weather_Deepsea`, `HDS_Weather_AbyssalSnow`, `HDS_Weather_ColdCurrent`, `HDS_Weather_HotCurrent`, `HDS_Weather_DeadZone` plus the Anomaly darkness and fog weathers; the crust list is `HDS_Weather_CrustStill` plus `Underground`. **`Clear` is on neither.**

### Making your weather actually occur

The whitelist only says a weather *may* run. What makes it *get picked* on an ocean-floor map is `HDS_WeatherEffectExtension` on the `WeatherDef` itself. Underwater maps do not pick from `BiomeDef.baseWeatherCommonalities` at all - `Patch_UnderwaterWeatherPicker` answers from this extension instead, so that one rule covers HDS's zone biomes and cross-mod ocean biomes alike. A weather without the extension has commonality zero down here.

```xml
<WeatherDef>
  <defName>AF_BlackSmokerPlume</defName>
  <label>black smoker plume</label>
  <repeatable>true</repeatable>
  <favorability>Bad</favorability>
  <windSpeedFactor>0</windSpeedFactor>
  <rainRate>0</rainRate>
  <snowRate>0</snowRate>
  <modExtensions>
    <li Class="horizons.deepsea.Defs.HDS_WeatherEffectExtension">
      <temperatureTarget>60</temperatureTarget>
      <commonalityByDepth>
        <points>
          <li>(0,     0.0)</li>
          <li>(2000,  0.2)</li>
          <li>(11000, 0.6)</li>
        </points>
      </commonalityByDepth>
    </li>
  </modExtensions>
</WeatherDef>
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `commonalityByDepth` | `SimpleCurve` | none | selection weight against map depth in metres; no curve means the weather is never picked underwater |
| `temperatureTarget` | `float?` | none | absolute water temperature the weather drives the map toward; unset leaves the depth-and-latitude baseline alone |
| `oxygenSupplyFactor` | `float` | `1` | multiplies what sealed-room life support delivers, so `0.15` starves a base that draws oxygen from the sea |
| `killsMarineLife` | `bool` | `false` | aquatic animals suffocate and rooted plants in flooded cells die off |
| `plantDeathChancePerCheck` | `float` | `0.08` | with `killsMarineLife`, per-plant death chance every 2500 ticks. Two plants are never checked: one standing in a natural air pocket, and one whose `HDS_DeepseaResistance` covers the map's depth |
| `currentStrength` | `float` | `0.25` | how fast the water moves the plants. Underwater maps run at `windSpeedFactor 0`, so this is what makes flora sway at all; per-plant amplitude stays vanilla's `plant.topWindExposure`, and `0` holds the map perfectly still |

A `WeatherDef` cannot do any of that on its own: it has no temperature field (`temperatureRange` is a *selection filter*, not an offset) and no hook for oxygen or plants. Everything above is applied by HDS, interpolated over `WeatherManager.TransitionLerpFactor` so it fades in the way vanilla weather does.

### Making your weather visible

`overlayClasses` does nothing underwater - the prefix on `WeatherManager.DrawAllWeather` bails before vanilla ever reaches it. Add an `<overlay>` block to the same extension instead and `HDS_Visual_WeatherOverlay` draws it above the water veil for you:

```xml
<li Class="horizons.deepsea.Defs.HDS_WeatherEffectExtension">
  <overlay>
    <materialPath>Weather/FogOverlayWorld</materialPath>
    <color>(0.62, 0.76, 0.90)</color>
    <opacity>0.30</opacity>
    <panDirection>(1, 0.12)</panDirection>
    <panSpeed>0.0016</panSpeed>
    <panDirection2>(1, -0.09)</panDirection2>
    <panSpeed2>0.0011</panSpeed2>
  </overlay>
</li>
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `materialPath` | `string` | none | `MatLoader` path; no path means nothing is drawn |
| `color` | `Color` | white | RGB tint; the alpha comes from `opacity` |
| `opacity` | `float` | `0.5` | alpha at full weather strength |
| `panDirection` / `panSpeed` | `Vector2` / `float` | `(0,-1)` / `0.001` | drift of `_MainTex`; the direction is normalised for you |
| `panDirection2` / `panSpeed2` | `Vector2` / `float` | `(0,-1)` / `0.0008` | drift of `_MainTex2`, ignored if the material has no second layer |

Vanilla paths worth knowing: `Weather/SnowOverlayWorld` (what abyssal snow uses), `Weather/FogOverlayWorld` (dual-layer, what the currents and the dead zone use), `Weather/RainOverlayWorld`. Horizontal `panDirection` reads as a current, near-vertical reads as something falling. Leave the block out entirely for weather that should look like nothing at all.

**Gotchas**

- **Leave `fallbackWeather` out.** Only the first def that names one for a target is used and the shipped defs already do (`HDS_Weather_Deepsea` below water, `HDS_Weather_CrustStill` in the crust), so yours is ignored rather than honoured.
- **Do not use `GameCondition.ForcedWeather()` to put weather on an ocean-floor map.** A forced weather blocks the whole roster for as long as it is returned. Give your weather a `commonalityByDepth` instead and let it compete.
- **Whitelisting an incident is not enough if its condition carries a weather.** The condition starts, calls `TransitionTo`, and the gate swaps the weather straight back out. Name the weather here as well.
- **Vanilla weather rendering is suppressed on underwater maps entirely**, whitelisted weather included: the prefix on `WeatherManager.DrawAllWeather` bails on every map in the underwater registry. Your weather still ticks its wind, rain and lightning down there, it just draws nothing, and `overlayClasses` cannot get around that - use the [`<overlay>` block](#making-your-weather-visible) instead. Crust maps are not in that registry and render normally.
- A `fallbackWeather` naming a `WeatherDef` that does not exist is dropped silently, and a target with no fallback filters nothing at all. That is deliberate: stopping a map's weather dead is worse than a stray shower.
- A fallback that is not on its own allowed list is added to it, with a warning in the log.
- This whitelist is also the second signal of the [ability gate](#abilities-and-targeters). An ability whose comps name a weather that is not allowed here greys out instead of firing into nothing.

---

## Skyfallers

All skyfallers are blocked underwater except `DropPodIncoming`, which is a hardcoded baseline.

```xml
<Defs>
  <HDS_SkyfallerWhitelistDef>
    <defName>AF_AllowedSkyfallers</defName>
    <allowedSkyfallers>
      <li>AF_TorpedoIncoming</li>
    </allowedSkyfallers>
  </HDS_SkyfallerWhitelistDef>
</Defs>
```

`allowedSkyfallers` is `List<string>` of skyfaller ThingDef defNames.

---

## Your own ambient event

Two defs: an `HDS_UnderwaterEventDef` with the tuning, and a normal `IncidentDef` linking to it.

```xml
<Defs>
  <HDS_UnderwaterEventDef>
    <defName>AF_Event_PlanktonSurge</defName>
    <thought>AF_Thought_PlanktonSurge</thought>
    <deepSeaOnly>false</deepSeaOnly>
    <minDepthMeters>0</minDepthMeters>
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
      <li Class="horizons.deepsea.Defs.HDS_EventLinkExtension">
        <eventDef>AF_Event_PlanktonSurge</eventDef>
      </li>
    </modExtensions>
  </IncidentDef>
</Defs>
```

| Worker (namespace `horizons.deepsea.Events`) | Use for |
|---|---|
| `IncidentWorker_UnderwaterMood` | pure mood or letter events |
| `IncidentWorker_UnderwaterCondition` | starts a `GameCondition` (needs `<gameCondition>` and `<durationDays>` on the IncidentDef) |
| `IncidentWorker_UnderwaterSpawn` | spawns pawns. Pair with `HDS_SpawnEventExtension` |
| `IncidentWorker_MineralUpwelling` | scatters resources. Pair with `HDS_ResourceEventExtension` |
| `IncidentWorker_AncientWreckDebris` | drops vanilla ship chunks; with an `HDS_ResourceEventExtension` it also scatters those piles, down to its `maxDepthMeters` |
| `IncidentWorker_GiantShadowPassing` | the passing-shadow set piece |

Every one of these workers refuses a map that is not underwater twice: the storyteller never picks it there (`CanFireNowSub`), and a direct `IncidentWorker.TryExecute`, which skips `CanFireNow` (dev tools, quests, other mods), returns false with a rejection message.

`HDS_UnderwaterEventDef` fields, all optional tuning:

| Field | Type | Default | Meaning |
|---|---|---|---|
| `thought` | **`ThoughtDef`** | *(none)* | typed reference - the def must exist |
| `deepSeaOnly` | `bool` | `false` | restrict to deep maps |
| `minDepthMeters` | `float` | `0` | minimum map depth before it may fire |
| `maxDepthMeters` | `float` | *(no limit)* | upper depth bound |
| `depthCommonalityByDepth` | `SimpleCurve` | *(none)* | weight over depth, instead of the hard min/max pair |
| `negativeChance` | `float` | `0` | chance of the negative variant |
| `negativeThought` | **`ThoughtDef`** | *(none)* | typed reference |
| `negativeLetterLabel` / `negativeLetterText` | `string` | *(empty)* | negative payload |
| `negativeLetterDef` | **`LetterDef`** | *(none)* | typed reference |
| `sound` | **`SoundDef`** | *(none)* | one-shot played on the camera when the event fires (mood, condition and tremor workers) |
| `negativeSound` | **`SoundDef`** | *(none)* | played instead of `sound` for the negative variant |

A `SoundDef` of your own whose clip may be missing can use the HDS grain
`<li Class="horizons.deepsea.Defs.AudioGrain_HDS_OptionalClip"><clipPath>...</clipPath></li>`: it plays the
clip when the file exists and a short silence (`silenceRange`) when it does not, so a missing file
never logs a red error. Vanilla's `AudioGrain_Clip` and an empty `AudioGrain_Folder` both do.

A `SoundDef` of your own that should fall silent during the HDS deep sea silence event maps
`<inParam Class="horizons.deepsea.Defs.SoundParamSource_HDS_OceanSilence" />` onto
`SoundParamTarget_Volume`: it is 1 normally, fades to 0 while the silence runs on the viewed map and
back to 1 at its end.

Extension fields:

| Extension | Fields |
|---|---|
| `HDS_EventLinkExtension` | `eventDef` - **typed `HDS_UnderwaterEventDef`** reference |
| `HDS_SpawnEventExtension` | `pawnKindDefs` `List<PawnKindDef>`, `minCount` `int` (3), `maxCount` `int` (8), `manhunter` `bool`, `useBiomePredators` `bool`, `useBiomeNonPredators` `bool`, `allowEmptyPool` `bool` |
| `HDS_ResourceEventExtension` | `thingDefs` `List<ThingDef>`, `sourceDefs` `List<ThingDef>` (empty = anywhere on the map), `sourceRadius` `int` (6), `minCount` `int` (2), `maxCount` `int` (5), `minStack` `int` (10), `maxStack` `int` (40), `maxDepthMeters` `float` (no limit, read by `IncidentWorker_AncientWreckDebris` only). With `sourceDefs` set the incident only fires on a map holding one of them, and every pile lands within `sourceRadius` of a random one |

The two `useBiome...` flags draw from your `predator` / `schooling` [animal registrations](#animals).

Remember to [whitelist the incident](#let-an-incident-fire-underwater) - `Misc` is a gated category.

---

## Keep a quest off the sea floor

`GiveQuest` targets the **world**, so no incident gate can catch it. Use vanilla's own gate:

```xml
<Operation Class="PatchOperationAdd" MayRequire="horizons.deepsea">
  <xpath>Defs/QuestScriptDef[defName="AF_BeggarsAtTheGate"]</xpath>
  <value>
    <layerBlacklist>
      <li>HDS_Layer_Ocean</li>
    </layerBlacklist>
  </value>
</Operation>
```

Symptom without it: `could not find a legal arrival mode, current method: EdgeWalkIn` and nobody arrives. Anything unlisted is caught late by `Patch_QuestPawnsArriveUnderwater`, which ends the quest quietly and logs which one - if that names yours, it belongs in the blacklist. Quests arriving by drop pod, shuttle or site are never touched. Shipped example: `DLC/Ideology/Patches/HDS_QuestLayerBlacklist.xml`.

---

## Quest sites on the sea floor

Vanilla quests put their sites on the sea floor whenever they search from an underwater base: vanilla picks the site tile on the layer of the quest's near map, and HDS makes underwater bases eligible as that near map. There is no separate chance. Which site parts may appear on a sea-floor site, and how deep a quest may go, is XML. Add your own in a second def; entries merge:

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
| `allowedSiteParts` | `SitePartDef` names, bare or with a `minZone`/`maxZone` band (`Sunlight`, `Twilight`, `Midnight`, `Abyssal`, `Hadal`). Only applies to parts a quest picks by tag (`QuestNode_GetSitePartDefsByTagsAndFaction`); a part missing here is dropped from the candidates on a sea-floor site |
| `questZoneLimits` | `QuestScriptDef` name and the deepest zone its site may sit in. Applies to every site tile the quest searches, including roots with their own tile logic. Use it when the site holds mechanoids (crushed from Midnight) or insects (immune down to Twilight) |
| `lumpZones` | depth band for a precious-lump ore. A mineral-scanner quest for a banded ore always goes to a sea-floor tile inside the band, or fails. Ores without an entry are allowed everywhere. To offer the ore at the scanner at all, add it to the `mineables` of vanilla's `PreciousLump` gen step, as `Patches/HDS_Patch_PreciousLumpDarksteel.xml` does |

**Gotchas**

- The site map is the normal HDS ocean map plus your part's `linkWithSite` gen steps. Humanlikes get dive gear automatically, hostile ones also an underwater weapon when they spawn later; animals and mechanoids do not.
- A part with `requiresFaction` needs a faction that lives on the sea floor, see [Settle a faction on the sea floor](#settle-a-faction-on-the-sea-floor). Without one, vanilla drops the part on its own.
- Quest roots that name their part directly never pass `allowedSiteParts`; `questZoneLimits` is their gate.
- Caravan incidents fire only in biomes listed in the incident's `mtbDaysByBiome`. Your own ocean biome needs its entry there, as `Patches/HDS_Patch_CaravanAmbushOcean.xml` does for the five zones.

---

## Quest chains and research parts

HDS ships everything its own quest chains use as XML building blocks, so a chain of yours needs no C#.
The shipped examples are `Defs/HDS_BasicContent/Quests/HDS_Quests_Kepler.xml` and
`HDS_Quests_WreckHunters.xml`.

**Quest nodes** (all `horizons.deepsea.Events.`):

| Node | Fields | What it does |
|---|---|---|
| `QuestNode_HDS_GetOceanSiteTile` | `storeAs`, `minZone`, `maxZone`, `requiredReach`, `distance` (IntRange, default 4~30) | Picks a sea-floor tile within that zone band, starting from the ocean tile nearest the quest's map. If none is found, it retries at three times the distance; if that fails too, the quest cannot run. The band is cut to the deepest zone the player can actually reach (Sunlight, Twilight once a colonist wears dive gear, the depth of the deepest built oceanic elevator, each sea-floor home its zone, a grav engine everything). If `minZone` or `requiredReach` lies deeper than that, the quest cannot run. The tile must also be reachable from there by a legal caravan route (no zone change below Twilight without an elevator), so a tile in the right zone but behind a ridge of another zone is skipped |
| `QuestNode_HDS_RequireQuestSucceeded` | `questDef` | The quest can only run once some quest of that script has ended in success. Use it to let a follow-up also come as a root |
| `QuestNode_HDS_RequireStudied` | `thingDef`, `studied` | The quest can only run while that item's study state equals `studied` |
| `QuestNode_HDS_GetOceanFaction` | `storeAs`, `storeLeaderAs` | Picks a friendly humanlike faction with a settlement on the sea floor. Without one, the quest cannot run |
| `QuestNode_HDS_BreachDiveGear` | `pawn`, `inSignal` | On the signal, destroys the pawn's protective helmet (or its weakest protective piece). Use it inside a short `QuestNode_Delay` after `site.MapGenerated`, because dive gear is handed out after generation |
| `QuestNode_HDS_AddFollowupQuest` | `inSignal`, `questDef`, `enemyFaction` | On the signal, generates and accepts `questDef`. The new quest gets `points`, `enemyFaction` and the flag `followup` in its slate. It fires once, and only if `questDef` can run at that moment |

Put the follow-up node **after** the `QuestNode_End` that listens to the same signal. The parent is
then already over, so a shared `QuestNode_QuestUnique` tag does not block the child.

**Site building blocks:**

- `horizons.deepsea.MapGen.GenStep_HDS_SealedStation` builds a station near the map centre from a
  vanilla `StructureLayoutDef`, with the core kept dry. Fields:
  - `layout`: a `StructureLayoutDef` with `workerClass`
    `horizons.deepsea.MapGen.LayoutWorker_HDS_Station`. Its `importantRoomDef` is the core, its
    `roomDefs` furnish the other rooms, `shouldDamage` turns it into a ruin, `exteriorDoorDef` sets
    the outer doors. Leave `wallDef` and `doorDef` empty; the step sets them from the ladders.
  - `walls`: wall candidates, cheapest first. The first one that holds the zone's pressure (a
    pressure surge included) is built; a stuffable wall gets the cheapest stuff that holds. If none
    holds, the last one is used. A single entry is a fixed wall.
  - `doors`: the same ladder for interior doors.
  - `coreDoorDefName` (empty = the core is walled in), `sizeX`, `sizeZ`
  - `dryRooms`: every room is dry, not only the core
  - `wallHealth` (FloatRange, default 1~1): every wall starts at this share of its hit points
  - `breaches` (IntRange, default 0): holes cut into straight hull walls, never near the core. Leave
    `shouldDamage` off in the layout; it opens far too many rooms
  - `powerChance`, `powerSourceDefName`, `conduitDefName` (default `HiddenConduit`): with that chance a
    fuelled generator goes into a dry room and every powered building is wired to it. Use
    `WaterproofConduit` if rooms are flooded
  - Room parts for your `LayoutRoomDef`s: `horizons.deepsea.MapGen.RoomPart_HDS_CornerInside` and
    `RoomPart_HDS_Inside` as `workerClass` of a `RoomPart_ThingDef`. Unlike vanilla's
    `RoomPart_CornerThing` they keep multi-cell things fully inside the room
  - `defenders` (a settlement group of the site faction, which then also owns the structure),
    `defenderPointsFactor`
  - `stockpileLoot`
  - `roomLoot` / `roomLootCount` / `roomLootStack`
  - `occupants`: hostile groups drawn from `options` (`kind` Predators, Mechanoids, Entities with
    a `groupKind`, or Insects, and a `weight` or `weightByDepth`). `groups` (IntRange, default 1)
    times `pointsFactor` of the threat points is a fixed budget. Kinds that do not survive the zone
    never enter the draw, and the others fill their share. Each group gets its own room.
    `chanceByDepth` is optional: without it the station is always occupied, and with it the curve
    gates the whole budget.

  Furniture in a dry room that would not hold the zone's pressure is rebuilt in stuff that holds,
  or left out.

  Items the site part holds (`SitePartWorker_ItemStash` with the slate var `itemStashSingleThing`)
  end up in the core. Link the step to your part with `linkWithSite`; order 975 fits.
- `horizons.deepsea.Events.SitePartWorker_HDS_DiveStation` is the vanilla outpost worker, restricted
  to humanlike factions that can field a settlement group. Which factions may own the station is set
  by `horizons.deepsea.Events.DiveStationOwnersExtension` on the site part:
  - `factions`: a list of `FactionDef`s.
  - `oceanFactions` (default true): also admits every faction whose `layerWhitelist` names
    `HDS_Layer_Ocean`.

  A station whose owners' race is aquatic or immune at every depth starts flooded instead of dry.
- Add every site part to an `HDS_OceanQuestSiteDef` `allowedSiteParts`. See
  [Quest sites on the sea floor](#quest-sites-on-the-sea-floor).
- A vanilla scatterer gen step (`GenStep_DownedRefugee`, `GenStep_ItemStash`, ...) only runs on the
  sea floor inside `horizons.deepsea.MapGen.GenStep_HDS_Vanilla`. See
  [Gen steps: where they may run](#gen-steps-where-they-may-run).

**A research project that needs a studied item.** Use vanilla `requiredAnalyzed` together with
`CompProperties_CompAnalyzableUnlockResearch` on the item, with `requiresMechanitor` false. Vanilla
deletes `requiredAnalyzed` when Biotech is not installed. HDS restores it for every project whose
listed items all carry that comp. You do not need to add anything to get this. Worked example:
`HDS_AbyssalElevator` and `HDS_DepthCore`.

**Gotchas**

- `QuestNode_Set` with a def name as `value` is fine: the slate converts the string when a node
  reads it as a `ThingDef`.
- `generatedItemStashThings.Despawned` fires every time someone picks the item up, not only the first
  time. As a success signal that is fine, because the quest ends on the first one.

---

## Your own hull

Needs Vehicle Map Framework (`OELS.VehicleMapFramework`); without it the whole `Ships/` folder is
never loaded. Ships are built from a keel (`HDS_ShipKeel`) and hull planks (`HDS_HullPlank`) and
launched into one of the hull classes below; there is no hull blueprint any more.

- The ship only steers once something on it gives it a `Movement` role. `HDS_ShipHelm` does, and so
  does VMF's own driver seat.
- Hulls have `MoveSpeed` 0.05; `HDS_ShipMast` adds 2.5 per mast, and without a mast a ship does not move.
  Use 0.05 for your class too. Exactly 0 makes Vehicle Framework treat the ship as immobile forever:
  no "start engine" gizmo, even with masts. Your own sail or other propulsion is
  a `VehicleMapFramework.CompProperties_BuildableUpgrades` with a `Vehicles.StatUpgrade` on
  `MoveSpeed`. Add `horizons.deepsea.Ships.PlaceWorker_ShipDeck` so it can also stand on hull planks
  in the dock.
- A boat caravan only travels the surface layer. HDS rejects orders onto the ocean layer for every
  caravan subclass (`HDS.Caravan.VehicleStaysOnLayer`) and offers no "Descend" for it, because the
  HDS layer router only drives the vanilla `Caravan.pather`.

### Your own hull class for launched ships

A keel launch picks the smallest VehicleDef that carries `horizons.deepsea.Ships.HDS_ShipHullClassExtension`
and whose `size` holds the hull. Add a class by inheriting `HDS_ShipClassBase`. Give it an odd
`size` in both directions, the same `size` in `VehicleMapFramework.VehicleMapProps`, and its own
`VehicleBuildDef` from `HDS_ShipClassBuildBase`. Without a build def, Vehicle Framework generates a
buildable blueprint for it:

```xml
<Vehicles.VehicleDef ParentName="HDS_ShipClassBase">
	<defName>MyMod_ShipClass_Galleon</defName>
	<label>galleon</label>
	<buildDef>MyMod_ShipClass_Galleon_Blueprint</buildDef>
	<size>(19, 35)</size>
	<vehicleStats>
		<Mass>7000</Mass>
		<MoveSpeed>1.8</MoveSpeed>
		<CargoCapacity>7000</CargoCapacity>
		<RepairRate>1</RepairRate>
	</vehicleStats>
	<modExtensions>
		<li Class="VehicleMapFramework.VehicleMapProps">
			<size>(19, 35)</size>
		</li>
	</modExtensions>
</Vehicles.VehicleDef>

<Vehicles.VehicleBuildDef ParentName="HDS_ShipClassBuildBase">
	<defName>MyMod_ShipClass_Galleon_Blueprint</defName>
	<label>galleon</label>
	<size>(19, 35)</size>
	<thingToSpawn>MyMod_ShipClass_Galleon</thingToSpawn>
</Vehicles.VehicleBuildDef>
```

More planks per keel come from `HDS_HullCapacity`. A building with `CompProperties_Facility` and
`statOffsets` on `HDS_HullCapacity` raises the limit the same way `HDS_ShipFrame` does, once it is
added to the keel's `CompProperties_AffectedByFacilities.linkableFacilities` (a `PatchOperationAdd`
on `Defs/ThingDef[defName="HDS_ShipKeel"]/comps/li[@Class="CompProperties_AffectedByFacilities"]/linkableFacilities`).

---

# C# API

Most of this page needs no assembly - the XML recipes above are the supported way in, and they keep
working across HDS versions. But if your mod already ships code and wants to **ask HDS something at
runtime**, there is a small public facade built for exactly that.

Reference `Mod/HorizonsDeepsea/Assemblies/HorizonsDeepsea.dll` (reference it, do not copy it) and
call `horizons.deepsea.Api.HorizonsDeepseaApi`. One static class, frozen signatures, and the only
type you should touch: everything behind it moves between builds while the mod is in alpha, so code
that reaches past the facade breaks silently.

| You want to know | Call |
|---|---|
| Whether a map is underwater | `IsUnderwaterMap(map)` |
| Whether a world tile lies under the sea | `IsUnderwaterTile(tile)` |
| Whether that tile is bare crust rock rather than seabed | `IsOceanCrustTile(tile)` |
| Whether a tile sits on the ocean layer at all | `IsOceanLayerTile(tile)` |
| How much water stands over a tile | `DepthMetersAtTile(tile)` |
| Whether a pawn is standing in a flooded cell right now | `IsPawnSubmerged(pawn)` |
| How much water stands in one cell | `WaterLevelAtCell(map, cell)` |
| Whether a pawn is deep enough to be swimming | `IsPawnSwimming(pawn)` / `SwimmingWaterLevel` |
| How protected a pawn is right now | `GetPawnProtection(pawn)` |
| How much air a pawn has right now, vacuum resistance included | `GetPawnAirSupply(pawn)` |
| What one apparel def contributes on its own | `ProtectionOfApparel(def)` / `ApparelSealsAgainstPressure(def)` |
| Whether a species breathes water unaided | `IsAquaticRace(raceDef)` / `IsAquaticAnimal(pawn)` |
| Whether a species ignores depth hazards in every zone | `IsRaceImmuneToDepthHazards(raceDef)` |
| Whether a pawn ignores depth hazards where it stands | `IsImmuneToDepthHazards(pawn)` |
| Whether either ignores them at one depth | `IsRaceImmuneToDepthHazards(raceDef, depthMeters)` / `IsImmuneToDepthHazards(pawn, depthMeters)` |

Every method tolerates `null` and answers with the harmless value (`false` / `0`), so calling one
before HDS has finished loading never throws.

The four tile calls take a `RimWorld.Planet.PlanetTile` and only ever answer about the HDS ocean
layer: a surface tile is not underwater to them however much ocean sits on it, so they are the
tile-level twin of `IsUnderwaterMap`, not a water check. `IsUnderwaterTile` and `IsOceanCrustTile`
split the ocean layer between them - seabed you can land on and the rock shell below it - and both
are `false` everywhere else, so a `false` from one is not a `true` from the other. A crust tile that
carries water on the surface counts as seabed, because that is how HDS generates it.
`IsOceanLayerTile` is the pair of them added back together and asks only where the tile lives, which
is the question a world-map caravan check usually wants. `DepthMetersAtTile` returns metres of water
and `0` for any tile off the layer, which is also what a tile at sea level reads, so test the layer
with `IsUnderwaterTile` before you trust a `0`.

Pass the `PlanetTile` itself, never an `int`. `PlanetTile` converts to `int` implicitly and
`WorldGrid` has an indexer for each, and the `int` one always answers from the surface layer -
HDS reuses the surface tile IDs, so that mistake returns a plausible wrong tile instead of throwing.

Water in a cell has two thresholds and the pawn calls sit on different ones. `IsPawnSubmerged` is
true from the first trace of water, which is what damp floors and flooding alerts care about.
`IsPawnSwimming` uses the level at which HDS itself stops treating a cell as walkable ground, which
is the one to use for swimming animations, movement bonuses and anything a puddle should not
trigger. `WaterLevelAtCell` hands you the raw `0`-to-`1` level for your own threshold, and
`SwimmingWaterLevel` is the constant `IsPawnSwimming` compares against, so you can reproduce it
without hard-coding a number that may be retuned.

Three answers are narrower than they look. The apparel trio reads the def's `equippedStatOffsets`
and nothing else, so a piece whose protection comes from an `ApparelSetBonusExtension` reports `0`
and `false` on its own - that bonus only exists once its companion is worn, and `GetPawnProtection`
is what sees it. Both aquatic calls mean full self-sufficiency, so a partially adapted species like
a seal is not aquatic to them however long it holds its breath; they also read the raw def, which
never picks up air derived from `VacuumResistance` or from being non-flesh, because those apply to
a live pawn only. `GetPawnAirSupply` is never below `GetPawnProtection`; the gap between them is
exactly what vacuum resistance adds on the oxygen channel. And the two immunity calls ask different questions on purpose - the pawn overload
about the map it is standing on, the race overload about every zone at once - so for a species that
is immune down to a certain depth and no further they disagree; the `depthMeters` overloads say it
without the ambiguity. A pawn that is off the map counts as being in the sunlight zone.

Two practical notes. Prefer XML wherever both work - this page is kept current, internals are not.
And keep your HDS calls in a class of their own: types resolve when a method first runs, so a single
HDS call makes HDS a hard dependency for everything in the same class.

**Missing something? Ask.** The facade is deliberately small and grows on request. If your mod needs
an answer HDS already knows internally - a map's depth or zone, a room's pressure, whether a cell is
flooded, what a gear set provides - open an issue and say what you are building. Adding a forwarding
method is cheap, and it beats reflecting into internals that are going to move.

---

# Troubleshooting

| Symptom | Cause |
|---|---|
| `X is not a Def type or could not be found` | wrong Def root node. The common slip is `HDS_AllowedWeaponsDef`, when the type is `HDS_BasicAllowedWeaponsDef`. Anything with the old `HRZDEEPSEA_` prefix is pre-release |
| My extension is ignored | `Class` needs the **fully qualified** name. They are all `horizons.deepsea.Defs`. A typo fails silently |
| Animal spawns but dies immediately | registered, not survivable. Either `<aquatic>false</aquatic>`, or the race's `HDS_DeepseaResistance` is too low for that depth |
| Animal never spawns | survivable, not registered. Stats on the race register nothing - see [Animals](#animals) |
| Terrain never appears | band never reached (noise clusters hard around 0.5, so a band starting at 0.9 gets nothing) / it is a water terrain / your biome ships its own `terrainsByFertility` |
| Terrain is speckle, not patches | `terrainVarietyFrequency` too high. 0.015 = very large stretches, 0.04 = small blotches |
| Gear does not protect deep enough | protection is a fraction, not a depth rating. Also check the apparel is not at 0 HP |
| Biome behaves like Sunlight | missing `BiomeUnderwaterExtension` - see [Your own biome](#your-own-biome) |
| Whitelisted incident never fires | plain-string typo (no log line), or it is a skyfaller incident whose skyfaller is not whitelisted, or the incident restricts itself by biome and needs `liftBiomeRestriction` |
| Plant is missing from the growing-zone or basin menu | it needs water and no cell of the zone is wet, or it is an HDS plant off its own zone - see [Needing water](#needing-water) |
| Plant dies in a sealed, drained room | it is on a depth zone's `wildPlants` and no land biome's, so it needs a wet cell or a hydroponics basin - see [Needing water](#needing-water) |
| Plant placed but never regrows | rejected by the glow or leafless check - see [Making your plant regrow](#making-your-plant-regrow). The log names plant, biome and reason |
| My pocket map vanished although `destroyOnParentMapAbandoned` is false | its `sourceMap` was an underwater map that got removed (the player left it and it was removed like a vanilla camp, the player abandoned it, or a gravship launch did). HDS destroys every pocket map of a removed underwater map first, whatever the flag says, so nothing is left pointing at a disposed map. An underwater map is removed on leave unless the colony built on it or a colonist / colony-prisoner corpse lies on it or in one of its pocket maps; a spawned player pawn or prisoner in your pocket map also keeps its source map |

---

*Issues*
Please report to https://github.com/Klon501/BETA_HorizonsDeepsea/issues
