# Horizons: Deepsea - Modder Guide

This guide shows you how to make your mod work with Horizons: Deepsea (HDS): your fish living in
the twilight zone, your dive suit keeping a colonist alive at 2500 m, your raid reaching an
underwater colony.

Almost everything is **XML in your own mod**. You never edit an HDS file, and you need no C# unless
you want to ask HDS something while the game runs ([C# API](#c-api)).

## Contents

**Start here**
[How this guide works](#how-this-guide-works) -
[Getting started](#getting-started) -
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
[Storage that keeps its contents dry](#storage-that-keeps-its-contents-dry) -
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

---

# Start here

## How this guide works

Every recipe has the same shape, so you always know where to look:

1. **What it does** - one or two sentences.
2. **Typical uses** - what other modders have built with it.
3. **Steps** - what to write, in order.
4. **Example** - the smallest snippet that works. Copy it and change the defNames.
5. **Fields** - every setting, with its default.
6. **Good to know** - the traps that cost people an evening.

**All examples belong to one imaginary mod**, so the names fit together:

| | |
|---|---|
| Mod name | **Abyssal Frontier** |
| Package ID | `yourname.abyssalfrontier` |
| Def prefix | `AF_` |

Two other made-up mods appear when a recipe patches someone else's content: **Deepwater Fish**
(`nessie.deepwaterfish`, prefix `DWF_`) and **HabTech** (`orbital.habtech`, prefix `HT_`).
Replace them with the mod you are actually patching.

**Snippets show only the HDS part.** Ordinary RimWorld fields such as `graphicData`, `statBases`
for other stats, `costList` or `race` are left out. Write those the way you always do.

---

## Getting started

### The four ways into HDS

Everything in this guide is one of four things. Once you know them, every recipe looks familiar.

| Way | What you write | Example recipe |
|---|---|---|
| **A stat** on your def | `<HDS_DeepseaResistance>0.6</HDS_DeepseaResistance>` | a dive helmet, a deep-sea fish |
| **A mod extension** on your def | `<li Class="horizons.deepsea.Defs.SomeExtension">` | a harpoon gun allowed underwater |
| **A patch** onto an HDS zone | `PatchOperationAdd` onto `BiomeDef[defName="HDS_Underwater_Twilight"]` | your fish spawns in the twilight zone |
| **A list def** of your own | `<HDS_SkyfallerWhitelistDef>` | your skyfaller may land underwater |

List defs of the same type **merge**. Your list adds to the one HDS ships and to every other mod's;
nobody overwrites anybody.

### Step 1: put all HDS content in one gated folder

Your mod should still load cleanly when the player does not have HDS. The reliable way is one folder
that RimWorld only opens when HDS is active.

1. Create the folder `Mods/HorizonsDeepsea/` in your mod, with `Defs/` and `Patches/` inside.
2. List it in your `LoadFolders.xml` with `IfModActive`:

```xml
<loadFolders>
  <v1.6>
    <li>/</li>
    <li IfModActive="horizons.deepsea">Mods/HorizonsDeepsea</li>
  </v1.6>
</loadFolders>
```

3. Put everything HDS-specific in there: patches onto HDS defs, HDS list defs, and mod extensions you
   add to your own defs by patch.

```
AbyssalFrontier/
  About/About.xml
  LoadFolders.xml
  Defs/                       your normal content
  Mods/HorizonsDeepsea/
    Defs/                     HDS list defs (whitelists, gear sets, raids)
    Patches/                  patches onto HDS zones, extensions onto your defs
```

**The one exception is a stat line** on your own def. It can stay in your normal def, because
`MayRequire` on a stat entry drops the line when HDS is missing:

```xml
<statBases>
  <HDS_DeepseaResistance MayRequire="horizons.deepsea">0.71</HDS_DeepseaResistance>
</statBases>
```

### Step 2: know where `MayRequire` works

`MayRequire` is easy to put in the wrong place. It works on:

- a top-level def (`<ThingDef MayRequire="...">`),
- any `<li>` inside a list, and a stat entry,
- the `<li>` children of a `PatchOperationSequence`.

**It does nothing on an `<Operation>` node.** RimWorld runs every operation in a `Patches/` file and
ignores the attribute there. If a patch needs a second mod as well as HDS, wrap it in a sequence and
put `MayRequire` on the `<li>`:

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

If the other mod gets a lot of patches, give it its own load folder instead.

### Step 3: attach an extension to a def you do not own

Use `PatchOperationAddModExtension`. It creates `<modExtensions>` when the def has none and appends
when it already has one, so you never need to know which case you are in:

```xml
<Operation Class="PatchOperationAddModExtension">
  <xpath>Defs/ThingDef[defName="AF_TidalGenerator"]</xpath>
  <value>
    <li Class="horizons.deepsea.Defs.BuildingResistWaterExtension" />
  </value>
</Operation>
```

Always write the **full class name** in `Class="..."`. Almost every extension lives in
`horizons.deepsea.Defs`; the few that do not are named in full in their recipe.

### Step 4: read the field types right

Every field table has a **Type** column. Two of them behave very differently:

| Type | Written as | If the named def does not exist |
|---|---|---|
| `string` (a defName) | `<animal>AF_Cod</animal>` | **silently ignored**, no log line. Safe for content from mods that may not be installed |
| a def reference (`ThoughtDef`, `ThingDef`, ...) | the same XML | **red error** at load. Name only defs you know are there, or put `MayRequire` on the `<li>` |

Almost everything HDS takes is a `string`. The typed exceptions are marked in the tables.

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

### Step 5: check the log

Start the game with your mod and HDS, open the debug log and look for red lines naming your defs.
The most common mistakes are in [Troubleshooting](#troubleshooting).

---

## The five zones

The sea floor is split into five depth zones. Each one is a `BiomeDef`, and most recipes name one of
them.

| defName | Depth range | Fallback depth | How the player gets there |
|---|---|---|---|
| `HDS_Underwater_Sunlight` | 0 - 200 m | 100 | dive gear |
| `HDS_Underwater_Twilight` | 200 - 1000 m | 600 | dive gear |
| `HDS_Underwater_Midnight` | 1000 - 4000 m | 2500 | oceanic elevator tier I |
| `HDS_Underwater_Abyssal` | 4000 - 6000 m | 5000 | oceanic elevator tier II |
| `HDS_Underwater_Hadal` | 6000 - 11000 m | 8000 | oceanic elevator tier III |

A gravship or submarine is an additional way into and out of the three deep zones.

**Pick your numbers from the range, not from the fallback.** A map takes the real depth of its world
tile, so two twilight maps can lie 800 m apart. The fallback depth is only used when a tile has no
depth of its own. Everything that reads depth (hazards, `depthThreshold`, the depth readout) sees
the real value.

`HDS_Ocean_Crust` is the bare-rock world-map biome under the sea floor, not a playable zone. Do not
target it.

---

## What a zone asks for

**One stat protects everything against the deep sea: `HDS_DeepseaResistance`.** It covers oxygen,
drowning and water pressure at once. Colonists get it from gear, genes or implants; animals and
plants carry it on their own def. You rate a thing for the **deepest** zone it should survive, and
every shallower zone is covered by the same number.

| Zone | Pressure load | A plant needs | An animal needs | A colonist is fully safe at |
|---|---|---|---|---|
| Sunlight | `0.125` | `0.125` | anything above `0` | `0.125` |
| Twilight | `0.225` | `0.225` | `0.34` | `0.225` |
| Midnight | `0.500` | `0.50` | `0.71` | `0.50` |
| Abyssal | `0.750` | `0.75` | `0.81` | `0.75` |
| Hadal | `1.000` | `1.0` | `0.86` | `1.0` |

Why plants and animals differ: a plant has to **match** the load. An animal only has to push the
hazard below the harmless threshold of `0.15` (`load * (1 - resistance) < 0.15`). That comparison is
strict, so the animal values are already rounded up: `0.70` in the midnight zone lands exactly on
`0.15` and fails.

There is no partial credit. An animal below the bar never spawns in that zone and suffocates if it
is put there. A plant below it dies within about a day in any cell open to the sea.

### Example: an animal

The stat goes on the race `ThingDef`, never on the `PawnKindDef`:

```xml
<ThingDef ParentName="AnimalThingBase">
  <defName>AF_LanternFish</defName>
  <statBases>
    <HDS_DeepseaResistance MayRequire="horizons.deepsea">0.71</HDS_DeepseaResistance>
  </statBases>
</ThingDef>
```

### Example: a plant

`1.0` is the coral case, good at every depth:

```xml
<ThingDef ParentName="PlantBase">
  <defName>AF_SeaFan</defName>
  <statBases>
    <HDS_DeepseaResistance MayRequire="horizons.deepsea">0.50</HDS_DeepseaResistance>
  </statBases>
  <plant>
    <growMinGlow>0</growMinGlow>
  </plant>
</ThingDef>
```

### Example: someone else's animal

Patches run before inheritance, so an animal that inherits `statBases` from its parent has no node of
its own to add to. A conditional handles both cases: `match` adds to an existing node, `nomatch`
creates one, and inheritance merges it with the parent's list later.

```xml
<Operation Class="PatchOperationConditional">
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
```

Write **one operation per def**. A conditional over `defName="A" or defName="B"` takes the `match`
branch as soon as one of them has the node and skips the other.

### Good to know

- **The stat protects, it does not place.** What spawns in a zone is the zone's `wildAnimals` and
  `wildPlants` list ([Animals](#animals), [Plants](#plants-terrain-rocks-ores)). You usually need both:
  the list to make it appear, the stat to let it live.
- An animal on a zone list with too low a stat simply never appears there.
- Putting a plant on a zone's `wildPlants` also makes it **need** water. For a plant that grows wet and
  dry, use the stat alone - see [Needing water](#needing-water).
- `race.waterCellCost` is about pathing, not survival. A duck that paddles a river still drowns at
  4000 m.

---

## I want to ...

**Pawns and gear**

| I want to | Recipe |
|---|---|
| make apparel give air and resist pressure | [Apparel: oxygen and pressure](#apparel-oxygen-and-pressure) |
| protect through a gene, hediff or implant | [Genes](#genes) (same stat) |
| make a suit work only with its helmet | [Suit and helmet as a set](#suit-and-helmet-as-a-set) |
| light up the sea floor with my dive suit | nothing to do - [The diver light](#the-diver-light) |
| turn that light off or retune it | [The diver light](#the-diver-light) |
| let my species breathe water | [Aquatic species](#aquatic-species) |
| protect my animal or plant against depth | [What a zone asks for](#what-a-zone-asks-for) |
| make my vacuum gear or air system count | [Vacuum gear and your own air system](#vacuum-gear-and-your-own-air-system) |
| add my own depth-scaled illness | [Your own depth hazard](#your-own-depth-hazard) |
| have raiders wear my dive kit | [Dive gear sets for NPCs](#dive-gear-sets-for-npcs) |

**World content**

| I want to | Recipe |
|---|---|
| spawn my animals in a zone | [Animals](#animals) |
| change how much life a zone holds | [How much life a zone holds](#how-much-life-a-zone-holds) |
| add plants, terrain, rocks or ores | [Plants, terrain, rocks, ores](#plants-terrain-rocks-ores) |
| make a plant a crop | [Underwater crops](#underwater-crops) |
| make a plant grow only in water | [Needing water](#needing-water) |
| make a plant grow wet and dry | [Needing water](#needing-water) |
| add diseases to a zone | [Diseases](#diseases) |
| keep HDS content off my terrain | [Tell HDS how a terrain behaves as water](#tell-hds-how-a-terrain-behaves-as-water) |
| scatter my things on a zone's maps | [Landmarks on a map](#landmarks-on-a-map) |
| put my landmark on the sea-floor globe | [Landmarks on the world map](#landmarks-on-the-world-map) |
| run my GenStep only on some tiles | [Gen steps: where they may run](#gen-steps-where-they-may-run) |
| add a themed map type (wreck field, nest) | [Seabed shapes](#seabed-shapes) |
| place loot crates that are not free to pick up | [Where loot belongs](#where-loot-belongs) |
| turn my biome into a sea-floor region | [Your own biome](#your-own-biome) |

**Buildings, weapons, threats**

| I want to | Recipe |
|---|---|
| run my generator on the sea floor | [Buildings outdoors](#buildings-outdoors) |
| keep items in my storage from rotting underwater | [Storage that keeps its contents dry](#storage-that-keeps-its-contents-dry) |
| make my wall or material hold the sea back | [Watertight walls and materials](#watertight-walls-and-materials) |
| use my weapon underwater | [Weapons](#weapons) |
| allow or block my ability underwater | [Abilities and targeters](#abilities-and-targeters) |
| give my faction bases on the sea floor | [Settle a faction on the sea floor](#settle-a-faction-on-the-sea-floor) |
| let my faction raid underwater | [Underwater raids](#underwater-raids) |
| let my incident fire underwater | [Let an incident fire underwater](#let-an-incident-fire-underwater) |
| keep my ritual off the sea floor | [Rituals underwater](#rituals-underwater) |
| limit my world condition by depth | [World conditions](#world-conditions) |
| let my weather run underwater | [Weather](#weather) |
| let my skyfaller land underwater | [Skyfallers](#skyfallers) |
| add an ambient or mood event | [Your own ambient event](#your-own-ambient-event) |
| keep my quest off the sea floor | [Keep a quest off the sea floor](#keep-a-quest-off-the-sea-floor) |
| put my quest site on the sea floor | [Quest sites on the sea floor](#quest-sites-on-the-sea-floor) |
| build a quest chain without C# | [Quest chains and research parts](#quest-chains-and-research-parts) |
| add a ship hull class | [Your own hull](#your-own-hull) |

---

# Pawns and gear

## Apparel: oxygen and pressure

**What it does.** Gives apparel a deep-sea rating, so a colonist wearing it can breathe and survive
the pressure.

**Typical uses.** A rebreather mask, a hardsuit, a pressure helmet, a cheap shallow-water snorkel.

**Steps**

1. Pick the deepest zone the gear should be safe in ([table](#what-a-zone-asks-for)).
2. Split that number over the pieces of the kit.
3. Put each piece's share in its `equippedStatOffsets`.

```xml
<ThingDef ParentName="ApparelMakeableBase">
  <defName>AF_RebreatherMask</defName>
  <equippedStatOffsets>
    <HDS_DeepseaResistance MayRequire="horizons.deepsea">0.60</HDS_DeepseaResistance>
  </equippedStatOffsets>
</ThingDef>
```

That is the whole API. Nothing to register.

**The same stat from other sources**

| Source | Field |
|---|---|
| Worn apparel | `<equippedStatOffsets>` on the ThingDef |
| A species, always on | `<statBases>` on the race ThingDef |
| A gene | `<statOffsets>` on the GeneDef |
| A hediff, implant or surgery | `<statOffsets>` on the HediffDef stage |

**Good to know**

- **Everything adds up** and caps at 1. HDS's own kit splits suit 0.70, helmet 0.30, tank 0.15.
- **It is a depth rating.** Anything short of the zone's demand slows the harm, it does not stop it.
  0.5 is a comfortable midnight-zone suit and a death sentence in the hadal zone.
- Broken apparel (0 HP) still gives its `equippedStatOffsets`. Only [set bonuses](#suit-and-helmet-as-a-set)
  check hit points.
- Vacuum protection supplies **air only**, never pressure. See the next recipe.
- No mod extension can set this value. Only the stat.
- NPCs do not pick up loose apparel; they are dressed from [dive gear sets](#dive-gear-sets-for-npcs).
- **Upgrading from an old HDS version?** `HDS_OxygenSupply` and `HDS_PressureResistance` are gone.
  Rename them to `HDS_DeepseaResistance` and keep the old pressure number. HDS logs one red error at
  startup naming every def that still uses a dead stat.

---

## Vacuum gear and your own air system

**What it does.** Explains how Odyssey's `VacuumResistance` and HDS's stat work together, so your
vacsuit or life-support mod behaves sensibly underwater.

**The rule in one line: vacuum resistance is air, not a hull.** A vacsuit holds 1 atm in against
0 atm outside. It does nothing against 300 atm pushing in. So it lets a pawn breathe at any depth,
but it does not stop the pressure.

| Hazard | Reads |
|---|---|
| Pressure, crush, pressure shock | `HDS_DeepseaResistance` |
| Oxygen, hypoxia, drowning while downed | the higher of `HDS_DeepseaResistance` and `VacuumResistance` |

**What that means for your mod**

| You have | Result underwater |
|---|---|
| Vacuum gear, nothing else | breathes everywhere. Fine in the sunlight zone, crushed from the twilight zone on |
| Vacuum gear that should also hold pressure | add `HDS_DeepseaResistance` to its `equippedStatOffsets`, like dive gear |
| An air system that should not seal against pressure | give it `VacuumResistance` |
| An air system that should do both | give it `HDS_DeepseaResistance` |
| A gene or hediff with `VacuumResistance` | gives air, the same as gear |

**Good to know**

- Vanilla's vacsuit (0.32) and vacsuit helmet (0.69) together give full air.
- Everything that asks "is this pawn geared for diving?" reads `HDS_DeepseaResistance` alone: the
  caravan gate, auto-dress, flood path costs, NPC gear and the retreat-to-air job. A vacsuit wearer
  counts as ungeared there.
- Without Odyssey the vacuum stat does not exist, and the oxygen channel reads `HDS_DeepseaResistance`
  alone.
- It only works one way: a rebreather grants no vacuum resistance in space.
- Mechanoids take no underwater hazard above the midnight zone and no hypoxia at any depth.
- Read the result in C# with `HorizonsDeepseaApi.GetPawnAirSupply(pawn)` (air) and
  `GetPawnProtection(pawn)` (pressure).

---

## Suit and helmet as a set

**What it does.** Adds a bonus that only counts while two specific pieces are worn together.

**When you need it.** Only when half a kit must be worth **exactly nothing**. Usually you do not:
splitting 0.4 / 0.6 across the two pieces already means "only the pair seals", and each piece then
shows what it does. No HDS kit uses the set bonus.

**Steps**

1. Put the extension on one piece, normally the body.
2. Name the other piece in `requiredCompanion`.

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
| `requiredCompanion` | `ThingDef` | *(unset)* | the other piece. Typed reference: a companion from another mod belongs in a patch that only loads with that mod |
| `protection` | `float` | `1.0` | added once the set is complete |

**Good to know**

- Both pieces must be above 0 HP.
- The bonus is added **on top of** the pieces' own stats.

---

## The diver light

**What it does.** A colonist in a sealed dive kit lights up the dark sea floor around them.

**It is free.** Worn apparel that adds up to at least `0.75` `HDS_DeepseaResistance` lights up on its
own. Half a kit stays dark on purpose. Genes and hediffs light nothing - only worn gear does.

**Steps, only if you want to change it**

1. Put the extension on the piece that carries the lamp (normally the helmet).
2. Set the fields you want to change. Leave the rest out.

```xml
<ThingDef ParentName="ApparelMakeableBase">
  <defName>AF_HardsuitHelmet</defName>
  <modExtensions>
    <li Class="horizons.deepsea.Defs.DiverLightExtension">
      <glowRadius>14</glowRadius>
      <glowColor>(190,225,255,0)</glowColor>
    </li>
  </modExtensions>
</ThingDef>
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `emitsLight` | `bool` | `true` | `false` turns the light off for the **whole outfit**, whatever the other pieces say |
| `requiresSealedGear` | `bool` | `true` | `false` makes a headlamp that burns even without a sealed kit |
| `glowRadius` | `float` | `-1` (default 9) | radius in cells. Negative keeps the default |
| `overlightRadius` | `float` | `-1` (default 3) | fully lit core in cells. Negative keeps the default |
| `glowColor` | `ColorInt` | warm near-white | components **0 - 255** |

**Good to know**

- Several lamps: the largest radius wins. A second lamp never dims a diver.
- Broken apparel adds nothing.
- To retune every diver light at once, patch `HDS_DiverLightGlower`.

---

## Genes

**What it does.** A gene that adapts a xenotype to the deep sea.

**Typical uses.** Gill-folk, pressure-hardened deep dwellers, a half-adapted xenotype that still
needs a helmet.

**Steps**

1. Gate the gene on Biotech with `MayRequire="Ludeon.RimWorld.Biotech"`.
2. Add `HDS_DeepseaResistance` to `statOffsets`.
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
    <HDS_DeepseaResistance MayRequire="horizons.deepsea">0.60</HDS_DeepseaResistance>
  </statOffsets>
</GeneDef>
```

At 0.60 a gillfolk pawn is safe into the midnight zone, but not deeper without gear on top.

**Balance against HDS's two genes**

| Gene | `HDS_DeepseaResistance` | Cpx | Met | Arc | Vanilla counterpart |
|---|---|---|---|---|---|
| `HDS_AbyssalAdaptation_Partial` | 0.45 | 1 | -1 | - | `VacuumResistance_Partial` |
| `HDS_AbyssalAdaptation_Total` | 1.0 | 3 | 0 | 1 | `VacuumResistance_Total` |

**Good to know**

- `statOffsets` **add**. To lift a species from 0.50 to 0.75, declare `0.25`.
- A gene gives air **and** pressure together. Only `VacuumResistance` gives air alone.
- Because it is a vanilla `statOffsets`, your number shows in the gene tooltip and the xenotype editor.
- When a pawn has two genes with the same exclusion tag, vanilla decides: a xenogene beats an
  endogene, and between two of the same kind the lower `displayOrderInCategory` wins.

---

## Aquatic species

**What it does.** Makes a species (animal or humanlike) survive underwater on its own body.

**Typical uses.** Fish, eels, seals, a merfolk race.

**Steps**

1. Pick the deepest zone the species lives in, and read its value from the
   [animal column](#what-a-zone-asks-for).
2. Put `HDS_DeepseaResistance` in the race `ThingDef`'s `statBases`.
3. Set `race.waterCellCost` so it swims instead of wading.
4. To make it **spawn** somewhere, add it to a zone list as well ([Animals](#animals)).

```xml
<ThingDef ParentName="AnimalThingBase">
  <defName>AF_ReefEel</defName>
  <statBases>
    <HDS_DeepseaResistance MayRequire="horizons.deepsea">0.71</HDS_DeepseaResistance>
  </statBases>
  <race>
    <waterCellCost>1</waterCellCost>
  </race>
</ThingDef>
```

The stat defaults to `0`, so a land animal on an ocean map suffocates without any list naming it.
There is no tag, no blacklist and nothing else to declare.

**How the stat works.** Exposure climbs and never plateaus. Protection slows the climb: `0.9` means
the creature takes ten times as long to die, not that it survives. Only `1.0` stops a hazard outright,
exactly like `VacuumResistance` in Odyssey. For animals HDS answers the question once: an animal whose
rating makes its zone harmless is skipped by the hazards entirely, and the spawn check uses the same
rule, so "may spawn here" and "survives here" can never disagree.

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

- The stat must be **on the def**. A pawn that reads 100% oxygen at runtime (insect, drone, Anomaly
  entity) is still not an aquatic species.
- Submarine traders and visitors bring no animals at all. The vehicle is the pack animal.
- HDS patches the vanilla sea mammals itself (seals, sea lions, walruses, otters): just enough for a
  shallow map, lethal deeper. `docs/architecture/cross-mod-biomes.md` derives every value.

### Species the sea cannot touch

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
- Immune is not aquatic: nothing spawns the race in the ocean for you ([Animals](#animals)).
- The corpse is not covered; it rots by the normal underwater rules.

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

What this does: nothing above 600 m. Below that, severity climbs by 0.012 per check (about every
250 ticks), reduced by the pawn's oxygen protection. The cap rises with depth and reaches 0.80 at
2500 m. Above 600 m the hediff is removed.

| Field | Type | Default | Meaning |
|---|---|---|---|
| `depthThreshold` | `float` | `0` | metres before it starts. Shallower, the hediff is removed |
| `severityPerCheck` | `float` | `0.01` | added per check, scaled by `1 - protection`. Useful range 0.005 - 0.05 |
| `maxSeverityDepth` | `float` | `200` | depth at which `maxSeverity` is reached |
| `maxSeverity` | `float` | `1.0` | hard cap at any depth |
| `protectionSource` | `enum` | `None` | `None`, `Oxygen` or `Pressure` |
| `individualSensitivity` | `FloatRange` | `1~1` | per-pawn factor, rolled once for life. Scales rate **and** cap |
| `invertProtection` | `bool` | `false` | protection becomes the **cause** of the hazard |

**Good to know**

- Thresholds are metres, not zones ([ranges](#the-five-zones)). `600` starts halfway into the twilight
  zone; `200` would hit every twilight map.
- `severityPerCheck` is the **net** climb. HDS cancels your `severityPerDay` while the pawn is
  exposed, so do not compensate for it.
- Severity above the current cap is walked down by `severityPerDay`, so a pawn carries the illness up
  with them for a while.

---

## Dive gear sets for NPCs

**What it does.** Defines a complete dive kit that raiders, site pawns and visitors are dressed in
when they arrive underwater.

**Typical uses.** A medieval bronze diving bell suit for tribal raiders, a spacer hardsuit for
high-tech factions.

**Steps**

1. Write an `HDS_DiveGearSetDef` listing the apparel pieces.
2. Make sure the pieces add up to `1.0` `HDS_DeepseaResistance`, or set `fullProtection` to `false`.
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
| `fullProtection` | `bool` | `true` | claims the pieces reach 1.0. Checked at startup |
| `selectionWeight` | `float` | `1.0` | relative weight in the pool |
| `minTechLevel` / `maxTechLevel` | `enum TechLevel` | `Undefined` (no limit) | `Neolithic`, `Medieval`, `Industrial`, `Spacer`, ... |

**Good to know**

- No apparel is hardcoded in HDS. Every loaded set joins the pool automatically.
- A set is always applied **whole**. Its protection comes from the pieces' own stats.
- A set claiming `fullProtection` that falls short of 1.0 logs a config error with the real number
  and is never handed out.
- Pawns already sealed by race, gene or own gear are skipped.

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

---

# World content

## Animals

**What it does.** Makes your animal spawn on the sea floor of a zone.

**There is no HDS def for this.** A zone's vanilla `wildAnimals` list is the whole whitelist: an
animal spawns on a sea-floor map only if a zone there lists it.

**Steps**

1. Give the race the right `HDS_DeepseaResistance` ([Aquatic species](#aquatic-species)). Without it,
   it never appears.
2. Patch it onto the `wildAnimals` of each zone it should live in.

```xml
<Operation Class="PatchOperationAdd">
  <xpath>Defs/BiomeDef[defName="HDS_Underwater_Twilight"]/wildAnimals</xpath>
  <value>
    <li><animal>AF_LanternFish</animal><commonality>2.0</commonality></li>
    <li MayRequire="nessie.deepwaterfish"><animal>DWF_Hatchetfish</animal><commonality>1.1</commonality></li>
  </value>
</Operation>
```

**What HDS works out for you**

| Used for | Read from |
|---|---|
| Predator Activity event | `race.predator` |
| Migrating Fish Swarm event | every listed animal that is not a predator |
| Manhunter packs | the same zone list |
| Group size | `PawnKindDef.wildGroupSize` |
| How much spawns | `animalDensity` on the zone ([How much life a zone holds](#how-much-life-a-zone-holds)) |

There is no `predator`, `schooling` or `aquatic` field to set. To keep your animal out of manhunter
packs, set `canArriveManhunter` to `false` on its PawnKindDef.

---

## Plants, terrain, rocks, ores

**What it does.** Adds your flora, ground or stone to a zone.

**All of it is vanilla `BiomeDef` fields.** Patch the zone like any other biome:

| What | Field | Entry |
|---|---|---|
| Plants | `wildPlants` | `<li><plant/><commonality/></li>` |
| Terrain | `terrainsByFertility`, `terrainPatchMakers` | `<li><terrain/><min/><max/></li>` |
| Rocks | `extraRockTypes`, `forceRockTypes` | plain `ThingDef` lists |
| Diseases | `diseases` | see [Diseases](#diseases) |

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

**Before you add a plant, read [Underwater crops](#underwater-crops)**: being on a zone list changes
where the plant may grow.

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

**Other ways to change the geology**

- **A whole zone at once:** patch the GenStepDef `HDS_GenStep_Rocks_<Zone>` (`<Zone>` is `Sunlight`,
  `Twilight`, `Midnight`, `Abyssal` or `Hadal`). It runs on every map of that zone.
- **A new ore deposit:** add an `HDS_MapFeatureDef` with `spawnType` `Ore`. Every such def is
  scattered on every sea-floor map.

---

## How much life a zone holds

**What it does.** Changes the amount of wildlife, not the kinds.

Adding species to a list says **what** may spawn, never **how much**. So any number of mods can widen
a zone's pool without crowding it. The amount is two vanilla fields on the zone:

| Field | Unit |
|---|---|
| `animalDensity` | ecosystem weight per 10 000 cells. This is **biomass, not headcount** |
| `plantDensity` | share of cells. `1.00` = 10 000 plants per 10 000 cells (vanilla Grasslands) |

What HDS ships:

| Zone | `animalDensity` | `plantDensity` |
|---|---|---|
| Sunlight | 1.7 | 0.07 |
| Twilight | 1.3 | 0.014 |
| Midnight | 0.8 | 0.0045 |
| Abyssal | 0.5 | 0.0015 |
| Hadal | 0.5 | 0.0022 |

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

---

## Underwater crops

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
3. Patch the plant onto the `wildPlants` of each zone that should grow it
   ([Plants](#plants-terrain-rocks-ores)).

| Plant field | Effect underwater |
|---|---|
| `plant.sowTags` with `Ground` | makes it a crop wherever a zone lists it |
| `plant.sowResearchPrerequisites` | optional, enforced by vanilla |
| `plant.mustBePermanentDarknessToSow` | works: the midnight zone and deeper are permanently dark |
| `plant.interferesWithRoof` | **avoid**: the midnight zone and deeper are roofed everywhere |
| `plant.fertilityMin` | keep it low. HDS lowers vanilla's "fertility too low" bar on its maps to the lowest `fertilityMin` among the zone's crops |

A commonality of `0` removes the plant from the menu entirely. Use a small value for something that
should be farmable but rare in the wild.

**Cross-mod crops go on an HDS zone**, never on the other mod's biome. Add them as
`<li MayRequire="their.package.id">` to the zone's `wildPlants`. Patching their biome instead makes
HDS treat that biome's flora as sea flora, and every unlisted plant of theirs then dies on a flooded
map of it.

### Surviving exposure

A plant in a cell open to the sea **stops growing and dies within about a day**. It shows as *dying*
in the inspect pane, like a cave plant without light. Reseal the room in time and it recovers.

A plant is spared when any of these holds:

| Spared because | Meaning |
|---|---|
| its `HDS_DeepseaResistance` covers the zone | the plant's own rating in `statBases` |
| `plant.treeCategory` is `Super` | the special trees (anima, gauranlen, polux, harbinger, archean) and their subplants. Derived from the vanilla flag, so a modded special tree that sets it is covered |
| the zone's `wildPlants` lists it | it belongs on this sea floor, wild or sown |
| it is sowable in any ocean zone | a declared sea crop stays alive off its home zone |
| the biome has no plant list at all | HDS leaves maps it does not own alone |

Surviving is not growing: a special tree still needs `growMinGlow` light, so a sapling below the
sunlight zone needs a lamp.

### Needing water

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
| a plant that grows wet **and** dry | keep it off every zone's `wildPlants` and give it `HDS_DeepseaResistance` in `statBases` (0.125 sunlight, 0.225 twilight, 0.50 midnight, 0.75 abyssal, 1.0 hadal). It survives open water but will not spawn wild on the sea floor |

Adding a **land** plant to a zone list keeps it a land plant: a plant a land biome already lists never
starts demanding water.

When sowing is refused, the tooltip says which rule spoke:

| Key | Refused because |
|---|---|
| `HDS.Farming.SowBlockedDry` | the plant needs water and no cell of the zone is wet or has a basin |
| `HDS.Farming.SowBlockedExposed` | the plant does not survive exposure and the zone is open to the sea |
| `HDS.Farming.SowBlockedBiome` | an HDS plant off its own zone. Never applies to your plants |

### Reading it back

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

### What ships

| Plant | Zones | Notes |
|---|---|---|
| `HDS_Plant_Kelp` | Sunlight, Twilight | the starting crop: 8 `HDS_RawKelp`, edible raw |
| `HDS_Plant_Seagrass` | Sunlight | not sowable, but grazers eat it (like vanilla moss). Only on floors with fertility 0.05 or more |
| `HDS_Plant_TallSeagrass` | Sunlight | the tall-grass twin of seagrass, in its own meadows |
| seven corals | various | scenery only: not sowable, cutting them yields nothing |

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

## Diseases

**What it does.** Adds a disease that can strike colonists in a zone.

**Steps**

1. Write a normal disease `IncidentDef`.
2. Patch it onto the zone's `diseases` list.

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

## Tell HDS how a terrain behaves as water

**What it does.** Tells HDS whether a terrain is water, how deep, and whether HDS may spawn things on
it.

**When you need it.** Only when HDS would guess wrong. HDS derives everything from vanilla data, so
most terrain needs nothing. Typical cases: a modded water terrain with unusual tags, or a terrain
HDS should keep its content off (like vanilla Marsh).

```xml
<TerrainDef>
  <defName>AF_AbyssalOoze</defName>
  <modExtensions>
    <li Class="horizons.deepsea.Defs.TerrainWaterExtension">
      <depth>Deep</depth>
      <category>Ocean</category>
    </li>
  </modExtensions>
</TerrainDef>
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `blocksContent` | `bool` | `false` | keeps every HDS spawner off this terrain |
| `depth` | `HDS_WaterDepth?` | derived | `None`, `Shallow`, `ChestDeep` or `Deep` |
| `category` | `WaterCategory?` | derived | `Lake`, `River` or `Ocean`. Picks the map type when a pawn dives in |
| `depthFraction` | `float?` | derived | 0 to 1, how submerged a pawn standing in it counts as |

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
  inherits from a water base and declares its own tags, add `<li>Water</li>` back or set `depth`
  yourself. Dropping `ShallowWater` makes a shallow terrain count as `ChestDeep`, which is divable.
- `ChestDeep` is divable, but a pawn standing in it does not swim.
- For terrain you own, declaring no affordance beyond Walkable also keeps HDS content off it.
- This only describes behaviour. Where a terrain is **generated** is `terrainsByFertility` on the zone.

---

## Landmarks on a map

**What it does.** Scatters a cluster of your things on some maps of a zone.

**Typical uses.** A sunken buoy, a wrecked probe, a cairn of old anchors.

**Steps**

1. Pick the zone.
2. Add `HDS_DeepLandmarkConfigExtension` to its BiomeDef by patch.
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
    <li Class="horizons.deepsea.Defs.HDS_ZoneMutatorExtension">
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

## Gen steps: where they may run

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
3. Add the mutator to HDS's whitelist.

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
<Operation Class="PatchOperationAdd">
  <xpath>Defs/HDS_OceanMutatorWhitelistDef[defName="HDS_OceanMutators_Default"]/allowedMutators</xpath>
  <value>
    <li>AF_Mutator_UrchinBarren</li>
  </value>
</Operation>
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
| `GenStep_Underwater_ScatterSeabedThings` | `thingDefs`, `prefixes`, `countPer10kCells`, `countByDepth` |
| `GenStep_Underwater_SealedVault` | see [Where loot belongs](#where-loot-belongs) |

The weighted tables (`thingDefs`, `loot`) are vanilla `List<ThingOption>`: one element per def, named
after the def, the weight as its text (`<AF_Debris>1.0</AF_Debris>`). A def from an optional mod
takes `MayRequire` on its own element.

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
2. Run it from a mutator, a biome or a site (see [Gen steps](#gen-steps-where-they-may-run)).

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
| `countByDepth` | `SimpleCurve` | none | multiplier over depth in metres |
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
animal without `HDS_DeepseaResistance` from an adopted biome automatically. When that is not enough,
the extension takes lists - a whitelist **or** a blacklist per channel, never both:

| Field | Type | Meaning |
|---|---|---|
| `animalWhitelist` / `animalBlacklist` | `List<PawnKindDef>` | which of the biome's animals stay |
| `plantWhitelist` / `plantBlacklist` | `List<ThingDef>` | the same for plants. Plants get no automatic filter |
| `waterTerrainReplacement` | `TerrainDef` | what replaces surface water the biome would place |
| `allowSuffocatingAnimals` | `bool` | `true` turns the automatic animal filter off |

The two adopted Wayward Biomes biomes are complete examples: `Mods/ZWBLotusWilds/Patches/`.

---

# Buildings, weapons, threats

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
    <li Class="horizons.deepsea.Defs.BuildingResistWaterExtension" />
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

**Someone else's building:** the same extension by patch - copy `Patches/HDS_Patch_WaterproofConduit.xml`.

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
<Operation Class="PatchOperationAddModExtension">
  <xpath>Defs/ThingDef[defName="AF_SealedCrate"]</xpath>
  <value>
    <li Class="horizons.deepsea.Defs.PreserveContentsUnderwaterExtension" />
  </value>
</Operation>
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

HDS keeps no material list. It uses the same data Odyssey uses for vacuum, so **a wall that leaks air
in space leaks water underwater**. It asks, in order:

1. `watertight` on the **building**, if you set it.
2. `watertight` on the **stuff**, if you set it.
3. Vanilla: `building.isAirtight` on the def, then `stuffProps.isAirtight` on the material.
   `alwaysExchangeVacuum` always leaks.

In unmodded RimWorld six materials are watertight: steel, plasteel, silver, gold, uranium and
bioferrite. Stone blocks, wood, jade, obsidian, cloth, leather and wool are porous. A def that says
nothing about airtightness counts as watertight.

**A material of your own** - the extension goes on the item def, not inside `<stuffProps>`:

```xml
<ThingDef ParentName="ResourceBase">
  <defName>AF_AbyssalAlloy</defName>
  <modExtensions>
    <li Class="horizons.deepsea.Defs.WatertightExtension">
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
    <li Class="horizons.deepsea.Defs.WatertightExtension">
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

## Weapons

**What it does.** Allows a weapon to be used underwater. Weapons are **blocked underwater unless
allowed**.

**Option 1: on the weapon itself** (wins over every list):

```xml
<ThingDef ParentName="BaseHumanMakeableGun">
  <defName>AF_HarpoonGun</defName>
  <modExtensions>
    <li Class="horizons.deepsea.Defs.WeaponAllowedUnderwaterExtension">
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
    <li Class="horizons.deepsea.Defs.VerbAllowedUnderwaterExtension">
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

For a faction you do not own, add the same `layerWhitelist` by `PatchOperationAdd`.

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

---

## Underwater raids

**What it does.** Lets your faction raid underwater colonies, arriving with dive gear.

**Steps**

1. Give the faction ocean access ([Settle a faction](#settle-a-faction-on-the-sea-floor)) and a
   `Combat` entry in `pawnGroupMakers`.
2. Add it to HDS's raid def by patch. **Only the first loaded `HDS_UnderwaterRaidDef` is read**, so do
   not ship your own - patch `HDS_UnderwaterRaid_Default`:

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
    <li Class="horizons.deepsea.Defs.HDS_WeatherEffectExtension">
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
      <li Class="horizons.deepsea.Defs.HDS_EventLinkExtension">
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
| `deepSeaOnly` | `bool` | `false` | deep maps only |
| `minDepthMeters` / `maxDepthMeters` | `float` | `0` / no limit | depth band |
| `depthCommonalityByDepth` | `SimpleCurve` | none | weight over depth, instead of the min/max pair |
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
`race.predator` ([Animals](#animals)).

### Sounds that may be missing or should fall silent

- **A clip that may not exist:** use the grain
  `<li Class="horizons.deepsea.Defs.AudioGrain_HDS_OptionalClip"><clipPath>...</clipPath></li>`. It plays
  the clip if the file exists and a short silence (`silenceRange`) if not, without a red error.
- **A sound that should go quiet during HDS's deep-sea silence event:** map
  `<inParam Class="horizons.deepsea.Defs.SoundParamSource_HDS_OceanSilence" />` onto
  `SoundParamTarget_Volume`. It is 1 normally and fades to 0 while the silence runs.

---

## Keep a quest off the sea floor

**What it does.** Stops a quest from being offered to an underwater colony when its pawns could never
arrive there.

**Symptom without it:** `could not find a legal arrival mode, current method: EdgeWalkIn`, and nobody
arrives.

Add `HDS_Layer_Ocean` to the quest's vanilla `layerBlacklist`:

```xml
<Operation Class="PatchOperationAdd">
  <xpath>Defs/QuestScriptDef[defName="AF_BeggarsAtTheGate"]</xpath>
  <value>
    <layerBlacklist>
      <li>HDS_Layer_Ocean</li>
    </layerBlacklist>
  </value>
</Operation>
```

**Good to know**

- HDS catches unlisted cases late: the quest ends quietly and the log names it. If it names yours,
  add it to the blacklist.
- Quests arriving by drop pod, shuttle or site are never affected.
- Example: `DLC/Ideology/Patches/HDS_QuestLayerBlacklist.xml`.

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
  list) and `oceanFactions` (default `true`: also every faction with `HDS_Layer_Ocean` in its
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

## Your own hull

**What it does.** Adds a ship hull class for keel-built ships.

Needs Vehicle Map Framework (`OELS.VehicleMapFramework`); without it HDS's `Ships/` folder never
loads. Ships are built from a keel (`HDS_ShipKeel`) and hull planks (`HDS_HullPlank`), and on launch
become the smallest hull class that fits.

**How ships move**

- A ship steers once something gives it a `Movement` role: `HDS_ShipHelm`, or VMF's driver seat.
- Hulls have `MoveSpeed` 0.05; each `HDS_ShipMast` adds 2.5. Without a mast the ship does not move.
  Use 0.05 for your class too: exactly 0 makes it immobile forever.
- Your own sail or engine is a `VehicleMapFramework.CompProperties_BuildableUpgrades` with a
  `Vehicles.StatUpgrade` on `MoveSpeed`. Add `horizons.deepsea.Ships.PlaceWorker_ShipDeck` so it can
  stand on hull planks in the dock.
- Boat caravans stay on the surface layer. They cannot descend to the sea floor.

### Your own hull class

**Steps**

1. Inherit a `Vehicles.VehicleDef` from `HDS_ShipClassBase` with an **odd** `size` in both directions.
2. Repeat the same `size` in `VehicleMapFramework.VehicleMapProps`.
3. Give it its own `VehicleBuildDef` from `HDS_ShipClassBuildBase`. Without one, Vehicle Framework
   generates a buildable blueprint for it.

```xml
<Vehicles.VehicleDef ParentName="HDS_ShipClassBase">
  <defName>AF_ShipClass_Galleon</defName>
  <label>galleon</label>
  <buildDef>AF_ShipClass_Galleon_Blueprint</buildDef>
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
  <defName>AF_ShipClass_Galleon_Blueprint</defName>
  <label>galleon</label>
  <size>(19, 35)</size>
  <thingToSpawn>AF_ShipClass_Galleon</thingToSpawn>
</Vehicles.VehicleBuildDef>
```

**More planks per keel** come from the stat `HDS_HullCapacity`. A facility building with `statOffsets`
on it raises the limit like `HDS_ShipFrame` does, once you add it to the keel's
`linkableFacilities`:

```xml
<Operation Class="PatchOperationAdd">
  <xpath>Defs/ThingDef[defName="HDS_ShipKeel"]/comps/li[@Class="CompProperties_AffectedByFacilities"]/linkableFacilities</xpath>
  <value>
    <li>AF_ShipCrane</li>
  </value>
</Operation>
```

---

# C# API

**What it does.** Lets a mod that already ships code ask HDS questions at runtime: is this map
underwater, how protected is this pawn, how much water stands in this cell.

**Prefer XML wherever both work.** The XML recipes above keep working across HDS versions.

**Steps**

1. Reference `Mod/HorizonsDeepsea/Assemblies/HorizonsDeepsea.dll` (reference only, do not copy it).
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
            && HorizonsDeepseaApi.GetPawnProtection(pawn) < 0.5f;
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
| How protected is the pawn right now (pressure)? | `GetPawnProtection(pawn)` |
| How much air does it have, vacuum resistance included? | `GetPawnAirSupply(pawn)` |
| What does one apparel def give on its own? | `ProtectionOfApparel(def)` / `ApparelSealsAgainstPressure(def)` |
| Does a species breathe water unaided? | `IsAquaticRace(raceDef)` / `IsAquaticAnimal(pawn)` |
| Does a species ignore depth hazards in every zone? | `IsRaceImmuneToDepthHazards(raceDef)` |
| Does a pawn ignore them where it stands? | `IsImmuneToDepthHazards(pawn)` |
| Either of the two at one specific depth? | `IsRaceImmuneToDepthHazards(raceDef, depthMeters)` / `IsImmuneToDepthHazards(pawn, depthMeters)` |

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
- The apparel calls read only `equippedStatOffsets`. A set bonus piece reports `0` on its own; use
  `GetPawnProtection` to see it.
- The aquatic calls mean **full** self-sufficiency: a seal is not aquatic to them. They read the raw
  def, so air from `VacuumResistance` does not count.
- `GetPawnAirSupply` is never below `GetPawnProtection`; the difference is what vacuum resistance adds.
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
| `Could not find type named horizons.deepsea...` without HDS installed | HDS content outside the gated folder. See [Getting started](#step-1-put-all-hds-content-in-one-gated-folder) |
| `Patch operation ... failed` without HDS or another mod | `MayRequire` on an `<Operation>` does nothing. Use the gated folder or a sequence ([Step 2](#step-2-know-where-mayrequire-works)) |
| My extension is ignored | `Class` needs the **full** name, e.g. `horizons.deepsea.Defs.WatertightExtension`. A typo fails silently |
| Animal spawns but dies at once | listed but not survivable: its race's `HDS_DeepseaResistance` is too low for that zone ([table](#what-a-zone-asks-for)) |
| Animal never spawns | survivable but not listed. The stat registers nothing - add it to a zone's `wildAnimals` ([Animals](#animals)). Or listed with too low a stat |
| Gear does not protect deep enough | the pieces add up to less than the zone needs: 0.125 / 0.225 / 0.50 / 0.75 / 1.0. Also check nothing is at 0 HP if you use a set bonus |
| Terrain never appears | its fertility band is never reached (noise clusters around 0.5, so a band starting at 0.9 gets almost nothing), it is a water terrain, or your biome ships its own `terrainsByFertility` |
| Terrain is speckled, not patchy | `terrainVarietyFrequency` too high. 0.015 = large stretches, 0.04 = small blotches |
| Biome behaves like the sunlight zone | missing `BiomeUnderwaterExtension` ([Your own biome](#your-own-biome)) |
| Allowed incident never fires | a typo in the string (no log line), its skyfaller is not allowed, or it restricts itself by biome and needs `liftBiomeRestriction` |
| Weather allowed but never happens | no `commonalityByDepth` ([Weather](#weather), step 2) |
| Plant missing from the growing-zone or basin menu | it needs water and no cell is wet, or it is an HDS plant off its own zone ([Needing water](#needing-water)) |
| Plant dies in a sealed, drained room | it is on a zone list and no land biome's, so it needs water or a basin ([Needing water](#needing-water)) |
| Plant placed but never regrows | too little light or it dies leafless. The log names plant, biome and reason ([Making your plant regrow](#making-your-plant-regrow)) |
| My pocket map vanished although `destroyOnParentMapAbandoned` is false | its source map was an underwater map that got removed. HDS removes every pocket map of a removed underwater map first, so nothing points at a dead map. An underwater map is kept while the colony built on it, a colonist or colony-prisoner corpse lies on it or in a pocket map, or a player pawn or prisoner is in one of its pocket maps |

---

*Issues:* https://github.com/Klon501/BETA_HorizonsDeepsea/issues
