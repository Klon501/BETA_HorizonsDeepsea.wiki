# Horizons: Deepsea - Modder Guide

Everything here is XML in **your own mod**. No assembly, no patching of HDS files.
Copy a recipe, change the defNames, done.

- Extensions live in `horizons.deepsea.Core.ModExtensions` (event ones in `horizons.deepsea.Core.Events`).
  Always write the full namespace in `Class="..."`.
- HDS defs from different mods **merge**. You never overwrite anyone.
- HDS does not have to be installed: unknown `modExtensions` are ignored by RimWorld.
  See [Soft dependency](#soft-dependency).

## Contents

Looking for a recipe by task rather than by chapter? [I want to ...](#i-want-to-) is the same page
indexed the other way round.

**Start here**
[About the examples](#about-the-examples) -
[Field types](#field-types) -
[The five zones](#the-five-zones) -
[First integration, end to end](#first-integration-end-to-end) -
[I want to ...](#i-want-to-)

**[Pawns and gear](#pawns-and-gear)**
[Apparel: oxygen and pressure](#apparel-oxygen-and-pressure) -
[Suit and helmet as a set](#suit-and-helmet-as-a-set) -
[The diver light](#the-diver-light) -
[Genes](#genes) -
[Aquatic species](#aquatic-species) -
[Your own depth hazard](#your-own-depth-hazard) -
[Dive gear sets for NPCs](#dive-gear-sets-for-npcs)

**[World content](#world-content)**
[Animals](#animals) -
[Plants, terrain, rocks, ores](#plants-terrain-rocks-ores) -
[Underwater crops](#underwater-crops) -
[Diseases](#diseases) -
[Tell HDS how a terrain behaves as water](#tell-hds-how-a-terrain-behaves-as-water) -
[Landmarks on a map](#landmarks-on-a-map) -
[Landmarks on the world map](#landmarks-on-the-world-map) -
[Gen steps: where they may run](#gen-steps-where-they-may-run) -
[Biome variants](#biome-variants) -
[Your own biome](#your-own-biome)

**[Buildings, weapons, threats](#buildings-weapons-threats)**
[Buildings outdoors](#buildings-outdoors) -
[Weapons](#weapons) -
[Underwater raids](#underwater-raids) -
[Let an incident fire underwater](#let-an-incident-fire-underwater) -
[World conditions](#world-conditions) -
[Skyfallers](#skyfallers) -
[Your own ambient event](#your-own-ambient-event) -
[Keep a quest off the sea floor](#keep-a-quest-off-the-sea-floor)

**[Presentation](#presentation)**
[Map sizes](#map-sizes)

**[Patching a def you do not own](#patching-a-def-you-do-not-own)**
[Soft dependency](#soft-dependency) -
[No HDS API needed at all](#no-hds-api-needed-at-all) -
[Not extensible on purpose](#not-extensible-on-purpose)

**Reference**
[C# API](#c-api) -
[Troubleshooting](#troubleshooting)

**[Background](#background)**
[Vacuum counts as air](#vacuum-counts-as-air) -
[Movement while submerged](#movement-while-submerged) -
[Population and who spawns what](#population-and-who-spawns-what) -
[Making your plant regrow](#making-your-plant-regrow) -
[Why whitelists are strings](#why-whitelists-are-strings) -
[Why animal incidents are safe](#why-animal-incidents-are-safe)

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

| defName | Depth | Anchor depth (for `depthThreshold` etc.) | Reached by |
|---|---|---|---|
| `HDS_Underwater_Sunlight` | 0 - 200 m | **100** | dive gear |
| `HDS_Underwater_Twilight` | 200 - 1000 m | **600** | dive gear |
| `HDS_Underwater_Midnight` | 1000 - 4000 m | **2500** | oceanic elevator |
| `HDS_Underwater_Abyssal` | 4000 - 6000 m | **5000** | elevator tier 1 |
| `HDS_Underwater_Hadal` | 6000 - 11000 m | **8000** | elevator tier 2 |

That is the complete list. `HDS_Ocean_Crust` is the world-map sea-floor biome, not a playable zone - do not target it.

---

## First integration, end to end

A fish that lives in the Twilight zone. No assembly, no patching of HDS. Three defs:

1. **The race ThingDef** - your own animal. The two HDS stats in `statBases` decide whether it
   *survives* underwater. `HDS_OxygenSupply` at 1.0 means "this species breathes water".
2. **The PawnKindDef** - your own too, and the thing you register in step 3. Shoal size lives here
   on `wildGroupSize`, not on the biome.
3. **The `HDS_BiomeContentDef`** - the only HDS def of the three. It decides *where* the fish
   spawns, and is merged with every other mod's def for the same biome.

```xml
<Defs>

  <ThingDef ParentName="AnimalThingBase">
    <defName>AF_LanternFish</defName>
    <label>lanternfish</label>
    <statBases>
      <HDS_OxygenSupply MayRequire="horizons.deepsea">1.0</HDS_OxygenSupply>
      <HDS_PressureResistance MayRequire="horizons.deepsea">1.0</HDS_PressureResistance>
    </statBases>
  </ThingDef>

  <PawnKindDef ParentName="AnimalKindBase">
    <defName>AF_LanternFish</defName>
    <race>AF_LanternFish</race>
    <ecoSystemWeight>0.1</ecoSystemWeight>
    <wildGroupSize>6~14</wildGroupSize>
  </PawnKindDef>

  <HDS_BiomeContentDef>
    <defName>AF_Content_Twilight</defName>
    <biome>HDS_Underwater_Twilight</biome>
    <animals>
      <li>
        <animal>AF_LanternFish</animal>
        <commonality>2.0</commonality>
        <schooling>true</schooling>
      </li>
    </animals>
  </HDS_BiomeContentDef>

</Defs>
```

Result: lanternfish appear on Twilight-zone maps, school together, and can turn up as a Migrating
Fish Swarm event.

**The two halves are independent, and mixing them up is the most common mistake:**

| | Decided by | If you skip it |
|---|---|---|
| Survives underwater | the two **stats** on the race ThingDef (step 1) | it spawns, then suffocates |
| Spawns underwater | the **registration** (step 3) | it survives fine but never appears |

For animals you can usually skip step 1 entirely: a registered animal gets survival thrown in, because
`aquatic` defaults to `true`. Write the stats out when the species should also survive when it
arrives some other way - tamed, hauled in by a caravan, wandering over from another zone.

---

## I want to ...

**Pawns and gear**

| | Recipe |
|---|---|
| Apparel gives air / resists pressure | [Apparel: oxygen and pressure](#apparel-oxygen-and-pressure) |
| Gene, hediff or implant gives protection | same two stats, [Genes](#genes) |
| Suit only works with its helmet | [Suit and helmet as a set](#suit-and-helmet-as-a-set) |
| My dive suit should light the seafloor | nothing to do, [The diver light](#the-diver-light) |
| Turn that light off or retune it | [The diver light](#the-diver-light) |
| My species breathes water | [Aquatic species](#aquatic-species) |
| My own depth-scaled illness | [Your own depth hazard](#your-own-depth-hazard) |
| Raiders should wear my dive kit | [Dive gear sets for NPCs](#dive-gear-sets-for-npcs) |

**World content**

| | Recipe |
|---|---|
| Register animals in a zone | [Animals](#animals) |
| Add plants / terrain / rocks / ores | [Plants, terrain, rocks, ores](#plants-terrain-rocks-ores) |
| Make a plant a crop | [Underwater crops](#underwater-crops) |
| Add diseases to a zone | [Diseases](#diseases) |
| Keep HDS content off a terrain | [Keep HDS content off a terrain](#keep-hds-content-off-a-terrain) |
| Spawn my things on a zone's maps | [Landmarks on a map](#landmarks-on-a-map) |
| My landmark on the sea-floor globe | [Landmarks on the world map](#landmarks-on-the-world-map) |
| Run my GenStep only on some tiles | [Gen steps: where they may run](#gen-steps-where-they-may-run) |
| A themed map layer (wreck field, nest) | [Biome variants](#biome-variants) |
| My biome should be a depth zone / variant / world region | [Your own biome](#your-own-biome) |

**Buildings, weapons, threats**

| | Recipe |
|---|---|
| Build my thing outdoors underwater | [Buildings outdoors](#buildings-outdoors) |
| My weapon usable underwater | [Weapons](#weapons) |
| My faction raids underwater | [Underwater raids](#underwater-raids) |
| My incident may fire underwater | [Let an incident fire underwater](#let-an-incident-fire-underwater) |
| My world condition reaches down | [World conditions](#world-conditions) |
| My skyfaller may land underwater | [Skyfallers](#skyfallers) |
| My ambient event / mood event | [Your own ambient event](#your-own-ambient-event) |
| Keep my quest off the sea floor | [Keep a quest off the sea floor](#keep-a-quest-off-the-sea-floor) |

**Presentation**

| | Recipe |
|---|---|
| Retune generated map sizes | [Map sizes](#map-sizes) |

Other: [Patching a def you do not own](#patching-a-def-you-do-not-own) - [C# API](#c-api) - [Troubleshooting](#troubleshooting) - [Background](#background)

---
---

# Pawns and gear

## Apparel: oxygen and pressure

```xml
<ThingDef ParentName="ApparelMakeableBase">
  <defName>AF_RebreatherMask</defName>
  <label>rebreather mask</label>
  <equippedStatOffsets>
    <HDS_OxygenSupply MayRequire="horizons.deepsea">0.60</HDS_OxygenSupply>
    <HDS_PressureResistance MayRequire="horizons.deepsea">0.25</HDS_PressureResistance>
  </equippedStatOffsets>
</ThingDef>
```

**Putting a number on those two stats is the whole API.** Nothing to register.

| Stat | Stops | Range |
|---|---|---|
| `HDS_OxygenSupply` | hypoxia / drowning | 0 to 1, at 1 gone |
| `HDS_PressureResistance` | water pressure | 0 to 1, at 1 gone |

Same stats, different field depending on the source:

| Source | Field |
|---|---|
| Worn apparel | `<equippedStatOffsets>` on the ThingDef |
| A species, always on | `<statBases>` on the race ThingDef |
| A gene | `<statOffsets>` on the GeneDef |
| A hediff / implant / surgery | `<statOffsets>` on the HediffDef stage |

**Gotchas**

- Everything **adds up** and caps at 1. Vanilla splits its vacsuit 0.32 / 0.69; HDS splits dive suit 0.50, helmet 0.30, tank 0.75.
- Broken apparel (0 HP) still gives its `equippedStatOffsets`. Only [set bonuses](#suit-and-helmet-as-a-set) check HP.
- Vacuum protection **counts as air** automatically - `VacuumResistance` feeds `HDS_OxygenSupply`. Never pressure. See [Vacuum counts as air](#vacuum-counts-as-air).
- Protection is a fraction, not a depth rating: 0.5 halves severity gain at every depth. Save 1.0 for endgame gear.
- No mod extension anywhere can set these two values. Only the stats.
- Sealing gear costs movement speed in water even when it keeps the pawn perfectly safe, and nothing you wear buys that back. See [Movement while submerged](#movement-while-submerged).

`MayRequire="horizons.deepsea"` makes the line vanish when HDS is absent, so the same def ships to everyone.

### Your gear on NPCs

Protective apparel on its own is colonist equipment. It is never handed to anyone else - raiders,
traders and visitors are dressed from dive gear **sets**, and a loose piece of apparel is not a set.

Ship a [`HDS_DiveGearSetDef`](#dive-gear-sets-for-npcs) and that changes immediately: **every loaded
set joins the NPC pool automatically**, with no whitelist and no further registration. Underwater
raiders, map-generated site pawns and the Ideology ritual recruit can then all turn up wearing your
kit. There are two conditions, both checked at startup:

| | |
|---|---|
| `usableUnderwater` must be `true` | this is the opt-out - set it `false` to define a kit and keep it out of NPC hands |
| the pieces must really reach 1.0 oxygen **and** 1.0 pressure | claimed by `fullProtection`, verified against the actual stats. A kit that falls short is refused with a config error naming the real numbers |

So decide this deliberately when you build a suit: if you do not want strangers arriving in your
gear, simply ship no set def for it.

---

## Suit and helmet as a set

Only when half a kit must be worth **exactly nothing**. Put it on one piece (normally the body):

```xml
<ThingDef ParentName="ApparelMakeableBase">
  <defName>AF_HardsuitBody</defName>
  <modExtensions>
    <li Class="horizons.deepsea.Core.ModExtensions.ApparelSetBonusExtension">
      <requiredCompanionDefName>AF_HardsuitHelmet</requiredCompanionDefName>
      <oxygenProtection>1.0</oxygenProtection>
      <pressureProtection>1.0</pressureProtection>
    </li>
  </modExtensions>
</ThingDef>
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `requiredCompanionDefName` | `string` | *(empty)* | defName of the apparel that must also be worn |
| `oxygenProtection` | `float` | `1.0` | added once the set is complete |
| `pressureProtection` | `float` | `1.0` | added once the set is complete |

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
    <li Class="horizons.deepsea.Core.ModExtensions.DiverLightExtension">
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
    <HDS_OxygenSupply MayRequire="horizons.deepsea">0.60</HDS_OxygenSupply>
    <HDS_PressureResistance MayRequire="horizons.deepsea">0.40</HDS_PressureResistance>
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

- Carry the shared `exclusionTags` entry `HDS_AbyssalAdaptation` if yours should not stack with them. There is no prerequisite between the two, on purpose.
- `statOffsets` **add**. To lift a species from 0.50 to 0.75, declare `0.25`.
- Genes move oxygen **and** pressure together, unlike the vacuum rule which only ever grants air.
- `statOffsets` is drawn by RimWorld itself, so your numbers show in the gene tooltip and xenotype editor. Doing it in code leaves the tooltip empty.

---

## Aquatic species

Goes on the **race ThingDef**, never on a PawnKindDef. Works for humanlikes and animals.

```xml
<ThingDef ParentName="AnimalThingBase">
  <defName>AF_ReefEel</defName>
  <label>reef eel</label>
  <statBases>
    <HDS_OxygenSupply MayRequire="horizons.deepsea">1.0</HDS_OxygenSupply>
    <HDS_PressureResistance MayRequire="horizons.deepsea">0.50</HDS_PressureResistance>
  </statBases>
</ThingDef>
```

Full oxygen means it breathes water; 0.50 pressure means it is fine on the reef and hurt in the
deep.

**`HDS_OxygenSupply` at exactly `1.0` on the def = "this species belongs in water".** There is no separate aquatic flag. Below 1.0 = copes in the shallows, suffers deeper.

**Gotchas**

- This is about **survival**, not spawning. Where an animal appears is [Animals](#animals).
- It must stand **on the def**. A pawn reading 100% oxygen at runtime (insect, drone, Anomaly entity) is still not an aquatic species.
- For animals you usually do not need this at all: anything registered through [Animals](#animals) survives already (`aquatic` defaults to `true`).
- Submarine traders and visitors bring **no animals** at all, aquatic or not. The vehicle is the pack animal.

### Species the sea cannot touch

A race on the immunity whitelist ignores every depth hazard at every depth - no oxygen channel, no
pressure channel, no drowning. HDS ships the vanilla and Odyssey insectoids on it.

This is a **whitelist, not a rule about insects**: your own insectoid is not immune until it is
written down. Ship your own def and it merges with ours, exactly like the other whitelists.

```xml
<HDS_HazardImmuneRaceWhitelistDef>
  <defName>MyMod_HazardImmuneRaces</defName>
  <immuneRaces>
    <li>AF_TrenchMite</li>
  </immuneRaces>
</HDS_HazardImmuneRaceWhitelistDef>
```

**Gotchas**

- Entries are **race ThingDef** defNames, not PawnKindDefs, and they are compared literally. A typo
  is silently ignored - there is no log line.
- Immune is not aquatic. The pawn reads 100% on both stats, but it is not a sea creature and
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
    <li Class="horizons.deepsea.Core.ModExtensions.HediffUnderwaterHazardExtension">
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

Use the [zone anchor depths](#the-five-zones) for thresholds. The example starts at Twilight, peaks at Midnight.

**Gotchas**

- **Ship a negative `severityPerDay` comp.** HDS has no recovery number of its own; without it the hediff never heals.
- `severityPerCheck` is a **net** rate. While exposed, HDS adds your `severityPerDay` back on top. Do **not** pre-compensate.
- Severity above the current cap is walked down by `severityPerDay`, so a pawn carries the illness up with them. Without the comp it is hard-clamped instead.

---

## Dive gear sets for NPCs

No apparel defName is hardcoded in HDS. Every loaded set joins the pool raiders, site pawns and the Ideology ritual recruit draw from.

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
| `apparel` | `List<string>` | empty | ThingDef defNames of the pieces |
| `usableUnderwater` | `bool` | `true` | `false` parks the set here unused |
| `fullProtection` | `bool` | `true` | claims the set reaches 1.0 / 1.0. Verified at startup, see below |
| `selectionWeight` | `float` | `1.0` | relative weight in the pool |
| `minTechLevel` | `enum TechLevel` | `Undefined` (= no bound) | `Neolithic`, `Medieval`, `Industrial`, `Spacer`, ... |
| `maxTechLevel` | `enum TechLevel` | `Undefined` (= no bound) | upper bound, same values |

**Gotchas**

- A set is always applied **whole**. Protection comes from the pieces' own stats, not from this def.
- `fullProtection` is **verified** at startup: if the pieces do not reach 1.0 / 1.0 you get a config error naming the real numbers, and the set is never handed out.
- Pawns already protected (aquatic race, gene, own sealed gear) are skipped, so shipping a set is optional.

---
---

# World content

## Animals

Registering does two things: eligible for wildlife spawning in that zone, **and** survives underwater.

**Route A - bulk (recommended for your own animals):**

```xml
<Defs>
  <HDS_BiomeContentDef>
    <defName>AF_Content_Twilight</defName>
    <biome>HDS_Underwater_Twilight</biome>
    <animals>
      <li>
        <animal>AF_LanternFish</animal>
        <commonality>2.0</commonality>
        <schooling>true</schooling>
      </li>
      <li>
        <animal>AF_GulperEel</animal>
        <commonality>0.4</commonality>
        <predator>true</predator>
      </li>
      <li MayRequire="nessie.deepwaterfish">
        <animal>DWF_Hatchetfish</animal>
        <commonality>1.1</commonality>
      </li>
    </animals>
  </HDS_BiomeContentDef>
</Defs>
```

| Field on the def | Type | Default | Meaning |
|---|---|---|---|
| `biome` | `string` | *(required)* | zone BiomeDef defName |
| `animals` | `List<WeightedAnimal>` | empty | the entries below |

| Field per `<li>` | Type | Default | Meaning |
|---|---|---|---|
| `animal` | `string` | *(required)* | defName of the **PawnKindDef** |
| `commonality` | `float` | `1.0` | relative spawn weight. Useful 0.1 - 3.0 |
| `predator` | `bool` | `false` | joins the **Predator Activity** pool |
| `schooling` | `bool` | `false` | joins the **Migrating Fish Swarm** pool |
| `aquatic` | `bool` | `true` | `false` = registered but suffocates |
| `mayRequire` | `string` | *(empty)* | package ID, as a child element |

> Only animals? `HDS_ZoneAnimalDef` is the slim version - same `biome`, same `animals`, nothing else. Both merge into the same pools.

**Route B - one animal from its own def** (better for compat patches, travels with the PawnKindDef):

```xml
<PawnKindDef>
  <defName>AF_Clownfish</defName>
  <modExtensions>
    <li Class="horizons.deepsea.Core.ModExtensions.AnimalSpawnExtension">
      <biomes>
        <li>
          <biome>HDS_Underwater_Sunlight</biome>
          <commonality>2.0</commonality>
        </li>
        <li>
          <biome>HDS_Underwater_Twilight</biome>
          <commonality>0.5</commonality>
        </li>
      </biomes>
      <schooling>true</schooling>
      <predator>false</predator>
    </li>
  </modExtensions>
</PawnKindDef>
```

**Gotchas**

- Registration says **what** spawns, never **how much**. Density lives on the BiomeDef - see [Population](#population-and-who-spawns-what). There are no `animalsPer10kCells` fields; setting them fails to parse.
- Group size is `PawnKindDef.wildGroupSize` on your animal, not on the biome.
- Any registered animal can show up as a **manhunter pack**. Set `canArriveManhunter false` if you do not want that.
- Cross-mod examples: one folder per target mod under `Mod/HorizonsDeepsea/Mods/`, gated in `LoadFolders.xml`. Full worked example in `Mods/_TEMPLATE_CrossMod_AnimalSpawn.xml`.

---

## Plants, terrain, rocks, ores

All four live in the same `HDS_BiomeContentDef`. Same def or separate defs, everything merges per zone.

```xml
<Defs>
  <HDS_BiomeContentDef>
    <defName>AF_Content_Sunlight_Flora</defName>
    <biome>HDS_Underwater_Sunlight</biome>

    <rockDensity>1.0</rockDensity>
    <allowSunShadows>true</allowSunShadows>
    <terrainVarietyFrequency>0.03</terrainVarietyFrequency>

    <plants>
      <li>
        <plant>AF_SeaFan</plant>
        <commonality>1.5</commonality>
        <clusterSize>3~6</clusterSize>
        <clusterRadius>4</clusterRadius>
      </li>
    </plants>

    <terrains>
      <li>
        <terrain>Gravel</terrain>
        <maxFertility>0.4</maxFertility>
      </li>
      <li>
        <terrain>Sand</terrain>
        <commonality>0.6</commonality>
        <minFertility>0.4</minFertility>
      </li>
      <li>
        <terrain>Mud</terrain>
        <commonality>0.4</commonality>
        <minFertility>0.4</minFertility>
      </li>
    </terrains>

    <rocks>
      <li>
        <rockDef>AF_CoralRock</rockDef>
        <weight>2.0</weight>
      </li>
      <li>
        <rockDef>MineableGold</rockDef>
        <rareChance>0.05</rareChance>
      </li>
    </rocks>
  </HDS_BiomeContentDef>
</Defs>
```

| Field on the def | Type | Default | Meaning |
|---|---|---|---|
| `biome` | `string` | *(required)* | zone BiomeDef defName |
| `rockDensity` | `float` | `1.0` | relative to a vanilla land map of the same hilliness. Open-ocean generator only |
| `allowSunShadows` | `bool` | `false` | directional sun shadows |
| `terrainVarietyFrequency` | `float` | `0.03` | noise scale. Lower = bigger, smoother patches |

| List | Field | Type | Default | Meaning |
|---|---|---|---|---|
| `plants` | `plant` | `string` | *(required)* | ThingDef defName |
| | `commonality` | `float` | `1.0` | relative weight |
| | `clusterSize` | `IntRange` | `3~6` | plants per cluster |
| | `clusterRadius` | `int` | `4` | spread in cells |
| | `sowable` | `bool` | `false` | declares it a **crop** of this zone, see [Underwater crops](#underwater-crops) |
| `terrains` | `terrain` | `string` | *(required)* | TerrainDef defName |
| | `commonality` | `float` | `1.0` | **area share** of its fertility band |
| | `minFertility` | `float` | `-999` | lower bound, inclusive |
| | `maxFertility` | `float` | `999` | upper bound, exclusive |
| `rocks` | `rockDef` | `string` | *(required)* | mineable rock ThingDef defName |
| | `weight` | `float` | `1.0` | weight among common rocks |
| | `rareChance` | `float` | `0` | above 0 = rare ore deposit instead. Useful 0.01 - 0.10 |

**How terrain is picked:** fertility selects the band, a second coherent noise field splits that band by `commonality` as **area share** (contiguous blotches, not speckle). One entry in a band = a flat stretch. Two or more = patches. The same TerrainDef may appear once per band.

So the `terrains` list above reads: below fertility 0.4 nothing but gravel, above it mud blotches over a sand floor covering roughly 40 and 60 percent of that band.

**Gotchas**

- HDS refuses to place water terrains and entries with `commonality <= 0`.
- If your biome ships its own `terrainsByFertility`, HDS treats that as the authority and ignores the registered list. The five zone biomes ship none on purpose.
- Speckle instead of patches = `terrainVarietyFrequency` too high. Shipped zones run 0.04 (Sunlight) to 0.015 (Hadal).
- Plants may be rejected from vanilla regrowth by glow or temperature - see [Making your plant regrow](#making-your-plant-regrow).

**Single def, no content def:** three extensions with the same fields, for defs you own.

A rock, inside the `<modExtensions>` of your rock ThingDef:

```xml
<li Class="horizons.deepsea.Core.ModExtensions.RockUnderwaterExtension">
  <biomes>
    <li>HDS_Underwater_Abyssal</li>
    <li>HDS_Underwater_Hadal</li>
  </biomes>
  <weight>1.5</weight>
  <rareChance>0</rareChance>
</li>
```

A terrain, on your TerrainDef. Add the extension more than once to give the terrain a different
share in different fertility bands:

```xml
<li Class="horizons.deepsea.Core.ModExtensions.TerrainZoneExtension">
  <biomes>
    <li>HDS_Underwater_Abyssal</li>
  </biomes>
  <commonality>0.8</commonality>
  <minFertility>0.5</minFertility>
</li>
```

A plant, on your plant ThingDef:

```xml
<li Class="horizons.deepsea.Core.ModExtensions.PlantZoneExtension">
  <biomes>
    <li>HDS_Underwater_Twilight</li>
    <li>HDS_Underwater_Midnight</li>
  </biomes>
  <commonality>1.5</commonality>
  <clusterSize>3~6</clusterSize>
  <clusterRadius>4</clusterRadius>
</li>
```

Use the content def for anything you do **not** own (a vanilla terrain, another mod's plant) - an extension has to sit on your own def. None of the three has a `requiredMod` field; put `MayRequire` on the patch or the file.

---

## Underwater crops

**HDS does not implement underwater farming.** Vanilla's rules apply on the sea floor, and vanilla's fertility bar rejects almost every cell. Pair with a dedicated aquatic-zone mod. What HDS provides is the data such a mod reads.

| Where | What |
|---|---|
| Plant def | `plant.sowTags` containing `Ground` - vanilla requirement, HDS warns without it |
| Plant def | `plant.sowResearchPrerequisites` - optional, enforced by vanilla |
| Content def | `sowable` on the `plants` entry - which zones claim it as a crop |

Read it back (all static, safe after defs load) from `HDS_BiomeContentDef`:

| Method | Answers |
|---|---|
| `IsSowableInBiome(ThingDef, string biomeDefName)` | is this plant a crop of that zone? |
| `IsSowableAnywhere(ThingDef)` | cheap "belongs in water" test |
| `LowestSowableFertilityMin(string biomeDefName)` | lowest `fertilityMin` among that zone's crops, else `float.MaxValue` |

The last one exists because vanilla refuses a growing zone below potato's `fertilityMin` 0.9, while sand is 0.10. Shipped tube coral sets `fertilityMin` 0. Use `HDS_SubmergedCellUtility.IsSubmerged(map, cell)` to tell flooded floor from a drained sealed room.

---

## Diseases

```xml
<Defs>
  <HDS_BiomeContentDef>
    <defName>AF_Content_Abyssal_Diseases</defName>
    <biome>HDS_Underwater_Abyssal</biome>
    <diseases>
      <li>
        <disease>AF_Disease_PressureBends</disease>
        <commonality>40</commonality>
      </li>
    </diseases>
  </HDS_BiomeContentDef>
</Defs>
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `disease` | `string` | *(required)* | **IncidentDef** defName |
| `commonality` | `float` | `100` | vanilla's scale: 100 = as likely as flu in a temperate forest |
| `requiredMod` | `string` | *(empty)* | package ID that must be active |

**Gotchas**

- You contribute **which**, never **how often**. `diseaseMtbDays` lives on the zone BiomeDef (55 / 70 / 85 / 100 / 120 by depth).
- Merged list is projected onto `BiomeDef.diseases` at startup, so other mods read it normally.
- HDS deliberately ships no insect-vector and no livestock diseases. Worth matching.

---

## Tell HDS how a terrain behaves as water

One extension answers every terrain question HDS asks: is it water, how deep, does it slow a submerged pawn, may HDS spawn things on it. Works for terrain you own and, by patch, for terrain you do not.

```xml
<TerrainDef>
  <defName>AF_AbyssalOoze</defName>
  <modExtensions>
    <li Class="horizons.deepsea.Core.ModExtensions.TerrainWaterExtension">
      <depth>Deep</depth>
      <category>Ocean</category>
      <depthHint01>0.95</depthHint01>
      <submergedMovementFactor>0.85</submergedMovementFactor>
    </li>
  </modExtensions>
</TerrainDef>
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `blocksContent` | `bool` | `false` | keeps every HDS spawner off this terrain |
| `depth` | `HDS_WaterDepth?` | derived | `None` / `Shallow` / `ChestDeep` / `Deep` |
| `category` | `WaterCategory?` | derived | `Lake` / `River` / `Ocean`, picks the dive target's map generator |
| `depthHint01` | `float?` | derived | 0..1, how submerged a pawn standing in it counts as |
| `submergedMovementFactor` | `float?` | tag table | 0..1 movement multiplier, applies to sea-floor terrain too |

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
- Do not confuse this extension with `TerrainZoneExtension`, which declares where a terrain is **generated**.

---

## Landmarks on a map

Attach to the **zone BiomeDef**, normally by patch:

```xml
<Operation Class="PatchOperationAddModExtension" MayRequire="horizons.deepsea">
  <xpath>Defs/BiomeDef[defName="HDS_Underwater_Twilight"]</xpath>
  <value>
    <li Class="horizons.deepsea.Core.ModExtensions.HDS_DeepLandmarkConfigExtension">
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

> There is **no** `HDS_DeepLandmarkConfigDef`. Older docs described one; it never existed.

---

## Landmarks on the world map

Odyssey `LandmarkDef`s are whitelisted during world generation, or they never reach the sea floor.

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

`GenStep_HDS_Vanilla` (wrapper that runs a vanilla GenStep on the sea floor with the dry-tile and gen-step scopes) adds one field:

| Field | Type | Default | Meaning |
|---|---|---|---|
| `chance` | `float` | `1.0` | probability, from the seeded generation random - stable per map seed |

**Gotchas**

- All four sources work underwater: `map.TileInfo.Mutators` resolves per layer, and vanilla's `WorldGenStep_Mutators` runs per layer.
- Vanilla's `AncientQuarry`, `AncientRuins`, `AbandonedColony*` mutators are useless as a hook here - no `chanceOnNonLandmarkTile`, and their landmarks are not whitelisted.
- No quest system yet, so `linkWithSite` has no HDS equivalent. Vanilla's `GenStep_GravshipWreckage` dereferences `parms.sitePart` without a null check.

---

## Biome variants

A themed content layer rolled at map generation (shipwreck field, nest colony, ruin cluster). Changes what is **spawned**; rocks, caves and base terrain come from the per-zone gen steps.

```xml
<Defs>
  <HDS_BiomeVariantDef>
    <defName>AF_Variant_SunkenFreighter</defName>
    <weight>1.0</weight>
    <spawnChance>1.0</spawnChance>

    <allowedBiomesWeighted>
      <li>
        <biome>HDS_Underwater_Sunlight</biome>
        <weight>1.5</weight>
      </li>
      <li>
        <biome>HDS_Underwater_Twilight</biome>
        <weight>0.8</weight>
      </li>
    </allowedBiomesWeighted>

    <allowedSurfaceBiomesWeighted>
      <li>
        <surfaceBiome>TemperateForest</surfaceBiome>
        <weight>1.4</weight>
      </li>
    </allowedSurfaceBiomesWeighted>

    <contentBiomeOverride>AF_Content_FreighterWreck</contentBiomeOverride>

    <tags>
      <li>wreck</li>
    </tags>

    <zoneGenSteps>
      <li Class="horizons.deepsea.Core.UnderwaterMapGen.BiomeVariants.GenStep_Underwater_SpawnBiomeVariantThings">
      </li>
    </zoneGenSteps>
  </HDS_BiomeVariantDef>
</Defs>
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `weight` | `float` | `1.0` | fallback weight when `allowedBiomesWeighted` does not cover the biome |
| `spawnChance` | `float` | `1.0` | chance the gen steps run once selected |
| `allowedBiomesWeighted` | `List<`*entry*`>` | empty | `<biome>` `string` + `<weight>` `float` per `<li>`. When set, only these zones |
| `allowedBiomes` | `List<string>` | empty | plain whitelist using the global `weight`. Ignored when the weighted list is non-empty. Empty = all zones |
| `allowedSurfaceBiomesWeighted` | `List<`*entry*`>` | empty | `<surfaceBiome>` `string` + `<weight>` `float`. Filter on the surface biome the dive started from |
| `landmarks` | `List<string>` | empty | bind the variant to these `LandmarkDef` defNames. Empty = only ever reached at random |
| `contentBiomeOverride` | `string` | *(empty)* | `biome` key of an `HDS_BiomeContentDef` used exclusively for this variant's flora and fauna |
| `tags` | `List<string>` | empty | free-form |
| `zoneGenSteps` | `List<GenStep>` | empty | inline `GenStep` objects, run after terrain generation |

---

## Your own biome

Three extensions, three different questions. Picking the wrong one is the most common mistake.

| Extension | Question |
|---|---|
| `BiomeUnderwaterExtension` | "My biome exists. Which depth zone is it, and may it claim sea-floor tiles?" |
| `HDS_DeepSubBiomeExtension` | "When a map is generated in zone X, may my biome replace it?" |
| `HDS_WorldSubBiomeExtension` | "May my biome be a coloured region on the sea-floor globe?" |

**1. Treat my biome as a depth zone.** Without it a map falls back to Sunlight: wrong pressure, lighting and gen steps. This is also the **only** thing you need to appear on the sea-floor globe - see below.

```xml
<li Class="horizons.deepsea.Core.ModExtensions.BiomeUnderwaterExtension">
  <isUnderwaterZone>true</isUnderwaterZone>
  <equivalentZone>HDS_Underwater_Twilight</equivalentZone>
  <worldScoreElevationOffset>0</worldScoreElevationOffset>
  <worldScoreOffset>0</worldScoreOffset>
</li>
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `isUnderwaterZone` | `bool` | `true` | must be true |
| `equivalentZone` | `string` | `HDS_Underwater_Sunlight` | depth, hazards, lighting and the `HDS_GenStep_*_<Zone>` lookups all follow from this |
| `worldScoreElevationOffset` | `float` | `0` | added to the seabed depth before your own `BiomeWorker` scores a tile, see below |
| `worldScoreOffset` | `float` | `0` | added to your worker's score, to nudge your biome against its rivals |

There is no free-form `depthMeters`. Depth comes from `equivalentZone`.

**Your own BiomeWorker decides where your biome sits, exactly like on the planet.** HDS runs the same rule as `WorldGenStep_Terrain.BiomeFrom` over the ocean layer: `implemented && generatesNaturally && Worker.CanPlaceOnLayer(biome, layer)`, highest score wins. The only filter HDS adds is `isUnderwaterZone`, so untagged land biomes stay out. You write no HDS worker and no HDS def - the extension above is the whole wiring.

**One caveat, and it bites.** `Tile.elevation` means metres above sea level to your land worker; on the ocean layer HDS writes **seabed depth in metres** into it. Everything else - `rainfall`, `temperature`, `swampiness`, `hilliness` - carries real values you can score against unchanged. Use `worldScoreElevationOffset` to shift the depth into the band your worker expects:

- `BiomeWorker_TidewrackReef` rejects `elevation > 240`. The Sunlit zone is 0-200 m deep, so the cutoff already covers it: offset `0`.
- `BiomeWorker_LotusWilds` rejects `elevation < 300`. No Sunlit tile could ever pass, so its offset is `300`.

If your biome never appears, run **HDS > Ocean sub-biome census**: it prints each candidate with the exact gate that rejected it.

**2. A map-side variant of a zone.**

```xml
<li Class="horizons.deepsea.Core.ModExtensions.HDS_DeepSubBiomeExtension">
  <equivalentZone>HDS_Underwater_Sunlight</equivalentZone>
  <spawnWeight>0.20</spawnWeight>
  <requiresWorldSubBiomes>
    <li>HDS_Sub_CoralGarden</li>
    <li>HDS_Sub_KelpForest</li>
  </requiresWorldSubBiomes>
</li>
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `equivalentZone` | `string` | `HDS_Underwater_Sunlight` | which zone yours is a variant of |
| `spawnWeight` | `float` | `0.20` | against the base zone's implicit 1.0, so 0.20 is about one map in six |
| `requiresWorldSubBiomes` | `List<string>` | empty | restrict to tiles carrying one of these. Empty = any tile of the zone |

You normally want `BiomeUnderwaterExtension` **as well**.

**3. A world-map sea-floor region.**

```xml
<li Class="horizons.deepsea.Core.ModExtensions.HDS_WorldSubBiomeExtension">
  <zones>
    <li>Twilight</li>
    <li>Midnight</li>
  </zones>
  <scoreOffset>0.1</scoreOffset>
</li>
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `zones` | `List<enum OceanZone>` | empty | `Sunlit` / `Twilight` / `Midnight` / `Abyssal` / `Hadal`. Empty = all. Note the shallowest is **`Sunlit`** here, unlike the biome defName |
| `scoreOffset` | `float` | `0` | unused by the picker; kept for defs that carry it |
| `sourceBiome` | `string` | *(empty)* | defName of the foreign **map** BiomeDef this tile stands in for |

**Gotchas**

- **This is not how you reach the sea-floor globe.** Use `BiomeUnderwaterExtension` for that - your own `BiomeWorker` then competes under vanilla's rule, and no HDS-side def is involved at all. This extension marks HDS-internal tile flavours that carry content keys and zone profiles; they are deliberately never written onto a world tile.
- `sourceBiome` makes your def a **proxy** whose map generates with the source biome instead. It still resolves in `HDS_CrossModTileBiome`, but nothing in HDS uses it any more and it does not enter the biome competition. Prefer tagging the real biome.
- The substitution covers only the one zone your source biome resolves to. Diving deeper gives the next zone's biome.
- Worked example for the route you actually want: `Mods/ZWBTidewrackReef/Patches/` and `Mods/ZWBLotusWilds/Patches/` - one `PatchOperationAddModExtension` each, nothing else.

---
---

# Buildings, weapons, threats

## Buildings outdoors

**The default for every building is "sealed room only".** Being allowed outdoors is opt-in.

A generator on the open sea floor. If it uses `CompPowerPlantWater` it is banned by default, and
`allowOutdoors` is what lifts that ban.

```xml
<ThingDef ParentName="BuildingBase">
  <defName>AF_TidalGenerator</defName>
  <label>tidal generator</label>
  <modExtensions>
    <li Class="horizons.deepsea.Core.ModExtensions.BuildingResistWaterExtension">
      <allowOutdoors>true</allowOutdoors>
      <immuneToWaterDamage>true</immuneToWaterDamage>
    </li>
  </modExtensions>
</ThingDef>
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `allowOutdoors` | `bool` | `true` | placeable outdoors. Also overrides the ban on solar / wind / water power |
| `immuneToWaterDamage` | `bool` | `true` | never takes water-exposure damage, even wooden. Covers the short circuit |
| `immuneToShortCircuit` | `bool` | `false` | never arcs but still erodes. Only useful with `immuneToWaterDamage` false |
| `sealedDoor` | `bool` | `false` | doors only. Permanently watertight bulkhead for the flood sim, so walking through does not suspend the bilge pump |

The mere presence of the extension opts in, since both main fields default to `true`.

**Gotchas**

- **Walls and doors** (`holdsRoof` or `IsDoor`) are always allowed outdoors. Your walls need no extension.
- **Solar, wind and water power are refused** by comp class (`CompPowerPlantSolar` / `Wind` / `Water`), so modded panels are covered without registering. `allowOutdoors` overrides it. Message: `HDS.Building.PowerSourceBanned`.
- **There is no "ban underwater" switch.** A building that would merely corrode stays buildable and corrodes; material decides via `HDS_MaterialPressureRulesDef`.
- Anything in water **carrying current** shorts out - cables, batteries, generators, drawing consumers. Read off your comps, never a def list. A dead net shorts nothing.

**Someone else's building:** same extension by patch, use `PatchOperationAddModExtension`. Copy `Patches/HDS_OutdoorBuildings.xml`.

---

## Weapons

Blocked underwater unless allowed. Three tiers, first match wins.

**Tier 1, per weapon** (highest priority, overrides every list):

```xml
<ThingDef ParentName="BaseHumanMakeableGun">
  <defName>AF_HarpoonGun</defName>
  <label>harpoon gun</label>
  <modExtensions>
    <li Class="horizons.deepsea.Core.ModExtensions.WeaponAllowedUnderwaterExtension">
      <isAllowedUnderwater>true</isAllowedUnderwater>
    </li>
  </modExtensions>
</ThingDef>
```

Set `false` to explicitly ban a weapon even when a list allows it.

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
| `factions` `>` `factionDef` | `string` | *(required)* | FactionDef defName |
| `factions` `>` `weight` | `float` | `1.0` | relative selection weight |
| `factions` `>` `minPawns` | `int` | `2` | **floor** on the raider count |
| `factions` `>` `maxPawns` | `int` | `6` | **safety cap**. Set well above the expected size |
| `allowedWeapons` | `List<string>` | empty | what these raiders spawn holding. Not what may be fired - see [Weapons](#weapons) |
| `arrivalMode` | **`PawnsArrivalModeDef`** | *(unset)* | typed reference, so the def must exist. HDS ships `HDS_UnderwaterDrop` |

**Gotchas**

- **Group size is not `minPawns..maxPawns`.** It is built from the incident's threat points through your faction's `pawnGroupMakers`, exactly like a vanilla raid.
- Give the faction a `pawnGroupMakers` entry with `kindDef` `Combat`, or the points path yields nothing and HDS falls back to `minPawns` pawns from `basicMemberKind`.
- Tune `pawnGroupMakers`, not `maxPawns`: cheap kinds produce large boarding parties.
- Pawns already sealed keep their loadout. Everyone else is dressed from a [dive gear set](#dive-gear-sets-for-npcs), rolled per pawn so a raid arrives mixed.

---

## Let an incident fire underwater

Underwater maps are player homes, so every `Map_PlayerHome` incident can target them. `ThreatBig`, `ThreatSmall`, `Misc` and `OrbitalVisitor` are suppressed unless whitelisted.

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

**Gotchas**

- **Entries are plain strings.** A typo is silently ignored, no log line. That is deliberate - see [Why whitelists are strings](#why-whitelists-are-strings).
- `liftBiomeRestriction` is needed for vanilla incidents that restrict themselves by biome (`BioluminescentSpores`, `HerdMigration`); vanilla rejects them before HDS sees the map. Behaviour on land is untouched.
- An incident arriving as a skyfaller also needs its [skyfaller whitelisted](#skyfallers), or the letter fires and nothing lands.
- `HDS_AllowedIncidentsDef` covers **every** category. There is no separate def type for raids.
- Which categories are gated at all is XML too: `filteredCategories` on the same def, merged across mods so nobody can quietly punch a hole in it.
- Ungated by default: `FactionArrival`, `GiveQuest`, `Special`, `ShipChunkDrop`, `DeepDrillInfestation`, `AllyAssistance`, diseases.
- `OrbitalVisitor` is gated with **nothing** whitelisted, so it is blocked outright. Whitelist by defName if yours is deliberately underwater-capable.

What HDS itself allows is listed with per-entry reasoning in `Defs/Whitelists/HDS_Whitelist_Incidents.xml`.

---

## World conditions

`Eclipse`, `SolarFlare` and `Aurora` target `World`, not a map, so the incident whitelist never sees a map to reject them on. They are stopped one layer down:

```xml
<Defs>
  <HDS_AllowedGameConditionsDef>
    <defName>AF_AllowedUnderwater</defName>
    <allowedWorldConditions>
      <li>AF_SkyCondition</li>
    </allowedWorldConditions>
  </HDS_AllowedGameConditionsDef>
</Defs>
```

`allowedWorldConditions` is `List<string>` of `GameConditionDef` defNames.

**Gotchas**

- This is an **allow** list. The shipped list is empty, so all three vanilla sky conditions are blocked.
- Only conditions a `World`-target incident can create are judged at all, worked out from the def database at startup. HDS's own darkness and depth conditions are applied per map from code, so they are never in scope and can never be filtered out.
- Listing a condition here does nothing unless some World-targeted incident creates it. Map incidents are already governed by the incident whitelist.
- The surface colony is unaffected either way.
- The former `HDS_BlockedGameConditionsDef` blocklist is gone.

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
    <category>ambient</category>
    <mapGlowOffset>0.10</mapGlowOffset>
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
    <workerClass>horizons.deepsea.Core.Events.IncidentWorker_UnderwaterMood</workerClass>
    <letterLabel>Plankton surge</letterLabel>
    <letterText>A dense cloud of plankton drifts across the seabed.</letterText>
    <letterDef>PositiveEvent</letterDef>
    <modExtensions>
      <li Class="horizons.deepsea.Core.Events.HDS_EventLinkExtension">
        <eventDef>AF_Event_PlanktonSurge</eventDef>
      </li>
    </modExtensions>
  </IncidentDef>
</Defs>
```

| Worker (namespace `horizons.deepsea.Core.Events`) | Use for |
|---|---|
| `IncidentWorker_UnderwaterMood` | pure mood or letter events |
| `IncidentWorker_UnderwaterCondition` | starts a `GameCondition` (needs `<gameCondition>` and `<durationDays>` on the IncidentDef) |
| `IncidentWorker_UnderwaterSpawn` | spawns pawns. Pair with `HDS_SpawnEventExtension` |
| `IncidentWorker_MineralUpwelling` | scatters resources. Pair with `HDS_ResourceEventExtension` |
| `IncidentWorker_AncientWreckDebris` | scatters wreck debris |
| `IncidentWorker_GiantShadowPassing` | the passing-shadow set piece |

`HDS_UnderwaterEventDef` fields, all optional tuning:

| Field | Type | Default | Meaning |
|---|---|---|---|
| `category` | `string` | *(empty)* | free-form grouping |
| `mapGlowOffset` | `float` | `0` | lighting offset while the event runs |
| `thought` | **`ThoughtDef`** | *(none)* | typed reference - the def must exist |
| `deepSeaOnly` | `bool` | `false` | restrict to deep maps |
| `minDepthMeters` | `float` | `0` | minimum map depth before it may fire |
| `maxDepthMeters` | `float` | *(no limit)* | upper depth bound |
| `depthCommonalityByDepth` | `SimpleCurve` | *(none)* | weight over depth, instead of the hard min/max pair |
| `negativeChance` | `float` | `0` | chance of the negative variant |
| `negativeThought` | **`ThoughtDef`** | *(none)* | typed reference |
| `negativeLetterLabel` / `negativeLetterText` | `string` | *(empty)* | negative payload |
| `negativeLetterDef` | **`LetterDef`** | *(none)* | typed reference |

Extension fields:

| Extension | Fields |
|---|---|
| `HDS_EventLinkExtension` | `eventDef` - **typed `HDS_UnderwaterEventDef`** reference |
| `HDS_SpawnEventExtension` | `pawnKindDefs` `List<string>`, `minCount` `int` (3), `maxCount` `int` (8), `manhunter` `bool`, `useBiomePredators` `bool`, `useBiomeSchoolingFish` `bool`, `allowEmptyPool` `bool` |
| `HDS_ResourceEventExtension` | `thingDefs` `List<string>`, `minCount` `int` (2), `maxCount` `int` (5), `minStack` `int` (10), `maxStack` `int` (40) |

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
---

# Presentation

## Map sizes

One config def, read by fixed defName `HDS_MapSizeConfig`. Patch it, do not ship a second one.

```xml
<Operation Class="PatchOperationReplace" MayRequire="horizons.deepsea">
  <xpath>Defs/HDS_MapSizeConfigDef[defName="HDS_MapSizeConfig"]/depthSizeHadal</xpath>
  <value>
    <depthSizeHadal>100</depthSizeHadal>
  </value>
</Operation>
```

Field groups: water-body thresholds (`tinyBodyThreshold` ... `largeBodyThreshold`), matching `mapSizeTiny` ... `mapSizeHuge`, surface defaults (`defaultRiverWidth`, `defaultRiverLength`, `defaultLakeSize`, `defaultOceanSize`), per-zone `depthSize*`. Shipped values: `Defs/Configuration/HDS_MapSizeConfig.xml`.

---
---

# Patching a def you do not own

When the target def has **no** `<modExtensions>` node yet, `PatchOperationAddModExtension` creates
it for you:

```xml
<Operation Class="PatchOperationAddModExtension" MayRequire="orbital.habtech">
  <xpath>Defs/ThingDef[defName="HT_ObservationBuoy"]</xpath>
  <value>
    <li Class="horizons.deepsea.Core.ModExtensions.BuildingResistWaterExtension">
      <allowOutdoors>true</allowOutdoors>
    </li>
  </value>
</Operation>
```

When it **already has** one, plain `PatchOperationAdd` appends to it:

```xml
<Operation Class="PatchOperationAdd" MayRequire="orbital.habtech">
  <xpath>Defs/ThingDef[defName="HT_PressureLamp"]/modExtensions</xpath>
  <value>
    <li Class="horizons.deepsea.Core.ModExtensions.BuildingResistWaterExtension">
      <allowOutdoors>true</allowOutdoors>
      <immuneToShortCircuit>true</immuneToShortCircuit>
    </li>
  </value>
</Operation>
```

If you do not know which of the two the target is, `PatchOperationAddModExtension` is the safe
choice: it creates the node when it is missing and appends when it is there.

Conditional example (append or create): `Mod/HorizonsDeepsea/Patches/HDS_VacsuitPressure.xml`.

## Soft dependency

**`MayRequire` on an `<Operation>` node does nothing.** RimWorld builds and runs every operation in a `Patches/` file unconditionally. The form that actually gates is a sequence:

```xml
<Operation Class="PatchOperationSequence">
  <operations>
    <li Class="PatchOperationAdd" MayRequire="horizons.deepsea">
      <xpath>Defs/ThingDef[defName="AF_HarpoonGun"]/modExtensions</xpath>
      <value>
        <li Class="horizons.deepsea.Core.ModExtensions.WeaponAllowedUnderwaterExtension">
          <isAllowedUnderwater>true</isAllowedUnderwater>
        </li>
      </value>
    </li>
  </operations>
</Operation>
```

`LoadFolders.xml` is cleaner still: a folder that is not listed is never opened, so the file is never read, parsed or run.

Conditional **list entries** work at two levels: the vanilla `MayRequire="Author.Mod"` attribute on any `<li>` (removes the node at load time), or a `<mayRequire>` child element which several HDS entry types accept (skips the entry at runtime). Both safe, the attribute is cleaner.

## No HDS API needed at all

- **Per-zone rock and ore generation** goes by naming convention: `HDS_GenStep_Rocks_<Zone>` and `HDS_GenStep_Ores_<Zone>`, where `<Zone>` is `Sunlight` / `Twilight` / `Midnight` / `Abyssal` / `Hadal`. Patch those GenStepDefs and you change the seabed geology. Sub-variant biomes resolve to their zone first and inherit the same steps.
- **Contributing to `HDS_OxygenSupply` from your own StatPart, comp or hediff worker** is pure vanilla API. HDS reads the stat, not the thing that set it.
- **Recipes, architect tabs, stats, translations** are ordinary patching against `Mod/HorizonsDeepsea/Defs/`.

## Not extensible on purpose

HDS reads only its own copy of these, so shipping your own does nothing:

| What | Def | Why |
|---|---|---|
| Generated map sizes | `HDS_MapSizeConfigDef` | read by fixed defName |
| Global submerged movement (`submergedFactor`, `sealedGearFactor`, `tagFactors`) | `HDS_SubmergedMovementDef` | read by fixed defName; per-terrain movement **is** extensible, on `TerrainWaterExtension` |

Incidents, ritual outcomes and material pressure rules merge **additively**: a duplicate is refused with a log line instead of winning by load order. Water biome registrations (`HDS_WaterBiomeWhitelistDef`) are checked for plausibility on top - the biome really has to be impassable, unbuildable or barren.

---

# C# API

Nothing on this page needs an assembly. If you already ship one: every type is `public`, in `horizons.deepsea.*`, in `Mod/HorizonsDeepsea/Assemblies/HorizonsDeepsea.dll`. Reference it, do not copy it.

| You want to know | Call |
|---|---|
| How protected a pawn is right now | `Core.Health.HDS_PawnProtection.GetBothProtections(pawn, out oxygen, out pressure)` |
| What one apparel def contributes | `Core.Health.HDS_GearProtectionUtility.OxygenProtectionOf(def)` / `PressureProtectionOf(def)` / `SealsAgainstPressure(def)` |
| Whether a species breathes water unaided | `HDS_GearProtectionUtility.IsAquaticRace(raceDef)`, or `HDS_AquaticRegistry.IsAquaticAnimal(pawn)` for a live animal |
| Whether a species ignores depth hazards outright | `Core.Health.HDS_HazardImmunity.IsImmune(pawn)` / `IsImmuneRace(raceDef)` |
| Whether a map is underwater | `Core.UnderwaterMapRegistry.IsUnderwaterMap(map)` |

- **Prefer XML where both work.** This page is kept current; internals are not. HDS is alpha and classes move without a migration path.
- **Referencing the assembly makes HDS a hard dependency** for the code that touches it. Types resolve when a method first runs, so keep HDS code in its own class and call it only after checking HDS is active.

---

# Troubleshooting

| Symptom | Cause |
|---|---|
| `X is not a Def type or could not be found` | wrong Def root node. Two common slips: `HDS_AllowedWeaponsDef` (correct: `HDS_BasicAllowedWeaponsDef`) and `HDS_DeepLandmarkConfigDef` (does not exist). Anything with the old `HRZDEEPSEA_` prefix is pre-release |
| My extension is ignored | `Class` needs the **fully qualified** name. Most are `horizons.deepsea.Core.ModExtensions`, event ones `horizons.deepsea.Core.Events`. A typo fails silently |
| Animal spawns but dies immediately | registered, not survivable. Either `<aquatic>false</aquatic>`, or the race's `HDS_PressureResistance` is too low for that depth |
| Animal never spawns | survivable, not registered. Stats on the race register nothing - see [Animals](#animals) |
| Terrain never appears | band never reached (noise clusters hard around 0.5, so a band starting at 0.9 gets nothing) / it is a water terrain / your biome ships its own `terrainsByFertility` |
| Terrain is speckle, not patches | `terrainVarietyFrequency` too high. 0.015 = very large stretches, 0.04 = small blotches |
| Gear does not protect deep enough | protection is a fraction, not a depth rating. Also check the apparel is not at 0 HP |
| Biome behaves like Sunlight | missing `BiomeUnderwaterExtension` - see [Your own biome](#your-own-biome) |
| Whitelisted incident never fires | plain-string typo (no log line), or it is a skyfaller incident whose skyfaller is not whitelisted, or the incident restricts itself by biome and needs `liftBiomeRestriction` |
| Plant placed but never regrows | rejected by the glow or leafless check - see [Making your plant regrow](#making-your-plant-regrow). The log names plant, biome and reason |

---
---

# Background

Not needed to write a patch. Here because it explains why the recipes look the way they do.

## Vacuum counts as air

Anything that seals a pawn against vacuum keeps them breathing under water: `HDS_OxygenSupply` picks up `VacuumResistance` by itself. Breathless pawns, vacsuit wearers, drones, Anomaly entities and insects all breathe down here with nothing set up.

The rule is narrow on purpose:

- **Air, never pressure.** Nothing derives `HDS_PressureResistance`. Vacuum pushes out, water pushes in; a suit holding air in says nothing about holding eleven kilometres of sea out. That is why dive gear still has a job next to a space suit.
- **One direction only.** A rebreather grants no vacuum resistance in space.
- **It adds**, then caps at 1. Escape hatch: cancel it with a negative `HDS_OxygenSupply` offset on the same def if your vacuum gear should not help under water.
- **Pawns only.** A def-level `VacuumResistance 1` still is not an aquatic species.
- **Mechs never reach this code**; they take no underwater hazard at all, at any depth.

Vacsuits therefore need no oxygen patch. HDS only patches their pressure: suit 0.40, helmet 0.60. No code knows a vacsuit by name, so those two numbers are yours to re-patch.

**If your mod has its own air system**, add it as a source and HDS never has to know your mod exists:

```xml
<Operation Class="PatchOperationAdd" MayRequire="yourname.abyssalfrontier">
  <xpath>Defs/StatDef[defName="HDS_OxygenSupply"]/parts/li/sources</xpath>
  <value>
    <li>
      <stat>AF_AirSealing</stat>
      <factor>0.75</factor>
    </li>
  </value>
</Operation>
```

`factor` weights it. Do not point it at a stat itself derived from `HDS_OxygenSupply` - the loop is caught and contributes nothing.

## Movement while submerged

Being in water costs speed whether or not the water is hurting you. `StatPart_HDS_SubmergedMovement` multiplies vanilla's `MoveSpeed`, so the Stats tab, the pathing cost and the tooltip all show one number:

    factor = Lerp(1, submergedFactor * terrainFactor * gearFactor, submersion)

Every value is in one Def, `HDS_SubmergedMovement`, so a patch is enough to retune it:

```xml
<Operation Class="PatchOperationReplace">
  <xpath>Defs/HDS_SubmergedMovementDef[defName="HDS_SubmergedMovement"]/submergedFactor</xpath>
  <value><submergedFactor>0.85</submergedFactor></value>
</Operation>
```

| Field | Meaning |
|---|---|
| `submergedFactor` | speed in fully flooded water on neutral ground, default 0.75 |
| `sealedGearFactor` | extra factor at full worn pressure sealing, default 0.92, scaled by how sealed you actually are |
| `tagFactors` | list of `<tag>` (terrain tag) entries with a `<factor>`. Lowest matching tag wins, 1.0 if nothing matches |

`terrainFactor` resolves per terrain: `submergedMovementFactor` on that terrain's `TerrainWaterExtension` if it declares one, otherwise the `tagFactors` table. A single terrain therefore does not need an entry in this Def at all - put it on the terrain, where a patch from any mod can reach it.

`submersion` is the flood sim's water level in the pawn's cell, or the terrain's `depthHint01`, whichever is higher. On an ocean floor the flood sim supplies it; the terrain there is ordinary Sand or Gravel and says nothing about the water above it.

Depth is not in the formula on purpose. Seawater barely compresses, so pushing through it at 4000 m is exactly as hard as at 40 m. Depth belongs to pressure and hypoxia, which have their own ladders.

Nothing you can wear escapes this. Exempt are only pawns adapted in the body: an aquatic race (full `HDS_OxygenSupply` in `statBases`), or active genes whose own `statOffsets` reach 1.0 on **both** `HDS_OxygenSupply` and `HDS_PressureResistance`. That is read off the gene defs, not off the finished stat, so a dive suit never buys the exemption and your own gene gets it without being named in HDS code.

This is separate from, and stacks with, the `Moving` capMods on `HDS_DeepseaExposure`. That hediff is the damage water does once it reaches the body and disappears when you seal up; this factor is the water itself.

## Population and who spawns what

Registering species says **what** can spawn, never **how much**, so any number of mods can widen a zone's pool without any of them raising how much life it holds. Both quantities are vanilla's own BiomeDef fields:

| Field | Unit |
|---|---|
| `animalDensity` | ecosystem weight per 10 000 cells. Vanilla fills to a total `ecoSystemWeight`, so this is **biomass, not headcount** |
| `plantDensity` | share of cells. `1.00` = 10 000 plants per 10 000 cells (vanilla Grasslands) |

Shipped zones:

| Zone | `animalDensity` | `plantDensity` | derivation |
|---|---|---|---|
| Sunlight | 1.15 | 0.07 | 5.0 fish per 10k x avg ecoSystemWeight 0.230 |
| Twilight | 0.82 | 0.014 | 3.0 x 0.274 |
| Midnight | 0.44 | 0.0045 | 1.8 x 0.244 |
| Abyssal | 0.18 | 0.0015 | 0.9 x 0.201 |
| Hadal | 0.23 | 0.0022 | 1.2 x 0.195 |

Do not compare these to vanilla biomes (TropicalSwamp 6.50, Grasslands 3.70) without correcting for body size: a muffalo is 1.1 and a guppy 0.1, so the same density buys eleven times as many fish. Full reasoning and the real-ocean depth curve are in `1_HDS_BiomeDef_Sunlight.xml`.

**Ongoing wildlife is vanilla's.** `WildAnimalSpawner` draws from `BiomeDef.wildAnimals` - exactly the pool your registration fills. Two things are patched rather than replaced: it looks for a reachable map-edge cell (a sealed cavern has none, so HDS redirects to an interior cell), and its target scales with the map rectangle (HDS scales by habitable area instead). Entries flagged `aquatic=false` are left out of the injection.

**Plant regrowth is vanilla's too.** HDS copies plant lists into `BiomeDef.wildPlants` at startup. So `wildPlantRegrowDays` (25 / 30 / 35 / 40 / 50 by depth), `wildPlantsCareAboutLocalFertility`, `wildPlantsAreCavePlants` and `plantDensity` all do real work down here. The **initial** fill at map generation stays with HDS because it has to scale to habitable water.

A biome that ships its **own** `wildPlants` is skipped entirely - that is how a cross-mod map biome stays safe (`ZWB_LotusWilds` also exists on the surface with land flora). Look for `plant(s) into BiomeDef` in the log to see which way a biome went.

## Making your plant regrow

Vanilla compares the cell's **current** temperature against the plant's growth range. In the shallow zones that passes by itself.

Water temperature is built from **depth and latitude** together (`Core.OceanDepth.OceanTemperature`): a sunlit reef runs from about 30 degrees in the tropics down to the freezing point inside the polar circle; from Midnight down every map reads 4 to 1.5 degrees wherever it lies. A Cold Current drives the map to -20 degrees, a Hot Current the other way; plants go leafless and `dieIfLeafless` ones die, exactly as on the surface.

The per-species check happens once at startup and has no tile to ask, so it judges against the zone's **reference** temperature (20 / 8 / 4 / 2 / 1.5 degrees):

| Your plant needs | Or it is rejected because |
|---|---|
| `plant.growMinGlow` at or below the zone's daylight glow (0.90 / 0.50 / 0.40 / 0.30 / 0.20), or `cavePlant true` | the zone never gets that bright |
| not `plant.dieIfLeafless`, if the zone is colder than the leafless threshold | it would go leafless and die |

A rejected plant is not lost: HDS's own spawner still places it at a fixed growth stage, it just never regrows. Set `growMinGlow` to 0 if you want it back.

## Why whitelists are strings

A typed `List<IncidentDef>` would make RimWorld resolve the reference at load time, so naming a def the player does not have would become a red error that breaks the whole list. Here that is the normal case, not the exception - you are whitelisting content from mods that may or may not be installed. The trade: you can name any def from any mod safely, and in exchange nothing warns you about a typo. Every HDS whitelist works this way.

## Why animal incidents are safe

`AnimalInsanityMass` maddens animals already on the map. `ManhunterPack` picks its species from the map biome's animal list, and HDS writes every registered aquatic animal into `BiomeDef.wildAnimals` at startup - so any animal you register can arrive as a manhunter pack. `canArriveManhunter false` on the PawnKindDef opts out; HDS honours vanilla's eligibility rules.

---

*Issues*
Please report to https://github.com/Klon501/BETA_HorizonsDeepsea/issues
