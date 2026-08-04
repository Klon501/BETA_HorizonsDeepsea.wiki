# Horizons: Deepsea - Modder Guide

This is the single, complete integration guide for Horizons: Deepsea (HDS).
Everything on this page works from XML in your own mod. You never patch an HDS file,
and you never need a C# assembly.

**Verified against the shipped code.** If something here disagrees with the mod, the mod is right
and this page has a bug - please report it.

---

## Table of contents

- [How integration works](#how-integration-works)
- [The five depth zones](#the-five-depth-zones)
- [Quick reference](#quick-reference)
- **Pawns and gear**
  - [1. Apparel: oxygen and pressure protection](#1-apparel-oxygen-and-pressure-protection)
  - [2. Matched apparel sets](#2-matched-apparel-sets)
    - [2a. The diver light](#2a-the-diver-light)
  - [3. Genes](#3-genes)
  - [4. Races and animals: naturally aquatic](#4-races-and-animals-naturally-aquatic)
  - [5. Custom depth hazards](#5-custom-depth-hazards)
    - [5a. Mechanoids: depth limits](#5a-mechanoids-depth-limits)
- **World content**
  - [6. Animals: registering spawns](#6-animals-registering-spawns)
  - [7. Plants, rocks, terrain and ores](#7-plants-rocks-terrain-and-ores)
    - [7a. Diseases: a zone's illness pool](#7a-diseases-a-zones-illness-pool)
  - [8. Terrain: deep water](#8-terrain-deep-water)
  - [9. Map landmarks](#9-map-landmarks)
    - [9a. Where a gen step is allowed to run](#9a-where-a-gen-step-is-allowed-to-run)
  - [10. Biome variants](#10-biome-variants)
  - [11. Custom biomes: map-side and world-side](#11-custom-biomes-map-side-and-world-side)
- **Buildings, weapons, threats**
  - [12. Buildings: ban, allow outdoors, sealed doors](#12-buildings-ban-allow-outdoors-sealed-doors)
  - [13. Weapons](#13-weapons)
  - [14. Raids, incidents and skyfallers](#14-raids-incidents-and-skyfallers)
  - [15. Events, conditions and moods](#15-events-conditions-and-moods)
- **Presentation and tuning**
  - [16. Sprite atlases](#16-sprite-atlases)
  - [17. Angled hull walls](#17-angled-hull-walls)
  - [18. Map sizes](#18-map-sizes)
- [Things you can do with no HDS API at all](#things-you-can-do-with-no-hds-api-at-all)
- [Troubleshooting](#troubleshooting)

---

## How integration works

HDS gives you three mechanisms. Pick whichever fits; they can be mixed freely.

**A. `modExtensions` on your own Def.**
The most common case. You attach an HDS extension class to a def you already own, and HDS picks it
up automatically. Every extension class lives in the namespace
`horizons.deepsea.Core.ModExtensions` (the event ones are in `horizons.deepsea.Core.Events`), and you
always write the fully qualified name in the `Class` attribute:

```xml
<modExtensions>
  <li Class="horizons.deepsea.Core.ModExtensions.ApparelSetBonusExtension">
    <requiredCompanionDefName>MyMod_HardsuitHelmet</requiredCompanionDefName>
    <oxygenProtection>1.0</oxygenProtection>
  </li>
</modExtensions>
```

**B. A standalone HDS Def in your own `Defs` folder.**
Used when you are registering content that has no def of its own to hang off, such as "these
animals belong in the Twilight zone". Multiple defs from different mods are merged, so you never
overwrite another mod's list:

```xml
<Defs>
  <HDS_BiomeContentDef>
    <defName>MyMod_Content_Twilight</defName>
    <biome>HDS_Underwater_Twilight</biome>
    ...
  </HDS_BiomeContentDef>
</Defs>
```

**C. A plain RimWorld `PatchOperation`.**
Used when you want to add an HDS extension to a def you do *not* own, for example another mod's
apparel. Wrap it in `MayRequire` so it is a no-op when that mod is absent. See
[Things you can do with no HDS API at all](#things-you-can-do-with-no-hds-api-at-all).

### Soft dependency

None of this requires HDS to be loaded. If HDS is absent, RimWorld ignores an unknown
`modExtensions` entry, and an unknown Def type is skipped with a red log line. To stay fully silent,
put your HDS defs in a folder guarded by `loadFolders.xml`, or add them via a
`PatchOperation ... MayRequire="horizons.deepsea"`.

---

## The five depth zones

Everything in HDS is organised around five zone biomes. Use these exact defNames.

| Zone biome defName | Depth range | Character | Reached by |
|---|---|---|---|
| `HDS_Underwater_Sunlight` | 0 - 200 m | Bright, coral and kelp, open water | dive gear |
| `HDS_Underwater_Twilight` | 200 - 1000 m | Fading light, rising pressure | dive gear |
| `HDS_Underwater_Midnight` | 1000 - 4000 m | Dark, claustrophobic | oceanic elevator |
| `HDS_Underwater_Abyssal` | 4000 - 6000 m | Sparse plain, crushing pressure | elevator tier 1 |
| `HDS_Underwater_Hadal` | 6000 - 11000 m | Trenches, near-lethal | elevator tier 2 |

There is no `HDS_Underwater_Shallow`. It existed in an early version and was removed; if you find it
in an old guide or an old patch of yours, map it to `HDS_Underwater_Sunlight`.

`HDS_Ocean_Crust` is the sea-floor world-map biome. It is not a playable depth zone and is not
settleable. Do not target it.

### Zone-relative depth values

The per-zone anchor depths used internally (`HDS_BiomeDepthTable`) are
Sunlight 100 m, Twilight 600 m, Midnight 2500 m, Abyssal 5000 m, Hadal 8000 m. These are the values
that `depthThreshold` and `maxSeverityDepth` in [section 5](#5-custom-depth-hazards) are compared
against, and the depths the oceanic elevator tiers are aligned to.

---

## Quick reference

| What you want | Use |
|---|---|
| Apparel supplies oxygen / resists pressure | `HDS_OxygenSupply` / `HDS_PressureResistance` in `<equippedStatOffsets>` |
| Gene grants underwater protection | the same two stats in `<statOffsets>` on the GeneDef |
| Species survives underwater unaided | the same two stats in `<statBases>` on the race ThingDef |
| A hediff or implant grants protection | the same two stats in `<statOffsets>` on the HediffDef stage |
| Stop the drowning hediff in a flooded room | nothing extra - it reads those two stats, see [section 1](#1-apparel-oxygen-and-pressure-protection) |
| Suit + helmet only work together | `ApparelSetBonusExtension` on the body piece |
| Same, without an extension | split the values across the pieces the way vanilla splits the vacsuit |
| Your dive gear lights the seafloor | nothing - sealing gear lights up by itself, see [section 2a](#2a-the-diver-light) |
| Change or suppress that light | `DiverLightExtension` on the apparel |
| Your own depth-scaled hediff | `HediffUnderwaterHazardExtension` on the HediffDef |
| Register animals in a zone (bulk) | `HDS_BiomeContentDef`, or `HDS_ZoneAnimalDef` for animals only |
| Register one animal from its own def | `AnimalSpawnExtension` on the PawnKindDef |
| Add plants / terrain / rocks to a zone | `HDS_BiomeContentDef` |
| Add one rock type from its own def | `RockUnderwaterExtension` on the rock ThingDef |
| Add one terrain from its own def | `TerrainZoneExtension` on the TerrainDef |
| Add one plant from its own def | `PlantZoneExtension` on the plant ThingDef |
| Keep HDS content off a terrain | `TerrainWaterExtension` on the TerrainDef (`blocksContent`) |
| Spawn landmark things on a zone's maps | `HDS_DeepLandmarkConfigExtension` on the zone BiomeDef |
| Allow a world landmark on the sea floor | `HDS_OceanLandmarkWhitelistDef` |
| A themed content layer for maps | `HDS_BiomeVariantDef` |
| Your biome is a map-side zone variant | `HDS_DeepSubBiomeExtension` on the BiomeDef |
| Your biome is a world-map sea-floor sub-biome | `HDS_WorldSubBiomeExtension` on the BiomeDef |
| Treat a foreign biome as a depth zone | `BiomeUnderwaterExtension` on the BiomeDef |
| Allow a building outdoors underwater | `BuildingResistWaterExtension` on the ThingDef |
| Weapon usable underwater | `WeaponAllowedUnderwaterExtension`, or `HDS_BasicAllowedWeaponsDef` |
| Your incident or raid may fire underwater | `HDS_AllowedIncidentsDef` |
| Let a world condition through underwater | `HDS_AllowedGameConditionsDef` |
| Your skyfaller may arrive underwater | `HDS_SkyfallerWhitelistDef` |
| Add a faction to underwater raids | `HDS_UnderwaterRaidDef` |
| A new ambient underwater event | `HDS_UnderwaterEventDef` + `HDS_EventLinkExtension` |
| Multi-frame sprites from one texture | `HDS_AtlasDef` + `Graphic_AtlasMulti` |
| Bevelled corners on your hull walls | `AngledWallHullExtension` on the wall ThingDef |
| Register a divable water biome | `HDS_WaterBiomeWhitelistDef` |
| Pressure rules for your building material | `HDS_MaterialPressureRulesDef` |
| Depth limit for your mechanoid | `HDS_MechDepthRulesDef` |
| Gate a ritual outcome underwater | `HDS_RitualOutcomeWhitelistDef` |

### Not extensible on purpose

These are framework. HDS reads only its own copy, so shipping your own def of these types does
nothing - the value is a design decision of the mod rather than a setting.

| What | Where it lives | Why |
|---|---|---|
| Which terrain is divable water | `HDS_WaterTerrainRegistryDef` | "only real deep water is divable" is the mod's premise; an opt-in would let any puddle become a dive route |
| Generated map sizes | `HDS_MapSizeConfigDef` | read by fixed defName; the quick reference used to list this as extensible, which was wrong |
| Sprite atlases | `HDS_AtlasDef` | looked up by its own name, so your atlas serves your textures and never attaches to ours |

Nothing here is tamper-proof: a `PatchOperation` against our files always works, and RimWorld
offers no way to prevent that. The difference is that changing framework is a visible edit to
this mod rather than a one-line opt-in somewhere else.

Two more gates accept your entries but will not let you overwrite ours: incidents, ritual
outcomes, material pressure rules and mech depth limits are merged **additively**, and a duplicate
is refused with a log line instead of winning by load order. Water biome registrations are additionally checked for
plausibility - the biome has to actually be impassable, unbuildable or barren - so you declare
your ocean and the framework verifies it rather than taking your word for it.

---

## 1. Apparel: oxygen and pressure protection

Two independent hazards, two independent stats:

| Stat | Answers |
|---|---|
| `HDS_OxygenSupply` | hypoxia - how completely something supplies breathable air while submerged |
| `HDS_PressureResistance` | water pressure - how much of the water column is held off the body |

Both run `0` to `1`, where `1` means the hazard is fully negated. **Declaring a number on one of
these two stats is the whole API.** There is nothing else to register, and no reference to the HDS
assembly anywhere:

```xml
<ThingDef ParentName="ApparelMakeableBase">
  <defName>MyMod_RebreatherMask</defName>
  <!-- ... standard apparel fields ... -->
  <equippedStatOffsets>
    <HDS_OxygenSupply MayRequire="horizons.deepsea">0.60</HDS_OxygenSupply>
    <HDS_PressureResistance MayRequire="horizons.deepsea">0.25</HDS_PressureResistance>
  </equippedStatOffsets>
</ThingDef>
```

This is deliberately the same shape Odyssey uses for vacuum: one stat per hazard, filled in with
plain vanilla fields. `MayRequire="horizons.deepsea"` makes the line disappear when HDS is not
loaded, so the same def ships to players who do not run this mod - exactly what vanilla armour
does with `<VacuumResistance MayRequire="Ludeon.RimWorld.Odyssey">`.

**Where the number goes depends on what carries it - the stat is the same everywhere:**

| Source | Field |
|---|---|
| Worn apparel | `<equippedStatOffsets>` on the ThingDef |
| A species, always on | `<statBases>` on the race ThingDef (vanilla puts `VacuumResistance` on insects the same way) |
| A gene | `<statOffsets>` on the GeneDef - see [section 3](#3-genes) |
| A hediff, implant or surgery result | `<statOffsets>` on the HediffDef stage |

Because it is a real stat, you get things an extension cannot give: the values show up in the
item's stat block, so a player can compare two suits before diving; they show up in the pawn's
Character tab under Resistances as one running total; and everything above sums through vanilla
without HDS being involved.

### How protection adds up

- **Everything declared through the two stats is summed**, across all worn pieces and across all
  four sources above. A 0.6 mask plus a 0.4 suit gives 1.0, not 0.6.
- **Split a set across its pieces rather than gating it.** Vanilla gives the vacsuit 0.32 and its
  helmet 0.69, so only the pair reaches 1.0 and half a suit is honestly half a suit. HDS's own kit
  does the same: dive suit 0.50, helmet 0.30, portable oxygen tank 0.75. If you want a hard "only
  with the matching helmet" gate instead, see [section 2](#2-matched-apparel-sets).
- **There is no second channel.** HDS used to accept `ApparelGivenOxygenExtension`,
  `ApparelAntiPressureExtension`, `GeneUnderwaterExtension` and `RaceUnderwaterExtension` as a
  parallel way to declare the same two numbers. All four are gone; the two stats are the only
  input. If you have a def carrying one of them, move the value into the field from the table
  above.
- **Broken apparel (0 hit points) still applies its `equippedStatOffsets`** - that is vanilla's
  rule for equipped stat offsets and HDS does not override it. Only `ApparelSetBonusExtension`
  checks hit points.
- **The result is clamped to 0-1** at the end.
- **Vacsuits are covered by a shipped patch.** HDS patches `Apparel_Vacsuit` to 0.40 and
  `Apparel_VacsuitHelmet` to 0.60 of each protection, as plain `equippedStatOffsets` - so the pair
  reaches exactly 1.00 and either piece alone is honestly partial, mirroring how vanilla splits
  `VacuumResistance` 0.32 / 0.69 across the same two defs. No code recognises a vacsuit by name;
  patching those numbers yourself simply changes them.

Both hazards scale with map depth, so 0.5 protection is comfortable in the Sunlight zone and
useless in the Hadal trenches. Reserve 1.0 for gear that is meant to be an end-game answer.

### What the totals actually buy: the submersion hediff

A flooded room is a third effect on top of the two hazards, and it reads the same two numbers - so
there is nothing extra to declare for it. Standing in water applies one of two hediffs, and which
one, or none, is decided purely by the totals:

| Pawn's totals | Result while standing in water |
|---|---|
| oxygen below 0.50 | `HDS_WaterSubmersion` - the drowning variant. Up to Moving -0.65, Manipulation -0.20 and **Breathing -0.50** at full submersion. This is what makes an unprotected pawn collapse. |
| oxygen 0.50 or more | `HDS_WaterSubmersion_Suited` - sealed. Movement and fine work still suffer, breathing does not. |
| oxygen **and** pressure both at 1.0 | No hediff at all. Water that cannot reach the body cannot slow it either. |

Two things worth knowing:

- **Only oxygen picks the variant.** Pressure resistance never changes which hediff you get; it
  reduces barotrauma. A suit at 1.0 pressure and 0.2 oxygen still drowns its wearer.
- **Full immunity needs both stats at 1.0**, which is why HDS's own gene sits at exactly 1.0 / 1.0
  and why the complete dive kit (suit + helmet + tank) or the full patched vacsuit set gets there
  too. A partial kit never does.

The thresholds live in `HDS_EnvironmentConfig` as `Submersion_SuitedOxygenThreshold` and
`Submersion_ImmunityThreshold`.

---

## 2. Matched apparel sets

Use this when a suit should only protect while its helmet is also worn. Put the extension on **one**
piece (normally the body piece); the companion piece carries no protection extension of its own.

```xml
<ThingDef ParentName="ApparelMakeableBase">
  <defName>MyMod_HardsuitBody</defName>
  <modExtensions>
    <li Class="horizons.deepsea.Core.ModExtensions.ApparelSetBonusExtension">
      <requiredCompanionDefName>MyMod_HardsuitHelmet</requiredCompanionDefName>
      <oxygenProtection>1.0</oxygenProtection>
      <pressureProtection>1.0</pressureProtection>
    </li>
  </modExtensions>
</ThingDef>
```

| Field | Default | Meaning |
|---|---|---|
| `requiredCompanionDefName` | *(empty)* | defName of the apparel that must also be worn. |
| `oxygenProtection` | `1.0` | Added once the set is complete. |
| `pressureProtection` | `1.0` | Added once the set is complete. |

The set bonus is evaluated after the normal apparel pass, and adds on top of it. Both pieces must be
intact.

Consider whether you need it. Splitting the numbers the vanilla way - suit 0.4, helmet 0.6 through
`equippedStatOffsets` - gets you "only the pair fully seals" with no extension at all, and each
piece then honestly reports what it does on its own. The set bonus is for the stricter rule where
half the set must be worth exactly nothing.

No shipped HDS kit uses it any more: the steampunk suit and helmet and the two patched vacsuit
pieces were all converted to split `equippedStatOffsets`. The extension stays supported for kits
that want the hard gate.

---

### 2a. The diver light

Deep maps are dark. A diver whose gear seals them carries a light that feeds the vanilla glow grid,
so the seafloor around them reads as brightly lit as the patch under a surface aperture.

**Your dive suit gets this for free.** If a pawn's worn apparel supplies at least `0.75`
`HDS_OxygenSupply` **and** `0.75` `HDS_PressureResistance`, they light up - no extension, no
reference to the HDS assembly. Half a kit stays dark, which is deliberate: the light is the reward
for a finished outfit.

Note the gate is what the pawn is **wearing**. A gene or a hediff that grants full protection does
not light anything up - breathing water is not the same as carrying a lamp.

Use `DiverLightExtension` when you want to change that light or opt out of it:

```xml
<ThingDef ParentName="ApparelMakeableBase">
  <defName>MyMod_HardsuitHelmet</defName>
  <modExtensions>
    <li Class="horizons.deepsea.Core.ModExtensions.DiverLightExtension">
      <glowRadius>14</glowRadius>
      <overlightRadius>5</overlightRadius>
      <glowColor>(190,225,255,0)</glowColor>
    </li>
  </modExtensions>
</ThingDef>
```

| Field | Default | Meaning |
|---|---|---|
| `emitsLight` | `true` | `false` turns the light off for the whole outfit, overriding every other worn piece and the automatic gate above. The opt-out for gear that seals and is meant to stay dark. |
| `requiresSealedGear` | `true` | The lamp only burns while the wearer's worn apparel actually seals them. Set `false` for a headlamp or hand lantern that lights regardless. |
| `glowRadius` | *(def default, 9)* | Glow radius in cells. Negative keeps the default. |
| `overlightRadius` | *(def default, 3)* | Fully-lit core radius in cells. Negative keeps the default. |
| `glowColor` | *(def default, warm near-white)* | Written like any glower def: `(255,244,210,0)`. Left out keeps the default. |

Put it on the piece that carries the lamp - both HDS helmets declare it, their suits do not. When
several worn pieces declare a light, the largest radius wins; wearing a second lamp never makes a
diver dimmer. Broken apparel (0 hit points) contributes nothing, same as on the protection side.

The defaults live on the `HDS_DiverLightGlower` ThingDef, so a patch to that def retunes every diver
light that does not override the value itself.

---

## 3. Genes

> **Biotech only.** Genes are a Biotech feature end to end, so put
> `MayRequire="Ludeon.RimWorld.Biotech"` on every `GeneDef` and `GeneCategoryDef` you ship - on
> the def, or on a `PatchOperation` wrapping the file. Without it the def loads into a database
> that nothing without the expansion ever reads. HDS's own gene carries the attribute for the same
> reason, and nothing in HDS breaks when it is absent: the protection numbers travel through the
> `HDS_OxygenSupply` / `HDS_PressureResistance` stats, not through the gene.

A gene declares protection the same way vanilla's vacuum genes do - `statOffsets`, no extension,
no code:

```xml
<GeneDef MayRequire="Ludeon.RimWorld.Biotech">
  <defName>MyMod_Gillfolk</defName>
  <exclusionTags>
    <li>HDS_AbyssalAdaptation</li>
  </exclusionTags>
  <statOffsets>
    <HDS_OxygenSupply MayRequire="horizons.deepsea">0.60</HDS_OxygenSupply>
    <HDS_PressureResistance MayRequire="horizons.deepsea">0.40</HDS_PressureResistance>
  </statOffsets>
</GeneDef>
```

RimWorld renders `statOffsets` itself, so the numbers appear in the gene tooltip, in the xenotype
editor and in the pawn's Character tab without HDS doing anything. A gene whose effect lives in
code instead shows an empty tooltip and teaches the player nothing.

That is exactly how HDS's own gene is built. It ships one, `HDS_Gene_AbyssalAdaptation`
(label "abyssal adaptation"), at 1.0 on both stats and with no code behind it - so a gene you
write by hand is treated identically. Share its `HDS_AbyssalAdaptation` exclusion tag if yours is
a spectrum variant that should not stack with it, the way `VacuumResistance_Partial` and
`VacuumResistance_Total` share theirs.

`HDS_Gene_SubmergeResistance` was removed - it was the same adaptation at half effect, and the
abyssal gene required it as a prerequisite, so the pair read as two genes for one idea. Saves and
xenotypes naming it are redirected to `HDS_Gene_AbyssalAdaptation` on load. Its exclusion tag
`HDS_SubmergeResistance` is still listed on the surviving gene alongside the current one, because
tags are plain strings that no back-compatibility pass rewrites - a gene of yours written against
the old tag keeps excluding correctly, but use `HDS_AbyssalAdaptation` in anything new.

`GeneUnderwaterExtension` was the older way to say this and has been removed. If you carried one,
move its `oxygenProtection` / `pressureProtection` into `statOffsets` under the two stat names -
and note the combination rule changed with it: the extension took the best value across genes,
`statOffsets` sum. A gene meant to lift a 0.50 species to 0.75 declares `0.25` now, not `0.75`.

---

## 4. Races and animals: naturally aquatic

Goes on the **race ThingDef**, not on a PawnKindDef. Works for humanlikes and animals alike.

It is `statBases`, which is how vanilla makes insects immune to vacuum. No extension, and the
species' resistance is visible in its info card:

```xml
<ThingDef ParentName="AnimalThingBase">
  <defName>MyMod_ReefEel</defName>
  <statBases>
    <HDS_OxygenSupply MayRequire="horizons.deepsea">1.0</HDS_OxygenSupply>
    <HDS_PressureResistance MayRequire="horizons.deepsea">0.50</HDS_PressureResistance>
  </statBases>
</ThingDef>
```

**`HDS_OxygenSupply` at `1.0` is also the "this species belongs in water" declaration.** A species
that supplies itself with all of its own air breathes water, so HDS treats it as naturally aquatic:
the hazard tick skips it entirely, and the "aquatic animals only breed in water" rule applies to it.
There is no separate switch to set. Anything below `1.0` is a species that copes in the shallows and
is in trouble deeper down, which is what a partial value is for.

`RaceUnderwaterExtension`, with its `isAquatic` / `oxygenProtection` / `pressureProtection` fields,
was the older way to say all of this and has been removed. Move the two numbers into `statBases`;
`isAquatic` needs no replacement, since full oxygen now carries that meaning by itself.

> **This does not decide where the species spawns.** Where an animal appears is decided purely by
> the zone registration in [section 6](#6-animals-registering-spawns). The two values here decide
> whether it *survives* wherever it actually ends up: spawned, tamed and walked down by a caravan,
> or wandering in from another zone. A value below `1.0` means the species takes depth-scaled
> hazard damage in the deeper zones, not that it is kept out of them.

> **You often do not need this for animals.** Any animal registered through
> [section 6](#6-animals-registering-spawns) is added to an internal survival whitelist, because
> `WeightedAnimal.aquatic` defaults to `true`. Set `<aquatic>false</aquatic>` on the entry if you
> deliberately want a land animal that suffocates. Declare the stats above when you want the
> species to survive underwater *without* being registered as a spawner, or when you deliberately
> want a fragile species that can be hurt by depth.

> **Submarine traders and visitors bring no animals at all**, aquatic or not. The trader and
> visitor incidents strip every animal out of an arriving party before anyone is put on the map,
> by shuttle and by pod alike, and move a trade caravan's stock onto the trader so nothing is lost
> with the carriers. The vehicle is the pack animal. Registering an aquatic species here does not
> change that - it decides what survives on the sea floor, not who comes visiting.

---

## 5. Custom depth hazards

Register any HediffDef as a depth-scaled hazard. HDS applies, scales and removes the severity for
you, roughly every 250 ticks. Anything beyond severity (organ damage, thoughts, capacity offsets)
belongs in your HediffDef stages or your own code.

```xml
<HediffDef>
  <defName>MyMod_NitrogenNarcosis</defName>
  <label>nitrogen narcosis</label>
  <hediffClass>HediffWithComps</hediffClass>
  <isBad>true</isBad>
  <stages>
    <!-- ... your stages ... -->
  </stages>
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

| Field | Default | Meaning |
|---|---|---|
| `depthThreshold` | `0` | Map depth in metres before the hazard activates. Below it the hediff is removed. |
| `severityPerCheck` | `0.01` | Severity added per check, scaled by `1 - protection`. Useful range 0.005 to 0.05. |
| `maxSeverityDepth` | `200` | Depth at which `maxSeverity` is reached. |
| `maxSeverity` | `1.0` | Hard cap regardless of depth. |
| `protectionSource` | `None` | `None`, `Oxygen` or `Pressure`. Chooses which of the two protection pools reduces it. |
| `individualSensitivity` | `1~1` | Per-pawn susceptibility, rolled once from the pawn id and the hediff and stable for that pawn's life. Scales both the rate and the cap. |
| `invertProtection` | `false` | Flips `protectionSource` from mitigation into cause: the gear that would protect is what drives the hazard instead. |

Use the zone anchor depths from [the zone table](#zone-relative-depth-values) when picking
thresholds. The example above starts in the Twilight zone and peaks at Midnight.

### `severityPerCheck` is a net rate

Give your hediff a `HediffCompProperties_SeverityPerDay` with a negative rate: that is how a pawn
who leaves the depth band recovers, and HDS has no separate recovery number of its own.

**It does not eat into `severityPerCheck`.** While the pawn is exposed HDS adds your declared
`severityPerDay` back on top, so what you wrote is what accrues. Do not pre-compensate for it.

That matters most with `individualSensitivity`, because sensitivity scales the accumulation and
nothing scales the recovery. If the two rates were left to fight, a sensitivity range would not
scale the hazard - it would flip the sign of the net rate partway through the range, and the
resistant end of your roster would never accumulate anything at all.

Severity **above** the current depth's cap is left to your `severityPerDay` to walk down rather
than being clamped, so a pawn ascending out of deep water carries the illness up with them instead
of losing it the instant the new map loads. A hediff with no `severityPerDay` comp is clamped
instead - there would otherwise be nothing to bring it back down.

### 5a. Mechanoids: depth limits

Mechanoids do not get hypoxia and do not get `HDS_Pressure`; they get `HDS_MechHullCrush`, driven
by a separate table keyed on weight class. How deep your mech survives is one entry:

```xml
<HDS_MechDepthRulesDef>
  <defName>MyMod_MechDepth</defName>
  <label>my mech depth limits</label>
  <classes>
    <li>
      <label>my pressure-rated hauler</label>
      <races>
        <li>MyMod_DeepHauler</li>
      </races>
      <maxDepthMeters>-1</maxDepthMeters>
    </li>
  </classes>
</HDS_MechDepthRulesDef>
```

| Field | Default | Meaning |
|---|---|---|
| `races` | empty | Exact race defNames this entry claims. Checked **before** `weightClass`. |
| `weightClass` | empty | defName of a `MechWeightClassDef` (`Light`, `Medium`, `Heavy`, `UltraHeavy` in vanilla). A plain string, so your own weight class works here. |
| `maxDepthMeters` | `100` | Depth the mech survives in open water. Below it hull crush accumulates. `-1` = no limit. |
| `severityPerCheck` | `0.02` | Severity added per check (250 ticks) per full `severityRampMeters` past the limit. |
| `severityRampMeters` | `500` | Metres past the limit that count as one full dose. Larger = gentler slope. |

The default table runs **opposite to combat strength**: light mechs go deepest (5000 m), then
medium (2500 m), heavy (600 m), ultraheavy (100 m). That is the real physics - hoop stress in a
pressure hull is `P x r / t`, so for a given wall thickness the larger hull fails first, and a
centipede is the worst possible pressure vessel. It is also the better game: a deep colony keeps
its light utility mechs and its labour but cannot field a heavy mech army in the abyss.

**Where a modded mech lands if you do nothing.** Resolution runs race, then weight class, then
catch-all, so every mech gets an answer:

| Your mech | Result |
|---|---|
| Sets a vanilla `mechWeightClass` (`Light` to `UltraHeavy`) | Picks up the HDS rule for that class. Nothing to do. |
| Sets your own `MechWeightClassDef` | No HDS rule claims it, so it falls to the catch-all: 2500 m. Ship a `weightClass` entry naming your class defName to change that - the class is unclaimed, so it is accepted. |
| Sets no weight class at all | Catch-all: 2500 m. Same as most vanilla mechanoids. |
| Needs something specific either way | Ship a `races` entry. **A `races` entry beats every weight-class rule, including ours** - naming a race is the narrow, deliberate statement. |

So a modded mech is never silently exempt and never needs HDS to know about it in advance. The
only case that needs a decision from you is a mech whose pressure rating genuinely does not follow
from its size - a purpose-built deep-sea hauler, say - and that is the `races` entry.

Three things worth knowing before you tune this:

- **The lever is the depth compensator.** The limit only applies in open water. A mech standing in
  a room that is pressurised takes nothing at any depth, and existing hull crush heals off on its
  own, so a mech pulled inside before it is destroyed recovers. Partial compensation scales the
  load down proportionally.
- **An entry naming neither a race nor a weight class is a catch-all.** It matches any mech and is
  sorted behind every specific entry, so it cannot shadow yours. HDS ships one, because
  `mechWeightClass` is optional on a race and most vanilla mechanoids never set it - without the
  catch-all a pikeman would have no limit at all. Only the first catch-all in load order has any
  effect; a second is refused with a log line.
- **Additive, ours first.** You may claim a weight class or a race nobody has claimed yet; you may
  not redefine one HDS already covers. A collision is refused with a log line rather than winning
  by load order.

---

## 6. Animals: registering spawns

Registering an animal does two things at once: it makes the animal eligible for HDS wildlife
spawning in that zone, and it whitelists the animal as underwater-survivable.

There are two supported routes. Use whichever matches your situation.

### Route A: `HDS_BiomeContentDef` (bulk, recommended for your own animals)

One def can carry many animals for one zone. Multiple defs targeting the same zone are merged
across mods, so you are never in conflict with HDS or another mod.

```xml
<Defs>
  <HDS_BiomeContentDef>
    <defName>MyMod_Content_Twilight</defName>
    <biome>HDS_Underwater_Twilight</biome>
    <animals>
      <li>
        <animal>MyMod_LanternFish</animal>
        <commonality>2.0</commonality>
        <schooling>true</schooling>
      </li>
      <li>
        <animal>MyMod_GulperEel</animal>
        <commonality>0.4</commonality>
        <predator>true</predator>
      </li>
      <li MayRequire="SomeAuthor.SomeFishMod">
        <animal>OtherMod_Hatchetfish</animal>
        <commonality>1.1</commonality>
      </li>
    </animals>
  </HDS_BiomeContentDef>
</Defs>
```

| Field on each `<li>` | Default | Meaning |
|---|---|---|
| `animal` | *(required)* | defName of the **PawnKindDef**. |
| `commonality` | `1.0` | Relative spawn weight. Useful range 0.1 to 3.0. |
| `predator` | `false` | Adds the animal to the **Predator Activity** incident pool. |
| `schooling` | `false` | Adds the animal to the **Migrating Fish Swarm** incident pool. |
| `aquatic` | `true` | Whether registering also grants underwater survival. |
| `mayRequire` | *(empty)* | Package ID that must be active, as a child element. Skips the entry silently otherwise. |

Note the two ways to make an entry conditional: the vanilla `MayRequire="..."` XML attribute
(removes the node at load time) or the `<mayRequire>` child element (HDS skips the entry at
runtime). Either works; the attribute is cleaner.

> **Animals only?** `HDS_ZoneAnimalDef` is a slimmer variant of the same thing: identical `biome`
> field and identical `animals` list, but no plants, rocks, terrain or generation tuning. Use it
> when you are registering nothing but wildlife and would rather not have an
> `HDS_BiomeContentDef` that is 90 percent empty. Both merge into the same per-zone pools, so you
> can mix them freely.
>
> ```xml
> <HDS_ZoneAnimalDef>
>   <defName>MyMod_ZoneAnimals_Twilight</defName>
>   <biome>HDS_Underwater_Twilight</biome>
>   <animals>
>     <li><animal>MyMod_LanternFish</animal><commonality>2.0</commonality></li>
>   </animals>
> </HDS_ZoneAnimalDef>
> ```

### Route B: `AnimalSpawnExtension` (one animal, from its own def)

Better when you are writing a compatibility patch for someone else's fish, because the registration
travels with the PawnKindDef.

```xml
<PawnKindDef>
  <defName>MyMod_Clownfish</defName>
  <modExtensions>
    <li Class="horizons.deepsea.Core.ModExtensions.AnimalSpawnExtension">
      <biomes>
        <li><biome>HDS_Underwater_Sunlight</biome><commonality>2.0</commonality></li>
        <li><biome>HDS_Underwater_Twilight</biome><commonality>0.5</commonality></li>
      </biomes>
      <schooling>true</schooling>
      <predator>false</predator>
    </li>
  </modExtensions>
</PawnKindDef>
```

| Field | Default | Meaning |
|---|---|---|
| `biomes` | *(required)* | List of `<biome>` / `<commonality>` pairs, one per zone. |
| `predator` | `false` | Predator Activity pool. |
| `schooling` | `false` | Migrating Fish Swarm pool. |
| `requiredMod` | *(empty)* | Package ID that must be active for the registration to apply. |

For a foreign mod's animal, add the extension by patch and gate the whole operation:

```xml
<Operation Class="PatchOperationSequence" MayRequire="SomeAuthor.SomeFishMod">
  <success>Always</success>
  <operations>
    <li Class="PatchOperationAdd">
      <xpath>Defs/PawnKindDef[defName="OtherMod_Trout"]/modExtensions</xpath>
      <value>
        <li Class="horizons.deepsea.Core.ModExtensions.AnimalSpawnExtension">
          <requiredMod>SomeAuthor.SomeFishMod</requiredMod>
          <biomes>
            <li><biome>HDS_Underwater_Sunlight</biome><commonality>1.8</commonality></li>
          </biomes>
          <schooling>true</schooling>
        </li>
      </value>
    </li>
  </operations>
</Operation>
```

If the target def has no `<modExtensions>` node yet, use `PatchOperationAddModExtension` instead of
`PatchOperationAdd`. HDS's own `Patches/HDS_VacsuitOxygen.xml` is a working example of that form.

HDS ships ready-made cross-mod registrations for several fish mods, one folder per target mod
under `Mod/HorizonsDeepsea/Mods/`. Each of those folders is only read when its mod is active -
see `Mod/HorizonsDeepsea/loadFolders.xml`, which is also where you add your own. Read
`Mod/HorizonsDeepsea/Mods/_TEMPLATE_CrossMod_AnimalSpawn.xml` for a full worked example; it sits
directly in `Mods/`, which is never loaded, so the template itself registers nothing.

### How many spawn: nothing here, by design

Registering species says *what* can spawn, never *how much*. A content def has no population field
at all, and that is deliberate: any number of content mods may widen a zone's species pool, because
variety is chosen per spawn and costs nothing, and none of them can raise how much life the zone
holds.

Both quantities are vanilla's own fields on the **BiomeDef**, read directly by vanilla's spawners:

| Field | Unit | Meaning |
|---|---|---|
| `animalDensity` | ecosystem weight per 10 000 cells | Vanilla fills up to a total `PawnKindDef.ecoSystemWeight`, so this is biomass, **not** a headcount. |
| `plantDensity` | share of cells | `1.00` = 10 000 plants per 10 000 cells, and is what vanilla's greenest biome (Grasslands) uses. |

Group size is vanilla's too, and it lives on the animal rather than on the biome:
`PawnKindDef.wildGroupSize`. `SpawnRandomWildAnimalAt` rolls `wildGroupSize.RandomInRange` and
scatters that many pawns around one entry cell, with radius `ceil(sqrt(wildGroupSize.max))`. A shoal
of guppies is a property of guppies, so put it on your fish - `HDS_Guppy` ships `0.1 / 4~10`,
`HDS_Tuna` `0.4 / 1~3`.

What the shipped zones use:

| Zone | `animalDensity` | `plantDensity` | derivation |
|---|---|---|---|
| Sunlight | 1.15 | 0.07 | 5.0 fish per 10k x avg ecoSystemWeight 0.230 |
| Twilight | 0.82 | 0.014 | 3.0 x 0.274 |
| Midnight | 0.44 | 0.0045 | 1.8 x 0.244 |
| Abyssal | 0.18 | 0.0015 | 0.9 x 0.201 |
| Hadal | 0.23 | 0.0022 | 1.2 x 0.195 |

Do not read those against vanilla's biomes (TropicalSwamp 6.50, Grasslands 3.70, Tundra 1.10)
without correcting for body size: a muffalo is `ecoSystemWeight` 1.1 and a guppy is 0.1, so the same
density buys eleven times as many fish as muffalo. The reference comment in
`1_HDS_BiomeDef_Sunlight.xml` carries the full reasoning and the real-ocean depth curve behind it.

> **This replaced an HDS-owned headcount** (`animalsPer10kCells` / `plantsPer10kCells` on
> `HDS_BiomeContentDef`), removed in 2026-07. If your def sets either field it will now fail to
> parse - delete the line. Two things were wrong with it: the animal conversion averaged the
> `ecoSystemWeight` of whatever pool happened to be installed, so a content-mod-heavy game silently
> ran several times denser than the zone was tuned for, and a cross-mod def could claim a zone's
> whole population on a first-wins basis. If you own a biome and want a different population, author
> `animalDensity` / `plantDensity` on that BiomeDef.

### Who spawns what: HDS or vanilla

The two halves are handled differently, on purpose.

**Ongoing wildlife is vanilla's.** `WildAnimalSpawner` draws from `BiomeDef.wildAnimals` weighted by
commonality - exactly the pool your registration fills - and aims at `animalDensity`. Two things it
cannot do underwater are patched rather than replaced: it looks for a reachable **map-edge** cell,
which a sealed cavern map has none of (`Patch_RCellFinder_UnderwaterAnimalEntry` and
`Patch_RCellFinder_UnderwaterAnimalMapGen` redirect that to an interior cell), and its target scales
by the map rectangle, which on a mostly-solid-rock map would cram the whole population into the
water (`Patch_WildAnimalSpawner_HabitableAreaTarget` scales it by habitable area instead). Entries
flagged `aquatic=false` are excluded from the injection.

**Plant regrowth is vanilla's.** `WildPlantSpawner` works per cell, so it has neither problem. At
startup HDS copies the plant lists into `BiomeDef.wildPlants` and then leaves vanilla in charge of
regrowth at the biome's own `plantDensity`. These vanilla biome fields therefore do
real work on underwater maps:

| Field | Effect |
|---|---|
| `wildPlantRegrowDays` | How long repopulating the zone takes. Shipped: 25 / 30 / 35 / 40 / 50 by depth. |
| `wildPlantsCareAboutLocalFertility` | Thins plants out over barren terrain. |
| `wildPlantsAreCavePlants` | Restricts the zone's flora to roofed cells. |
| `plantDensity` | How much grows. Authored on the BiomeDef; nothing in HDS overwrites it. |

The **initial** fill at map generation stays with HDS, because it has to scale to the habitable
water rather than to the map rectangle. `Patch_WildPlantSpawner_HabitableDensity` applies the same
correction to vanilla's ongoing target.

> **A biome that ships its own `wildPlants` is skipped.** That is how a cross-mod map biome stays
> safe: `ZWB_LotusWilds` also exists on the surface and carries its own land flora, so HDS neither
> fills nor overwrites it, vanilla stays blocked there, and `MapComponent_UnderwaterPlants` keeps
> refilling it from the HDS lists instead. Look for `plant(s) into BiomeDef` in the log to see which
> way a given biome went.

#### Making your plant regrow underwater

Vanilla's growth-season test (`PlantUtility.GrowthSeasonNow`) reads the **current** temperature of
the cell against the plant's `minGrowthTemperature` / `maxGrowthTemperature`, so a zone on
`constantOutdoorTemperature` passes it on its own and needs no patch. That value is not authored in
the BiomeDef XML: the zone ladder in `HDS_EnvironmentConfig` is stamped onto every zone biome at
startup (`OceanZoneUtility.ApplyZoneTemperaturesToBiomeDefs`), so the map, the world tile and the
`GameCondition_Underwater` offset can only ever state one temperature. What that means in practice:
Sunlight sits at 20 degrees and Twilight at 8, so plants regrow there, while the temperature is not
actually constant either - a Cold Current drives the map to -20 degrees and a Hot Current the other
way. Under those events growth stops, plants go leafless and the ones flagged `dieIfLeafless` die,
exactly as on the surface.

Because that gate cannot see which plant is being placed, the per-species check happens at startup
instead, and a plant that would not survive is **not** handed to vanilla:

| Your plant needs | Or it is rejected because |
|---|---|
| `plant.growMinGlow` at or below the daylight glow the zone actually delivers (0.90 Sunlight, 0.50 Twilight, 0.40 Midnight, 0.30 Abyssal, 0.20 Hadal), or `cavePlant true` | the zone never gets that bright, so the plant would sit at growth rate zero forever |
| not `plant.dieIfLeafless`, if the zone is colder than the leafless threshold | it would go leafless and then die |

A rejected plant is not lost: HDS's own spawner still places it, at a fixed growth stage. But it
will not regrow, so if you want it to come back, set `growMinGlow` to 0. The log names the plant,
the biome and the reason.

Note this check is about the zone's **baseline**, not about surviving events. A Cold Current can
still wipe out a `dieIfLeafless` plant that passed the check - that is the event working, and
vanilla handles the dying and the regrowth afterwards on its own.

---

## 7. Plants, rocks, terrain and ores

All four live in the same `HDS_BiomeContentDef` as animals. You can put them in the same def or in
separate defs; everything merges per zone. This is also where HDS keeps its own zone content, so
what you write here sits next to what the base mod writes and follows the same rules.

```xml
<Defs>
  <HDS_BiomeContentDef>
    <defName>MyMod_Content_Sunlight_Flora</defName>
    <biome>HDS_Underwater_Sunlight</biome>

    <!-- Relative to a vanilla land map of the same hilliness. 1.0 = vanilla amount.
         Only the open-ocean generator reads this; coastal maps use hand-authored clusters. -->
    <rockDensity>1.0</rockDensity>

    <!-- Directional sun shadows. Only sensible for the Sunlight zone. -->
    <allowSunShadows>true</allowSunShadows>

    <plants>
      <li>
        <plant>MyMod_SeaFan</plant>
        <commonality>1.5</commonality>
        <clusterSize>3~6</clusterSize>
        <clusterRadius>4</clusterRadius>
      </li>
    </plants>

    <terrains>
      <!-- No band given: valid across the whole map, competing with everything else. -->
      <li><terrain>MyMod_ShellSand</terrain><commonality>1.2</commonality></li>
    </terrains>

    <rocks>
      <li><rockDef>MyMod_CoralRock</rockDef><weight>2.0</weight></li>
      <!-- rareChance > 0 turns the entry into a rare ore deposit instead of common rock -->
      <li><rockDef>MineableGold</rockDef><rareChance>0.05</rareChance></li>
    </rocks>
  </HDS_BiomeContentDef>
</Defs>
```

| List | Field | Default | Meaning |
|---|---|---|---|
| `plants` | `plant` | *(required)* | ThingDef defName of the plant. |
| | `commonality` | `1.0` | Relative weight. |
| | `clusterSize` | `3~6` | IntRange of plants per cluster. |
| | `clusterRadius` | `4` | Cluster spread in cells. |
| | `sowable` | `false` | Declares the plant a **crop** of this zone rather than wild flora. Registry data only - see below. |
| `terrains` | `terrain` | *(required)* | TerrainDef defName. |
| | `commonality` | `1.0` | Share of its fertility band this terrain covers. See below. |
| | `minFertility` | `-999` | Lower fertility bound, inclusive. |
| | `maxFertility` | `999` | Upper fertility bound, exclusive. |
| `rocks` | `rockDef` | *(required)* | ThingDef defName of the mineable rock. |
| | `weight` | `1.0` | Relative weight among common rocks. |
| | `rareChance` | `0` | Above 0, treated as a rare ore deposit rather than common rock. Useful range 0.01 to 0.10. |

There is one more field on the def itself, `terrainVarietyFrequency` (default `0.03`), covered in
the next part.

### Declaring a plant an underwater crop

**HDS does not implement underwater farming.** It patches neither the growing-zone designator, nor
the plant picker, nor the sow work-giver, so vanilla's rules apply on a sea floor exactly as they do
on land - which in practice means vanilla's fertility bar rejects almost every cell. Pair HDS with a
dedicated aquatic-zone mod if you want farming down here.

What HDS does provide is the data such a mod needs. `sowable` on a plant entry declares "this plant
is a crop of this zone", and it is per zone on purpose: a species is a crop exactly where it already
grows wild. HDS itself ships exactly one - tube coral, which is sowable from Twilight down. Kelp is
wild-only: it has no harvest at all since the organic chain was removed, so it is not a crop
anywhere.

| Where | What | Why |
|---|---|---|
| Plant def | `plant.sowTags` containing `Ground` | Vanilla requirement - without it no growing zone can list the plant at all. HDS logs a warning if you set `sowable` on a plant that has no `sowTags`. |
| Plant def | `plant.sowResearchPrerequisites` | Optional, enforced by vanilla. The shipped tube coral hangs on `HDS_DeepseaBasics`. |
| Content def | `sowable` on the `plants` entry | Which zones claim it as a crop. |

Read it back from `HDS_BiomeContentDef`, all three static and safe to call after defs load:

| Method | Answers |
|---|---|
| `IsSowableInBiome(ThingDef, string biomeDefName)` | Is this plant a crop of that zone? |
| `IsSowableAnywhere(ThingDef)` | Is it an underwater crop in **any** zone - the cheap "belongs in water" test. |
| `LowestSowableFertilityMin(string biomeDefName)` | Lowest `fertilityMin` among that zone's crops, or `float.MaxValue` if it has none. |

That last one exists for the fertility problem specifically. Vanilla refuses a growing zone on
anything below potato's `fertilityMin` (0.9, the default every cultivated plant inherits), and the
sea floor is sand at 0.10 and gravel at 0.7 - practically the whole map fails. The number that
actually matters down here is the lowest bar among the zone's own crops, because a plant that asks
nothing of the ground (tube coral sets `fertilityMin` 0 and `fertilitySensitivity` 0) can live on bare
rock. Use `HDS_SubmergedCellUtility.IsSubmerged(map, cell)` to tell flooded sea floor from a drained,
sealed room - the latter is ordinary farmland and should keep playing by ordinary rules.

### How terrain is chosen

The merged `terrains` list is the **only** source HDS reads when it paints a sea floor. Two noise
fields decide each cell:

- **Fertility picks the band.** Only entries whose `minFertility`/`maxFertility` contain the cell's
  fertility are eligible. An entry with no bounds is eligible everywhere.
- **A second, coherent field picks the winner** among those, splitting the band by `commonality`.

That gives you both of the vanilla mechanics through one list. A band holding **one** entry is a
flat stretch of that terrain, the way `terrainsByFertility` behaved. A band holding **two or more**
entries mixes them as patches, the way a `terrainPatchMaker` behaved - and `commonality` is the
**area share** each one takes, not a per-cell dice roll. Two entries at `1.0` and `0.5` really do
cover two thirds and one third of that band, in contiguous blotches rather than speckle.

```xml
<terrains>
  <!-- Low fertility: nothing but gravel. -->
  <li><terrain>Gravel</terrain><maxFertility>0.4</maxFertility></li>

  <!-- Above it: mud blotches over a sand floor, roughly 40 / 60. -->
  <li><terrain>Sand</terrain><commonality>0.6</commonality><minFertility>0.4</minFertility></li>
  <li><terrain>Mud</terrain><commonality>0.4</commonality><minFertility>0.4</minFertility></li>
</terrains>
```

The same TerrainDef may appear as often as you like, once per band it covers. Set
`terrainVarietyFrequency` on the def to change how large the patches are - lower is bigger and
smoother. The five shipped zones run between `0.04` (Sunlight) and `0.015` (Hadal).

Two things HDS will refuse to place, so do not bother listing them: water terrains (the map is
already submerged) and entries with `commonality` at or below zero.

The zone BiomeDefs deliberately ship **no** `terrainsByFertility` of their own. HDS projects the
merged list back onto that field at startup so third-party code reading the vanilla field still
sees the truth. If your own biome does declare `terrainsByFertility`, HDS leaves it alone and uses
it as the fallback when no content def registers terrain for that biome.

### Registering a single rock from its own def

If your mod adds one rock type and you would rather not ship a content def:

```xml
<ThingDef ParentName="MineableBase">
  <defName>MyMod_BasaltPillow</defName>
  <modExtensions>
    <li Class="horizons.deepsea.Core.ModExtensions.RockUnderwaterExtension">
      <biomes>
        <li>HDS_Underwater_Abyssal</li>
        <li>HDS_Underwater_Hadal</li>
      </biomes>
      <weight>1.5</weight>
      <rareChance>0</rareChance>
    </li>
  </modExtensions>
</ThingDef>
```

Same three tuning fields as a `rocks` entry, plus the `biomes` list. Picked up on the first map-gen
query, no patching needed.

### Registering a single terrain from its own def

The terrain counterpart, with the same fields a `terrains` entry has:

```xml
<TerrainDef>
  <defName>MyMod_ManganeseNodules</defName>
  <modExtensions>
    <li Class="horizons.deepsea.Core.ModExtensions.TerrainZoneExtension">
      <biomes>
        <li>HDS_Underwater_Abyssal</li>
        <li>HDS_Underwater_Hadal</li>
      </biomes>
      <commonality>0.8</commonality>
      <minFertility>0.5</minFertility>
    </li>
  </modExtensions>
</TerrainDef>
```

Add the extension more than once to give the terrain a different share in different bands. Do not
confuse this with `TerrainWaterExtension` in [section 8](#8-terrain-deep-water): that one declares
a terrain **to be** water, this one declares where a terrain is **generated**.

### Registering a single plant from its own def

```xml
<ThingDef ParentName="PlantBase">
  <defName>MyMod_GlowKelp</defName>
  <modExtensions>
    <li Class="horizons.deepsea.Core.ModExtensions.PlantZoneExtension">
      <biomes>
        <li>HDS_Underwater_Twilight</li>
        <li>HDS_Underwater_Midnight</li>
      </biomes>
      <commonality>1.5</commonality>
      <clusterSize>3~6</clusterSize>
      <clusterRadius>4</clusterRadius>
    </li>
  </modExtensions>
</ThingDef>
```

All three extensions work the same way: they are the single-def shortcut, the content def is the
bulk route, and both feed the same merged list. Use the content def when you want to register
something you do not own - a vanilla terrain, or another mod's plant - because you cannot put a
mod extension on a def that is not yours without a patch. Neither route carries a `requiredMod`
field; put `MayRequire` on the patch or on the file instead.

### 7a. Diseases: a zone's illness pool

Same def, same merge rule, and the same split as animals: you contribute **which** diseases a zone can
throw, never **how often** it rolls.

```xml
<Defs>
  <HDS_BiomeContentDef>
    <defName>MyMod_Content_Abyssal_Diseases</defName>
    <biome>HDS_Underwater_Abyssal</biome>
    <diseases>
      <!-- commonality is vanilla's scale: 100 = as likely as flu in a temperate forest -->
      <li><disease>MyMod_Disease_PressureBends</disease><commonality>40</commonality></li>
    </diseases>
  </HDS_BiomeContentDef>
</Defs>
```

| Field | Default | Meaning |
|---|---|---|
| `disease` | *(required)* | IncidentDef defName of the disease incident. |
| `commonality` | `100` | Relative weight inside the zone's pool, on vanilla's scale. |
| `requiredMod` | *(empty)* | Package ID that must be active for the entry to count. Empty means always. |

`HDS_BiomeContentDef.InjectDiseasesIntoBiomeDefs` projects the merged list onto `BiomeDef.diseases`
at startup, so third-party readers see it on the biome like any vanilla one. The **rate** is
`diseaseMtbDays` on the zone BiomeDef and is not extensible from a content def - HDS sets it per zone
(55 / 70 / 85 / 100 / 120 days from Sunlight down to Hadal), on the same reasoning as
[how many spawn](#how-many-spawn-nothing-here-by-design): widening a pool is free, changing the rate
is a balance decision that must stay in one place.

Two things HDS deliberately keeps out of its own lists, worth matching unless you have a reason not
to: insect-vector diseases (there are no mosquitoes at 3000 m) and livestock diseases (nothing down
here is farmed as an animal).

---

## 8. Terrain: deep water

HDS recognises vanilla deep water by naming convention. Use this extension when your terrain is
water but does not follow that convention, or when you want to control the depth hint.

This is about what a terrain **is**, not about where it is generated - for that see
`TerrainZoneExtension` in [section 7](#7-plants-rocks-terrain-and-ores). The two are independent
and a terrain can carry both.

```xml
<TerrainDef>
  <defName>MyMod_AbyssalOoze</defName>
  <modExtensions>
    <li Class="horizons.deepsea.Core.ModExtensions.TerrainWaterExtension">
      <category>Ocean</category>
      <depthHint01>0.95</depthHint01>
      <isDeepWater>true</isDeepWater>
    </li>
  </modExtensions>
</TerrainDef>
```

| Field | Default | Meaning |
|---|---|---|
| `category` | `Unknown` | `Unknown`, `River`, `Lake` or `Ocean`. Drives map-gen decisions such as generated map size. |
| `depthHint01` | `0.5` | Normalised depth, 0 = surface, 1 = deepest. |
| `isDeepWater` | `false` | When true, pawns swim here on surface maps, accumulate swimming exhaustion, and HDS makes the terrain passable at startup. |

---

## 9. Map landmarks

Two different systems, easy to confuse:

### Things spawned on an underwater map

Attach to the **zone BiomeDef** (usually by patch, since you do not own it):

```xml
<Operation Class="PatchOperationAddModExtension" MayRequire="horizons.deepsea">
  <xpath>Defs/BiomeDef[defName="HDS_Underwater_Twilight"]</xpath>
  <value>
    <li Class="horizons.deepsea.Core.ModExtensions.HDS_DeepLandmarkConfigExtension">
      <spawnChance>0.15</spawnChance>
      <maxClustersPerMap>2</maxClustersPerMap>
      <landmarks>
        <li>
          <thingDefName>MyMod_SunkenBuoy</thingDefName>
          <weight>1.0</weight>
          <minCount>2</minCount>
          <maxCount>5</maxCount>
        </li>
      </landmarks>
    </li>
  </value>
</Operation>
```

| Field | Default | Meaning |
|---|---|---|
| `spawnChance` | `0.15` | Per-map probability that any landmark cluster spawns. |
| `maxClustersPerMap` | `1` | Separate placements per map. |
| `landmarks` `>` `thingDefName` | *(required)* | ThingDef to spawn. Missing defs are skipped with a dev log line. |
| `landmarks` `>` `weight` | `1.0` | Relative selection weight. |
| `landmarks` `>` `minCount` / `maxCount` | `1` / `1` | Cluster size range. |

> There is **no** `HDS_DeepLandmarkConfigDef` Def type. Older documentation described one; it never
> existed. This extension is the only landmark API.

### Landmarks on the ocean-floor world layer

Odyssey `LandmarkDef`s are filtered by a whitelist during world generation, so nothing appears on
the sea floor unless someone decided it belongs there. Add yours with a merged def:

```xml
<Defs>
  <HDS_OceanLandmarkWhitelistDef>
    <defName>MyMod_OceanLandmarks</defName>
    <allowedLandmarks>
      <li>MyMod_Landmark_HydrothermalField</li>
    </allowedLandmarks>
  </HDS_OceanLandmarkWhitelistDef>
</Defs>
```

### 9a. Where a gen step is allowed to run

**Do not put a structure gen step in a `MapGeneratorDef`.** Anything listed there runs on *every*
map that generator produces, including tiles whose world-map inspector shows no feature at all.

`Verse.MapGenerator.GenerateMap` builds its step list from four sources, and three of them are
gates:

| Source | Runs when |
|---|---|
| `MapGeneratorDef.genSteps` | always |
| `TileMutatorDef.extraGenSteps` | the tile carries that mutator |
| `BiomeDef.extraGenSteps` | the map has that biome |
| `GenStepDef.linkWithSite` | the map's site carries that `SitePart` (quest content) |

All four work on an underwater map exactly as on the surface - `map.TileInfo.Mutators` resolves
through `tile.Layer.Tiles[tile.tileId]`, so the ocean layer has its own mutator lists, populated
by vanilla's own `WorldGenStep_Mutators` running per layer.

So attach content to a mutator, and attach the mutator to a landmark:

```xml
<!-- 1. A mutator that carries your steps.  workerClass is optional: TileMutatorDef.Worker
        returns null without it and every vanilla call site uses Worker?. -->
<TileMutatorDef>
  <defName>MyMod_Mutator_SunkenRefinery</defName>
  <label>sunken refinery</label>
  <description>Shown in the world-map tile inspector.</description>
  <extraGenSteps>
    <li>MyMod_GenStep_SunkenRefinery</li>
  </extraGenSteps>
</TileMutatorDef>

<!-- 2. A landmark that rolls it.  Also add the landmark to HDS_OceanLandmarkWhitelistDef,
        or Patch_WorldLandmarks_CoverageFilter keeps it off the ocean layer. -->
<LandmarkDef>
  <defName>MyMod_Landmark_RefineryWreck</defName>
  <mutatorChances>
    <MyMod_Mutator_SunkenRefinery Required="True"/>
  </mutatorChances>
</LandmarkDef>
```

> Vanilla's own `AncientQuarry`, `AncientRuins` and `AbandonedColony*` mutators cannot be used as
> the hook down here. They set no `chanceOnNonLandmarkTile`, so they only ever arrive via their own
> `LandmarkDef`s - and those landmarks are not in `HDS_Whitelist_OceanLandmarks.xml`, so they never
> reach the ocean layer. Gating on those names gates on something that can never appear.

`GenStep_HDS_Vanilla` (the wrapper that runs a vanilla `GenStep` on the sea floor, holding the
dry-tile and gen-step scopes those steps need) adds one field on top:

| Field | Default | Meaning |
|---|---|---|
| `chance` | `1.0` | Probability the step runs, from the seeded generation random - stable for a given map seed. |

Use it when two steps share a mutator and should not both fire on the same tile.

> HDS has no quest system yet, so `linkWithSite` has no HDS equivalent. If your step needs a quest
> site - vanilla's `GenStep_GravshipWreckage` dereferences `parms.sitePart` without a null check,
> which is the tell - leave it out for now rather than feeding it a synthetic site part.

---

## 10. Biome variants

A biome variant is a themed content layer rolled during map generation: shipwreck field, nest
colony, ruin cluster and so on. It changes what is *spawned* on the seabed. Rocks, caves and base
terrain are not affected, those come from the per-zone gen steps.

```xml
<Defs>
  <HDS_BiomeVariantDef>
    <defName>MyMod_Variant_SunkenFreighter</defName>
    <weight>1.0</weight>
    <spawnChance>1.0</spawnChance>

    <allowedBiomesWeighted>
      <li><biome>HDS_Underwater_Sunlight</biome><weight>1.5</weight></li>
      <li><biome>HDS_Underwater_Twilight</biome><weight>0.8</weight></li>
    </allowedBiomesWeighted>

    <!-- Optional: only when the dive started from these surface biomes -->
    <allowedSurfaceBiomesWeighted>
      <li><surfaceBiome>TemperateForest</surfaceBiome><weight>1.4</weight></li>
    </allowedSurfaceBiomesWeighted>

    <!-- Optional: use a dedicated flora/fauna pool instead of the map's own -->
    <contentBiomeOverride>MyMod_Content_FreighterWreck</contentBiomeOverride>

    <tags><li>wreck</li></tags>

    <zoneGenSteps>
      <li Class="horizons.deepsea.Core.UnderwaterMapGen.BiomeVariants.GenStep_Underwater_SpawnBiomeVariantThings">
        <!-- ... gen step fields ... -->
      </li>
    </zoneGenSteps>
  </HDS_BiomeVariantDef>
</Defs>
```

| Field | Default | Meaning |
|---|---|---|
| `weight` | `1.0` | Fallback selection weight when `allowedBiomesWeighted` does not cover the current biome. |
| `spawnChance` | `1.0` | Chance the gen steps actually run once the variant is selected. |
| `allowedBiomesWeighted` | *(empty)* | Per-zone whitelist with individual weights. When set, the variant is eligible only for these zones. |
| `allowedBiomes` | *(empty)* | Plain whitelist using the global `weight`. Ignored when the weighted list is non-empty. Empty means all zones. |
| `allowedSurfaceBiomesWeighted` | *(empty)* | Filter on the surface biome the dive started from. A non-matching surface biome disqualifies the variant. |
| `contentBiomeOverride` | *(empty)* | `biome` key of an `HDS_BiomeContentDef` used exclusively for this variant's plants and animals. |
| `tags` | *(empty)* | Free-form descriptive tags. |
| `zoneGenSteps` | *(empty)* | GenSteps run after terrain generation. |

---

## 11. Custom biomes: map-side and world-side

Three extensions, three different jobs. Picking the wrong one is the most common integration
mistake, so here is the distinction up front:

| Extension | Question it answers |
|---|---|
| `BiomeUnderwaterExtension` | "My biome exists. Which HDS depth zone should it be treated as?" |
| `HDS_DeepSubBiomeExtension` | "When a player generates a map in zone X, may my biome replace it?" |
| `HDS_WorldSubBiomeExtension` | "May my biome appear as a coloured region on the ocean-floor world map?" |

### `BiomeUnderwaterExtension` - treat my biome as a depth zone

Without this, a map generated in an unknown biome falls back to the Sunlight zone: wrong pressure,
wrong lighting, wrong per-zone gen steps.

```xml
<BiomeDef>
  <defName>MyMod_GlowingReef</defName>
  <modExtensions>
    <li Class="horizons.deepsea.Core.ModExtensions.BiomeUnderwaterExtension">
      <isUnderwaterZone>true</isUnderwaterZone>
      <equivalentZone>HDS_Underwater_Twilight</equivalentZone>
    </li>
  </modExtensions>
</BiomeDef>
```

| Field | Default | Meaning |
|---|---|---|
| `isUnderwaterZone` | `true` | Must be true. |
| `equivalentZone` | `HDS_Underwater_Sunlight` | Which of the five zones your biome behaves as. Depth, hazards, lighting and the `HDS_GenStep_*_<Zone>` lookups all follow from this. |

There is no free-form `depthMeters` field. Depth is resolved from `equivalentZone`, which is what
keeps your biome consistent with the zone ladder.

### `HDS_DeepSubBiomeExtension` - a map-side variant of a zone

Registers your biome so that generating a map in that zone may substitute your biome for the base
one. This is the general mechanism; no C# patch required.

```xml
<BiomeDef>
  <defName>MyMod_KelpReef</defName>
  <modExtensions>
    <li Class="horizons.deepsea.Core.ModExtensions.HDS_DeepSubBiomeExtension">
      <equivalentZone>HDS_Underwater_Sunlight</equivalentZone>
      <spawnWeight>0.20</spawnWeight>
      <requiresWorldSubBiomes>
        <li>HDS_Sub_CoralGarden</li>
        <li>HDS_Sub_KelpForest</li>
      </requiresWorldSubBiomes>
    </li>
  </modExtensions>
</BiomeDef>
```

| Field | Default | Meaning |
|---|---|---|
| `equivalentZone` | `HDS_Underwater_Sunlight` | Which zone your biome is a variant of. |
| `spawnWeight` | `0.20` | Weight against the base zone's implicit 1.0. So 0.20 is roughly one map in six when yours is the only registered variant. |
| `requiresWorldSubBiomes` | *(empty)* | Restrict to world tiles carrying one of these sub-biomes. Empty means any tile of the zone. |

You normally want `BiomeUnderwaterExtension` **as well**, so the substituted biome still resolves to
the right depth zone everywhere else.

### `HDS_WorldSubBiomeExtension` - a world-map sea-floor region

The ocean floor is a single planet layer painted with sub-biomes (`HDS_Sub_CoralGarden`,
`HDS_Sub_AbyssalPlain`, and so on). This extension declares your biome as one of them and gates it
by depth zone.

```xml
<BiomeDef>
  <defName>MyMod_Sub_SpongeFlats</defName>
  <modExtensions>
    <li Class="horizons.deepsea.Core.ModExtensions.HDS_WorldSubBiomeExtension">
      <zones>
        <li>Twilight</li>
        <li>Midnight</li>
      </zones>
      <scoreOffset>0.1</scoreOffset>
    </li>
  </modExtensions>
</BiomeDef>
```

| Field | Default | Meaning |
|---|---|---|
| `zones` | *(empty)* | `OceanZone` values: `Sunlit`, `Twilight`, `Midnight`, `Abyssal`, `Hadal`. Empty means every zone. Note the shallowest one is spelled **`Sunlit`** here, unlike the biome defName. |
| `scoreOffset` | `0` | Added to your BiomeWorker's score. Positive makes the region more dominant, negative rarer. Currently unused, see below. |
| `sourceBiome` | *(empty)* | defName of the foreign **map** BiomeDef this tile stands in for. See below. |

> **BiomeWorkers are not consulted on the ocean layer right now.** `HDS_OceanLayerBuilder` runs
> vanilla world generation and then overwrites every tile from the depth field, so a `workerClass`
> and `scoreOffset` are carried but never scored. Placement of the two shipped cross-mod tiles is a
> seeded per-tile roll in `MaybePlaceSunlitSubBiome`. A third-party sub-biome therefore does not
> appear on the globe yet - the extension is still worth setting, because everything downstream
> (depth panel, settling, zone-suffixed lookups) resolves through it.

#### `sourceBiome`: your own biome on your own tile

A sub-biome def that inherits HDS's underwater base is a **proxy**: it borrows its label and its
world-map texture from the biome named in `sourceBiome`, and - since that biome also carries
`BiomeUnderwaterExtension` - settling or diving on such a tile now generates a map with the source
biome, not with the plain depth zone. What the player sees on the globe is what they land in.

Both halves are required. Without `BiomeUnderwaterExtension` on the source biome, HDS refuses the
substitution (logs a warning and falls back to the depth zone), because depth, lighting and every
zone-suffixed lookup would have nothing to resolve against. And because there is a single shared
ocean layer, the substitution only applies to the zone your source biome resolves to: diving deeper
below your tile correctly yields the next zone's biome, not yours again.

HDS's own workers are in `Core/World/BiomeWorkers_HDS_SubBiomes.cs`, and the two shipped cross-mod
tiles (`HDS_Sub_TidewrackReef`, `HDS_Sub_LotusWilds` in `Defs/BiomeDefs/HDS_SubBiomes.xml`) are a
complete worked example.

---

## 12. Buildings: ban, allow outdoors, sealed doors

**The default for every building is "sealed room only".** Being allowed outdoors is an opt-in, and
this extension is the only way to get it. There is no hidden list of blessed defNames: HDS opts the
vanilla interaction spots in exactly the same way you would, from
`Mod/HorizonsDeepsea/Patches/HDS_OutdoorBuildings.xml`.

Two things are decided in code rather than by name, because they have to work for buildings from
mods HDS has never seen:

- **Walls and doors** (`holdsRoof` or `IsDoor`) are always allowed outdoors. Without that nobody
  could build the first sealed room, so your walls need no extension.
- **Solar, wind and water power sources** are refused outright, matched by comp class name
  (`CompPowerPlantSolar`, `CompPowerPlantWind`, `CompPowerPlantWater`). If your generator uses one
  of those comps but is meant to work underwater, `allowOutdoors` overrides the ban, see below.

### Banning a building: there is no switch for this

`BuildingBannedUnderwaterExtension` **has been removed.** It let any def declare itself unbuildable
down here, which was a second modder-facing control for an axis that already had one, pointing the
other way. If your mod still ships one, delete it - it is ignored, and nothing replaces it one-to-one.

What decides the question now:

- A building that would merely **corrode** is buildable and corrodes. The material decides, through
  `HDS_MaterialPressureRulesDef`.
- A building that **physically cannot work** down here is refused by the power-source check above,
  which asks what the thing *does* (`CompPowerPlantSolar` / `Wind` / `Water`) rather than what it is
  called. That covers modded solar panels without anyone registering them.
- `BuildingResistWaterExtension` is the single remaining opt-in, for outdoors and for water immunity.

The `HDS.Building.BannedUnderwater` translation key still exists but is no longer used by this path;
the power-source refusal reports `HDS.Building.PowerSourceBanned` instead.

### Allow a building outdoors

```xml
<ThingDef ParentName="BuildingBase">
  <defName>MyMod_TidalGenerator</defName>
  <modExtensions>
    <li Class="horizons.deepsea.Core.ModExtensions.BuildingResistWaterExtension">
      <allowOutdoors>true</allowOutdoors>
      <immuneToWaterDamage>true</immuneToWaterDamage>
      <sealedDoor>false</sealedDoor>
    </li>
  </modExtensions>
</ThingDef>
```

| Field | Default | Meaning |
|---|---|---|
| `allowOutdoors` | `true` | Placeable outdoors on underwater maps. Also overrides the built-in ban on solar, wind and water power sources, which is how you ship a working tidal generator. |
| `immuneToWaterDamage` | `true` | Never takes water-exposure damage, even when made of wood. Covers the short circuit too. |
| `immuneToShortCircuit` | `false` | Never short-circuits in water, but still erodes. Only useful when `immuneToWaterDamage` is `false` - sealed electrics that are meant to corrode down here, just not to arc. |
| `sealedDoor` | `false` | Doors only. Treats the door as a permanently watertight bulkhead for the flood simulation, so a pawn walking through does not suspend the bilge pump. Leave `false` for ordinary water-resistant doors. |

The mere presence of the extension opts in, since both main fields default to `true`.

Without an opt-out, anything of yours that is standing in water and **carrying current** shorts
out: cables, batteries, generators, and consumers while they are actually drawing. Membership is
read off your comps (`CompPowerTransmitter` / `CompProperties_Battery` / `CompPowerPlant` and their
subclasses, or negative `PowerConsumption`), never off a def list, so you do not have to register
anything. Nothing shorts on a dead net - if the power is out, your building just sits there.

### Allowing someone else's building outdoors

Same extension, added by patch. This is what HDS itself does for the vanilla spots, so copy the
shape from `Patches/HDS_OutdoorBuildings.xml`:

```xml
<Operation Class="PatchOperationAddModExtension" MayRequire="Author.TheirMod">
  <xpath>Defs/ThingDef[defName="TheirMod_ObservationBuoy"]</xpath>
  <value>
    <li Class="horizons.deepsea.Core.ModExtensions.BuildingResistWaterExtension">
      <allowOutdoors>true</allowOutdoors>
    </li>
  </value>
</Operation>
```

Use `PatchOperationAddModExtension` when the target def has no `<modExtensions>` node yet; it adds
the node for you. Plain `PatchOperationAdd` on `.../modExtensions` fails on a def that has none.

---

## 13. Weapons

Weapons are blocked underwater unless allowed. Three tiers, first match wins.

**Tier 1, per weapon.** Highest priority, overrides every list:

```xml
<ThingDef ParentName="BaseHumanMakeableGun">
  <defName>MyMod_HarpoonGun</defName>
  <modExtensions>
    <li Class="horizons.deepsea.Core.ModExtensions.WeaponAllowedUnderwaterExtension">
      <isAllowedUnderwater>true</isAllowedUnderwater>
    </li>
  </modExtensions>
</ThingDef>
```

Set `false` to explicitly ban a weapon even when a list allows it.

**Tier 2, a merged whitelist def.** Note the class name is `HDS_BasicAllowedWeaponsDef`, not
`HDS_AllowedWeaponsDef`:

```xml
<Defs>
  <HDS_BasicAllowedWeaponsDef>
    <defName>MyMod_UnderwaterWeapons</defName>
    <allowedWeapons>
      <li>MyMod_HarpoonGun</li>
      <li>MyMod_UnderwaterBlade</li>
    </allowedWeapons>
  </HDS_BasicAllowedWeaponsDef>
</Defs>
```

Both tiers are also the pool arriving pawns are re-armed FROM. A trader, guard or visitor who turns
up carrying something the map would refuse to let them fire has it swapped for a weapon out of these
two tiers, preferring the same category (ranged for ranged). Only weapons NAMED by tier 1 or tier 2
are ever handed out. An unlisted melee weapon is allowed to be used underwater, but that permissive
default never puts a weapon in someone's hands - it only lets them keep the one they came with. List
your underwater weapons in tier 2 and they show up in traders' hands by themselves.

There is no third tier. `HDS_UnderwaterRaidDef.allowedWeapons` was once honoured as a fallback here;
it no longer is. That field still exists and still does its own job - picking the weapons a raider
spawns with, see [section 14](#14-raids-incidents-and-skyfallers) - but it no longer decides what
may be fired underwater. Use tier 1 or 2 for that.

---

## 14. Raids, incidents and skyfallers

### Add a faction to underwater raids

```xml
<Defs>
  <HDS_UnderwaterRaidDef>
    <defName>MyMod_UnderwaterRaid_Reavers</defName>
    <factions>
      <li>
        <factionDef>MyMod_ReaverFaction</factionDef>
        <weight>1.0</weight>
        <minPawns>3</minPawns>
        <maxPawns>18</maxPawns>
      </li>
    </factions>
    <allowedWeapons>
      <li>MyMod_HarpoonGun</li>
    </allowedWeapons>
    <arrivalMode>HDS_UnderwaterDrop</arrivalMode>
  </HDS_UnderwaterRaidDef>
</Defs>
```

| Field | Default | Meaning |
|---|---|---|
| `factions` `>` `factionDef` | *(required)* | FactionDef defName. |
| `factions` `>` `weight` | `1.0` | Relative selection weight. |
| `factions` `>` `minPawns` | `2` | Floor on the raider count. |
| `factions` `>` `maxPawns` | `6` | Safety cap on the raider count. Set it well above the size you expect. |
| `allowedWeapons` | *(empty)* | Which weapons this raid's pawns spawn holding. Does NOT decide what may be fired underwater - that is [section 13](#13-weapons). |
| `arrivalMode` | *(unset)* | `PawnsArrivalModeDef`. HDS ships `HDS_UnderwaterDrop`. |

**The group size is not `minPawns`..`maxPawns`.** `HDS_UnderwaterRaid` builds its group from the
incident's threat points through your faction's own `pawnGroupMakers`, exactly as a vanilla raid
does, so raid strength scales with the storyteller's threat scale and therefore with colony wealth.
`minPawns` / `maxPawns` are only a floor and a safety cap on that result. Consequences for your
faction:

* Give it a `pawnGroupMakers` entry with `kindDef` `Combat`, or the points path yields nothing and
  HDS falls back to generating `minPawns` pawns from `basicMemberKind`.
* Pawn cost decides party size on its own: cheap kinds produce large boarding parties, expensive
  elite kinds small squads. Tune `pawnGroupMakers`, not `maxPawns`.
* Raiders keep any weapon that is whitelisted underwater and any pawn that already counts as
  wearing dive gear keeps its own loadout, so a faction with sealed gear arrives in it.
* Everyone else is dressed in a complete kit taken from `Defs/Whitelists/HDS_Whitelist_DiveGearSets.xml`,
  rolled per pawn so a raid arrives mixed rather than in uniform.

### Ship your own dive gear set

No apparel defName is hardcoded in HDS. Add a kit by shipping a `HDS_DiveGearSetDef`; every loaded
def joins the pool that raiders, map-generated site pawns and the Ideology ritual recruit draw from.

```xml
<Defs>
  <HDS_DiveGearSetDef>
    <defName>MyMod_DiveKit</defName>
    <label>my dive kit</label>
    <usableUnderwater>true</usableUnderwater>   <!-- false parks it here unused -->
    <fullProtection>true</fullProtection>       <!-- verified against the pieces, see below -->
    <minTechLevel>Industrial</minTechLevel>     <!-- optional, omit for no bound -->
    <selectionWeight>1.0</selectionWeight>
    <apparel>
      <li>MyMod_Suit</li>
      <li>MyMod_Helmet</li>
    </apparel>
  </HDS_DiveGearSetDef>
</Defs>
```

A set is always applied whole - that is what listing the pieces together means. Protection comes from
the pieces' own `equippedStatOffsets` and `ApparelSetBonusExtension`, exactly as it does when a
colonist crafts and wears them; the set def only says which pieces belong together.

`fullProtection` is checked, not trusted. At startup the def adds up its pieces and, if
they do not reach 1.0 oxygen and 1.0 pressure, reports a config error naming the actual numbers.
Only full-protection sets are ever handed to a pawn, so a kit that quietly falls short would
otherwise mean a suffocating raider and no clue why.

A pawn that already counts as protected - an aquatic race, a gene, your own sealed gear - is skipped
entirely, so shipping a set is optional if your faction already dresses for it.

### Let your own incident fire underwater

Underwater maps are player homes, so every `Map_PlayerHome` incident can target them. Incidents in
the `ThreatBig`, `ThreatSmall`, `Misc` and `OrbitalVisitor` categories are suppressed there unless
whitelisted:

```xml
<Defs>
  <HDS_AllowedIncidentsDef>
    <defName>MyMod_UnderwaterIncidents</defName>
    <allowedIncidents>
      <li>MyMod_SubmarineAssault</li>
    </allowedIncidents>
  </HDS_AllowedIncidentsDef>
</Defs>
```

Entries are plain defNames compared as strings, so a typo is ignored without any log line - check
yours against the actual `IncidentDef`.

**Why strings and not a typed `List<IncidentDef>`?** Because a typed field makes RimWorld resolve
the reference while defs load, and an entry naming a def nobody has installed then becomes a red
cross-reference error that breaks the whole list. Whitelisting content from a mod your player may or
may not be running is the normal case here, so an unmatched entry has to be a no-op instead. That is
the trade: you can safely name any def from any mod, and in exchange nothing warns you about a typo.
Every HDS whitelist and content table works this way.

An entry can also be written in long form, to gate it by depth or to lift a biome restriction:

```xml
<li>
  <incident>ResourcePodCrash</incident>
  <maxDepthMeters>600</maxDepthMeters>      <!-- never fires deeper than this; omit for no limit -->
  <chanceAtZeroDepth>1.0</chanceAtZeroDepth>
  <chanceAtMaxDepth>0.25</chanceAtMaxDepth> <!-- linear falloff between the two -->
  <liftBiomeRestriction>true</liftBiomeRestriction>
</li>
```

The five zones sit at 100 / 600 / 2500 / 5000 / 8000 m, so `600` means Sunlight and Twilight yes,
Midnight and below never. The chance is rolled per eligibility check, so it scales how often the
incident is picked rather than switching it off at a hard edge.

`liftBiomeRestriction` appends every HDS underwater biome to that `IncidentDef`'s own
`allowedBiomes` at startup. Needed for vanilla incidents that restrict themselves to a biome list -
`BioluminescentSpores` is Glowforest-only, `HerdMigration` is tundra/desert-only - because vanilla
rejects them on the biome check before HDS ever sees them, so whitelisting alone does nothing. The
incident's behaviour on land is untouched: the list only grows by biomes that were never in it.

Which categories are gated is itself XML, through `filteredCategories` on the same def. Every loaded
def's list is unioned, so another mod can widen the gate but never quietly punch a category out of
it. Categories nobody lists stay vanilla: `FactionArrival` (traders, visitors, travellers),
`GiveQuest`, `Special`, `ShipChunkDrop`, `DeepDrillInfestation`, `AllyAssistance` and the diseases
need no entry here.

### Keeping a quest off the ocean floor

`GiveQuest` incidents target the **world**, not a map, so nothing above can gate them - the quest
picks a player home map on its own afterwards. If that map is on the sea floor and the quest walks
its pawns in on foot, vanilla logs `could not find a legal arrival mode, current method: EdgeWalkIn`
and nobody arrives. The gate for this is vanilla's own, on the `QuestScriptDef`:

```xml
<Operation Class="PatchOperationAdd" MayRequire="horizons.deepsea">
  <xpath>Defs/QuestScriptDef[defName="MyMod_BeggarsAtTheGate"]</xpath>
  <value>
    <layerBlacklist>
      <li>HDS_Layer_Ocean</li>
    </layerBlacklist>
  </value>
</Operation>
```

It is checked before the quest is ever offered. HDS ships this for `Beggars`; see
`DLC/Ideology/Patches/HDS_QuestLayerBlacklist.xml`. Anything unlisted is caught at the last moment by
`Patch_QuestPawnsArriveUnderwater`, which ends the quest quietly instead of letting it error and
logs which quest it was - if that line names yours, it belongs in the blacklist above. Quests that
bring their pawns in by drop pod, shuttle or site are never touched.

`OrbitalVisitor` **is** gated, and with nothing whitelisted in it that means blocked outright: an
orbital trade ship cannot hail a colony under three kilometres of water, and `OrbitalTraderArrival`
additionally carries `canOccurOnAllPlanetLayers=true`, so without the gate it would fire down here
exactly as often as on the surface. Underwater trade is meant to get its own route instead. If you
ship a deliberately underwater-capable orbital visitor, whitelist it by defName like any other
incident.

`HDS_AllowedRaidIncidentsDef` has been removed. It only ever gated `ThreatBig`, which left the whole
environmental set open, and everything it did is covered by `HDS_AllowedIncidentsDef` above. A mod
still shipping one has to rename the def type; the `allowedIncidents` list inside it is unchanged.

What HDS itself allows today: its own eleven event incidents, plus `HDS_UnderwaterRaid`,
`Infestation`, `MechCluster` (Royalty), `ManhunterPack`, `AnimalInsanityMass`, `AnimalInsanitySingle`,
`ShortCircuit`, `PsychicDrone`, `PsychicSoothe`, `RansomDemand`, `SelfTame`, `CropBlight`, `GillRot`
(Odyssey), `BioluminescentSpores` (Odyssey) and `HerdMigration`, and with a
600 m depth gate `ResourcePodCrash`, `RefugeePodCrash`, `DefoliatorShipPartCrash` and
`PsychicEmanatorShipPartCrash`. The weather set (`ColdSnap`, `HeatWave`, `Flashstorm`,
`ToxicFallout`, `VolcanicWinter`, the Odyssey lava/flood events), everything that walks or sprouts in
from dry land, and the whole Anomaly set stay blocked - the reasoning per entry is in
`Defs/Whitelists/HDS_Whitelist_Incidents.xml`.

An incident that arrives as a skyfaller needs its skyfaller whitelisted too, or the letter fires and
nothing lands. `DropPodIncoming` and `CrashedShipPartIncoming` are on the list for exactly that
reason.

### Let a world condition through underwater

`Eclipse`, `SolarFlare` and `Aurora` target `World`, not a map: the condition is registered on the
world's condition manager and every map inherits it through the parent chain, so the incident
whitelist above never sees a map to reject them on. They are stopped one layer down:

```xml
<Defs>
  <HDS_AllowedGameConditionsDef>
    <defName>MyMod_AllowedUnderwater</defName>
    <allowedWorldConditions>
      <li>MyMod_SkyCondition</li>
    </allowedWorldConditions>
  </HDS_AllowedGameConditionsDef>
</Defs>
```

**This is an allow list**, matching every other HDS gate; it replaced a former
`HDS_BlockedGameConditionsDef` blocklist, which is gone. A world-scoped condition nobody listed stays
out, rather than reaching the sea floor because it was added after HDS last looked. The shipped list
is **empty**, so all three vanilla sky conditions are blocked by default.

The usual objection to whitelisting conditions is that HDS's own darkness, depth and current effects
are `GameCondition`s too, and a whitelist that forgot one would break the map's lighting instead of
merely dropping an event. The **scope** closes that hole without a list to maintain: only conditions
that a `World`-target incident can create are judged at all, and that set is computed from the def
database at startup - every `IncidentDef` whose `targetTags` contain `World` and which names a
`gameCondition`. HDS's own conditions are applied per map by its own code and never come from a World
incident, so they are outside the scope by construction and can never be filtered out. In the base
game plus every DLC the scope is exactly those three.

That also means listing a condition here only does something if some World-targeted incident creates
it. Anything arriving through a normal map incident is already governed by the incident whitelist. The
surface colony is unaffected either way - the condition still runs up there, it just stops applying to
maps HDS considers underwater.

The two animal incidents are safe underwater because they can only use animals that belong there.
`AnimalInsanityMass` maddens animals already on the map. `ManhunterPack` picks its species from the
map biome's animal list, and HDS writes every registered aquatic animal into `BiomeDef.wildAnimals`
at startup - so **any animal you register through [section 6](#6-animals-registering-spawns) can
show up as a manhunter pack.** If you do not want that, set `canArriveManhunter false` on your
`PawnKindDef`; HDS honours vanilla's own eligibility rules here.

### Let your own skyfaller arrive underwater

All skyfallers are blocked underwater except `DropPodIncoming`, which is always allowed as a
hardcoded baseline:

```xml
<Defs>
  <HDS_SkyfallerWhitelistDef>
    <defName>MyMod_AllowedSkyfallers</defName>
    <allowedSkyfallers>
      <li>MyMod_TorpedoIncoming</li>
    </allowedSkyfallers>
  </HDS_SkyfallerWhitelistDef>
</Defs>
```

---

## 15. Events, conditions and moods

An HDS ambient event is two defs: an `HDS_UnderwaterEventDef` holding the tuning, and a normal
`IncidentDef` that links to it through `HDS_EventLinkExtension` and uses one of the HDS incident
workers.

```xml
<Defs>
  <HDS_UnderwaterEventDef>
    <defName>MyMod_Event_PlanktonSurge</defName>
    <category>ambient</category>
    <mapGlowOffset>0.10</mapGlowOffset>
    <thought>MyMod_Thought_PlanktonSurge</thought>
    <deepSeaOnly>false</deepSeaOnly>
    <minDepthMeters>0</minDepthMeters>
    <negativeChance>0.25</negativeChance>
    <negativeThought>MyMod_Thought_PlanktonSurge_Choking</negativeThought>
    <negativeLetterLabel>Choking bloom</negativeLetterLabel>
    <negativeLetterText>The bloom is so dense it clogs intakes and visors.</negativeLetterText>
    <negativeLetterDef>NegativeEvent</negativeLetterDef>
  </HDS_UnderwaterEventDef>

  <IncidentDef>
    <defName>MyMod_Incident_PlanktonSurge</defName>
    <label>plankton surge</label>
    <category>Misc</category>
    <baseChance>0.8</baseChance>
    <targetTags><li>Map_PlayerHome</li></targetTags>
    <workerClass>horizons.deepsea.Core.Events.IncidentWorker_UnderwaterMood</workerClass>
    <letterLabel>Plankton surge</letterLabel>
    <letterText>A dense cloud of plankton drifts across the seabed.</letterText>
    <letterDef>PositiveEvent</letterDef>
    <modExtensions>
      <li Class="horizons.deepsea.Core.Events.HDS_EventLinkExtension">
        <eventDef>MyMod_Event_PlanktonSurge</eventDef>
      </li>
    </modExtensions>
  </IncidentDef>
</Defs>
```

| `HDS_UnderwaterEventDef` field | Meaning |
|---|---|
| `category` | Free-form grouping string. |
| `mapGlowOffset` | Lighting offset applied while the event runs. |
| `thought` | ThoughtDef given on the positive outcome. |
| `deepSeaOnly` | Restrict to deep maps. |
| `minDepthMeters` | Minimum map depth before the event may fire. |
| `negativeChance` | Chance the event rolls its negative variant instead. |
| `negativeThought`, `negativeLetterLabel`, `negativeLetterText`, `negativeLetterDef` | The negative variant's payload. |

### Available incident workers

| Worker class (namespace `horizons.deepsea.Core.Events`) | Use for |
|---|---|
| `IncidentWorker_UnderwaterMood` | Pure mood or letter events. |
| `IncidentWorker_UnderwaterCondition` | Events that start a `GameCondition` (needs `<gameCondition>` and `<durationDays>` on the IncidentDef). |
| `IncidentWorker_UnderwaterSpawn` | Events that spawn pawns. Pair with `HDS_SpawnEventExtension`. |
| `IncidentWorker_MineralUpwelling` | Scatters resources. Pair with `HDS_ResourceEventExtension`. |
| `IncidentWorker_AncientWreckDebris` | Scatters wreck debris. |
| `IncidentWorker_GiantShadowPassing` | The passing-shadow set piece. |

`HDS_SpawnEventExtension` fields: `pawnKindDefs`, `minCount` (3), `maxCount` (8), `manhunter`,
`useBiomePredators`, `useBiomeSchoolingFish`, `allowEmptyPool`. The two `useBiome...` flags draw
from the pools built by your `predator` / `schooling` animal registrations in
[section 6](#6-animals-registering-spawns), so you get event participation for free.

`HDS_ResourceEventExtension` fields: `thingDefs`, `minCount` (2), `maxCount` (5), `minStack` (10),
`maxStack` (40).

---

## 16. Sprite atlases

`HDS_AtlasDef` slices one texture into named entries with per-direction rectangles, so an animated
creature needs one file instead of a dozen.

```xml
<Defs>
  <HDS_AtlasDef>
    <defName>MyMod_Atlas_Fish</defName>
    <texPath>MyMod/Things/FishAtlas</texPath>
    <entries>
      <li>
        <name>lanternfish</name>
        <south><x>0</x><y>0</y><w>64</w><h>64</h></south>
        <north><x>64</x><y>0</y><w>64</w><h>64</h></north>
        <east><x>128</x><y>0</y><w>64</w><h>64</h></east>
        <!-- west is mirrored from east when omitted -->
        <dead><x>192</x><y>0</y><w>64</w><h>64</h></dead>
      </li>
    </entries>
  </HDS_AtlasDef>
</Defs>
```

Reference it from a ThingDef via `<graphicClass>horizons.deepsea.Core.Rendering.Graphic_AtlasMulti</graphicClass>`
(or `Graphic_AtlasSingle` for a non-rotating sprite). Rectangles are in pixels, origin at the
texture's bottom-left.

---

## 17. Angled hull walls

Opt any wall ThingDef (one with `holdsRoof = true`) into automatic corner-fill rendering. Where two
compatible walls meet at a right angle, a right-triangle mesh fills the inside corner, giving a
bevelled submarine-hull look with no extra buildings.

```xml
<ThingDef ParentName="BuildingBase">
  <defName>MyMod_HullWall</defName>
  <modExtensions>
    <li Class="horizons.deepsea.Core.ModExtensions.AngledWallHullExtension">
      <cornerTexPath>MyMod/Buildings/Hull/HullPlate_Corner</cornerTexPath>
      <cornerCompatibilityTag>MyModHull</cornerCompatibilityTag>
      <!-- <color>(0.9, 0.9, 1.0, 1.0)</color> -->
    </li>
  </modExtensions>
</ThingDef>
```

| Field | Default | Meaning |
|---|---|---|
| `cornerTexPath` | *(empty)* | Texture path relative to your `Textures` folder, no extension. Same sprite for all four orientations. |
| `cornerAtlasDefName` | *(empty)* | `HDS_AtlasDef` to take corner sprites from. Overrides `cornerTexPath`. |
| `cornerAtlasEntry` | `default` | Entry name inside that atlas. |
| `cornerNWFace` / `cornerNEFace` / `cornerSWFace` / `cornerSEFace` | `nw` / `ne` / `sw` / `se` | Face names inside the atlas entry. |
| `cornerCompatibilityTag` | *(empty)* | Two different wall defs sharing a tag also share corner fills. Leave empty to require an exact same-def match. |
| `color` | white | Tint as `(r, g, b, a)`. |

No transparency is needed in the texture: the mesh itself is the triangle.

---

## 18. Map sizes

Generated map sizes come from a single `HDS_MapSizeConfigDef` with defName `HDS_MapSizeConfig`. To
retune them, patch the shipped def rather than declaring a second one, since only that defName is
read:

```xml
<Operation Class="PatchOperationReplace" MayRequire="horizons.deepsea">
  <xpath>Defs/HDS_MapSizeConfigDef[defName="HDS_MapSizeConfig"]/depthSizeHadal</xpath>
  <value><depthSizeHadal>100</depthSizeHadal></value>
</Operation>
```

Field groups: water-body thresholds (`tinyBodyThreshold` ... `largeBodyThreshold`), the matching
`mapSizeTiny` ... `mapSizeHuge`, surface category defaults (`defaultRiverWidth`,
`defaultRiverLength`, `defaultLakeSize`, `defaultOceanSize`) and per-zone
`depthSize*`. Read
`Mod/HorizonsDeepsea/Defs/Configuration/HDS_MapSizeConfig.xml` for the shipped values.

---

## Things you can do with no HDS API at all

Several integration points need no extension and no HDS def.

**Per-zone rock and ore generation** follows a naming convention. HDS dispatches to
`HDS_GenStep_Rocks_<Zone>` and `HDS_GenStep_Ores_<Zone>`, where `<Zone>` is the zone name with the
`HDS_Underwater_` prefix stripped: `Sunlight`, `Twilight`, `Midnight`, `Abyssal`, `Hadal`. Patching
those GenStepDefs changes seabed geology directly, and a modded sub-variant biome resolves to its
equivalent zone before the lookup, so it inherits the same steps.

**Adding an HDS extension to a def you do not own** is a plain patch. Use
`PatchOperationAddModExtension` when the target has no `<modExtensions>` node, otherwise
`PatchOperationAdd` on `.../modExtensions`. Gate the operation with `MayRequire` for the *other*
mod, and with `MayRequire="horizons.deepsea"` if the patch should also vanish when HDS is absent.
`Mod/HorizonsDeepsea/Patches/HDS_VacsuitOxygen.xml` is a two-operation example you can copy.

**Conditional list entries** work at two levels. The vanilla `MayRequire="Author.Mod"` attribute on
any `<li>` removes the node at load time. Several HDS entry types additionally accept a
`<mayRequire>` child element, which skips the entry at runtime instead. Both are safe.

**Making HDS content buildable in your own architect tabs, changing recipes, retuning stats,
translating labels** are all ordinary RimWorld patching against the shipped defs under
`Mod/HorizonsDeepsea/Defs/`.

---

## Troubleshooting

**"X is not a Def type or could not be found"**
You used a Def root node HDS does not know. Check the spelling against
[the quick reference](#quick-reference); the two most common slips are `HDS_AllowedWeaponsDef`
(correct: `HDS_BasicAllowedWeaponsDef`) and `HDS_DeepLandmarkConfigDef` (does not exist, see
[section 9](#9-map-landmarks)). Anything using the old `HRZDEEPSEA_` prefix is from a pre-release
version and will not load; the prefix is `HDS_` everywhere now.

**My extension is ignored**
Check the `Class` attribute is the fully qualified name including the namespace. Most extensions are
in `horizons.deepsea.Core.ModExtensions`; the event ones are in `horizons.deepsea.Core.Events`.
A typo there fails silently in RimWorld.

**My animal spawns but dies immediately**
It is registered but not survivable. Either the entry has `<aquatic>false</aquatic>`, or the race's
`HDS_PressureResistance` leaves it taking hazard damage at that depth. Registration decides *where*
it spawns, the two stats decide whether it survives there. See
[section 4](#4-races-and-animals-naturally-aquatic).

**My animal never spawns**
It survives but is not registered. Stats on the race def register nothing; you
need [section 6](#6-animals-registering-spawns).

**My terrain never appears**
Three usual causes. The entry declares a band the map's fertility never reaches, so check that
`minFertility`/`maxFertility` actually overlap what the zone uses - the noise clusters hard around
0.5, so a band starting at 0.9 gets almost nothing. Or the terrain is a water terrain, which HDS
skips on principle and says so in the dev log. Or your biome ships its own `terrainsByFertility`,
which makes HDS treat that as the authority and ignore the registered list. See
[section 7](#7-plants-rocks-terrain-and-ores).

**My terrain appears as speckle instead of patches**
`terrainVarietyFrequency` on the content def is too high. Lower it - `0.015` gives very large,
uniform stretches, `0.04` gives small blotches.

**My gear does not protect deep enough**
Protection is a fraction of a depth-scaled hazard, not a depth rating. 0.5 protection halves the
severity gain at every depth. Also check the apparel is not at 0 hit points, which zeroes its
contribution.

**My biome behaves like the Sunlight zone**
It has no `BiomeUnderwaterExtension`, so it fell back to the default. See
[section 11](#11-custom-biomes-map-side-and-world-side).

---

*Issues*
Please report to https://github.com/Klon501/BETA_HorizonsDeepsea/issues
