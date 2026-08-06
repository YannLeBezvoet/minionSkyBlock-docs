# Biome Stones

A Biome Stone is a rare, consumable item that changes the **biome of the 16×16 chunk you're standing in** to one specific biome (Desert, Jungle, Snowy Plains, and so on), out of all **55 overworld biomes**. There's no crafting recipe for them — they're a mob-kill drop only, and most of the 55 are locked behind a progression chain rather than available from day one.

This only relabels the biome — it doesn't change the terrain or place any new blocks. What it does affect is which mobs can spawn there and the foliage/water color, so it's still a real tool for shaping your island — making a chunk snow-free by setting it to Desert, for example, without touching a single block.

## Getting one

Biome Stones only drop from a mob **you personally kill** — fall damage, drowning, or another mob finishing it off doesn't count. The chance is deliberately low since these gate real progression:

| Looting level | Drop chance |
|---|---|
| None | 1% |
| Looting I | 1.5% |
| Looting II | 2% |
| Looting III | 2.5% |

!!! note "Which mob drops which stone?"
    Each mob can only ever drop the specific Biome Stone(s) it's tied to — see the tables below. Killing the same mob repeatedly is the only way to farm a given biome.

## Using a Biome Stone

**Hold right-click** to consume one. It sets the biome of the chunk you're standing in and shows a green confirmation message.

!!! warning "Island only"
    Biome Stones only work in the **overworld** (your island). Using one in the **[Mining dimension](mining-dimension.md)** just wastes it with no effect — that dimension is a fixed stone cave with a permanent ceiling, where biome barely matters. The item is consumed either way, so double-check where you are before eating one.

## Starting biomes

The mobs that already spawn on your island at night (Meadow biome) are your **tier-1** sources — no biome-changing required first, available from the moment you spawn:

| Mob | Biome Stone |
|---|---|
| Bat | Badlands |
| Creeper | Bamboo Jungle |
| Donkey | Beach |
| Enderman | Birch Forest |
| Glow Squid | Cherry Grove |
| Rabbit | Cold Ocean |
| Sheep | Dark Forest |
| Skeleton | Deep Cold Ocean |
| Slime | Deep Dark |
| Spider | Deep Frozen Ocean |
| Witch | Deep Lukewarm Ocean |
| Zombie | Deep Ocean |
| Zombie Villager | Desert |

## Going further

Every other biome (42 more, covering all 55 total) is unlocked the same way, but gated behind a mob that only spawns in a biome you've *already* changed a chunk to — for example, changing a chunk to **Desert** lets you find and kill a **Husk** there, which can drop a **Dripstone Caves** Biome Stone. That Dripstone Caves mob then unlocks something else in turn, and so on.

Solid arrows below are the mob's only possible drop. Dashed arrows mean the mob has **two** possible outcomes on a 50/50 roll (still the same drop chance overall — it just picks one of the two at random when it does drop).

```mermaid
flowchart LR
    meadow(["Meadow (START)"])

    meadow -->|"bat 1%"| badlands["Badlands"]
    meadow -->|"creeper 1%"| bamboo_jungle["Bamboo Jungle"]
    meadow -->|"donkey 1%"| beach["Beach"]
    meadow -->|"enderman 1%"| birch_forest["Birch Forest"]
    meadow -->|"glow_squid 1%"| cherry_grove["Cherry Grove"]
    meadow -->|"rabbit 1%"| cold_ocean["Cold Ocean"]
    meadow -->|"sheep 1%"| dark_forest["Dark Forest"]
    meadow -->|"skeleton 1%"| deep_cold_ocean["Deep Cold Ocean"]
    meadow -->|"slime 1%"| deep_dark["Deep Dark"]
    meadow -->|"spider 1%"| deep_frozen_ocean["Deep Frozen Ocean"]
    meadow -->|"witch 1%"| deep_lukewarm_ocean["Deep Lukewarm Ocean"]
    meadow -->|"zombie 1%"| deep_ocean["Deep Ocean"]
    meadow -->|"zombie_villager 1%"| desert["Desert"]
    desert -->|"husk 1%"| dripstone_caves["Dripstone Caves"]
    desert -->|"parched 1%"| eroded_badlands["Eroded Badlands"]
    deep_ocean -->|"dolphin 1%"| flower_forest["Flower Forest"]
    cherry_grove -->|"pig 1%"| forest["Forest"]
    deep_frozen_ocean -->|"salmon 1%"| frozen_ocean["Frozen Ocean"]
    deep_lukewarm_ocean -->|"pufferfish 1%"| frozen_peaks["Frozen Peaks"]
    deep_frozen_ocean -->|"polar_bear 1%"| frozen_river["Frozen River"]
    deep_lukewarm_ocean -->|"tropical_fish 1%"| grove["Grove"]
    bamboo_jungle -->|"parrot 1%"| ice_spikes["Ice Spikes"]
    mushroom_fields -->|"mooshroom 1%"| jagged_peaks["Jagged Peaks"]
    bamboo_jungle -->|"ocelot 1%"| jungle["Jungle"]
    deep_frozen_ocean -->|"drowned 1%"| lukewarm_ocean["Lukewarm Ocean"]
    desert -->|"camel 1%"| mushroom_fields["Mushroom Fields"]
    deep_ocean -->|"cod 1%"| ocean["Ocean"]
    forest -->|"wolf 1%"| old_growth_birch_forest["Old Growth Birch Forest"]
    birch_forest -->|"chicken 1%"| old_growth_pine_taiga["Old Growth Pine Taiga"]
    old_growth_pine_taiga -->|"fox 1%"| old_growth_spruce_taiga["Old Growth Spruce Taiga"]
    deep_frozen_ocean -->|"squid 1%"| river["River"]
    ice_spikes -->|"stray 1%"| snowy_beach["Snowy Beach"]
    windswept_gravelly_hills -->|"llama 1%"| snowy_slopes["Snowy Slopes"]
    bamboo_jungle -->|"panda 1%"| sparse_jungle["Sparse Jungle"]
    beach -->|"turtle 1%"| stony_shore["Stony Shore"]
    birch_forest -->|"cow 1%"| taiga["Taiga"]
    deep_frozen_ocean -->|"nautilus 1%"| warm_ocean["Warm Ocean"]
    frozen_peaks -->|"goat 1%"| windswept_gravelly_hills["Windswept Gravelly Hills"]
    badlands -->|"armadillo 1%"| wooded_badlands["Wooded Badlands"]

    beach -.->|"turtle 1% (alt)"| lush_caves["Lush Caves"]
    cherry_grove -.->|"pig 1% (alt)"| mangrove_swamp["Mangrove Swamp"]
    deep_frozen_ocean -.->|"drowned 1% (alt)"| pale_garden["Pale Garden"]
    deep_frozen_ocean -.->|"nautilus 1% (alt)"| plains["Plains"]
    deep_frozen_ocean -.->|"polar_bear 1% (alt)"| savanna["Savanna"]
    deep_frozen_ocean -.->|"salmon 1% (alt)"| savanna_plateau["Savanna Plateau"]
    deep_frozen_ocean -.->|"squid 1% (alt)"| snowy_plains["Snowy Plains"]
    desert -.->|"camel 1% (alt)"| snowy_taiga["Snowy Taiga"]
    desert -.->|"husk 1% (alt)"| stony_peaks["Stony Peaks"]
    desert -.->|"parched 1% (alt)"| sulfur_caves["Sulfur Caves"]
    deep_ocean -.->|"cod 1% (alt)"| sunflower_plains["Sunflower Plains"]
    deep_ocean -.->|"dolphin 1% (alt)"| swamp["Swamp"]
    birch_forest -.->|"chicken 1% (alt)"| windswept_forest["Windswept Forest"]
    birch_forest -.->|"cow 1% (alt)"| windswept_hills["Windswept Hills"]
    badlands -.->|"armadillo 1% (alt)"| windswept_savanna["Windswept Savanna"]
```

!!! tip "Dead ends are normal"
    A few biomes (**Deep Dark**, **Pale Garden**, **Snowy Beach**, **Stony Peaks**, **Stony Shore**) have no mobs of their own that drop a *new* Biome Stone — they're valid destinations but don't chain further. That's expected: not every biome needs to unlock something else, only the path to reach all 55 needs to exist.
