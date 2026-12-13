# rp_anaxes_town

Hammer source for **rp_anaxes_town**, a Star Wars roleplay map for Garry's Mod: a clone
military base cut into a mountain on Anaxes, with a civilian town on the plain below it and a
criminal den running underneath.

This repository holds the `.vmf` source, not the compiled map. See
[Assets and licensing](#assets-and-licensing) before you clone — the textures and models the
map references are third-party and are deliberately **not** included here.

---

## What's in the map

**The base**, cut into the massif behind a walled courtyard and a main gate:

- Command centre behind two front-facing windows, with a holotable and window shutters
- Main hall, barracks and regimental wings, high command and chancellor offices
- Medbay with bacta tanks and isolation rooms
- Brig with forcefield cells, an interrogation suite and an observation room
- Hangar with separate inner and outer doors
- Simulation room with selectable snow, forest, desert and urban lighting
- Reactor hall: a generator core on a raised platform with four bridges running out to the
  surrounding walkway, a core control room, and a catwalk power switch

**Outside the walls:** a landing field, guard towers with teleport hatches, outposts, a Jedi
temple with council and holocron chambers, a crystal cave camp, and a desert bunker.

**The town:** houses, a cantina, a market hall and paved streets. A hidden lift behind the
cantina bar drops into a criminal den with a vault and an escape tunnel out to the cliffs.

## By the numbers

| | |
|---|---|
| Brush sides | 56,972 of the engine's 65,536 limit |
| Solids | 9,463 |
| Entities | 13,544 |
| Displacements | 1,402 (power 2-4) |
| AI nodes | 4,230 |
| Models referenced | 440 (321 custom, 119 stock) |
| Materials referenced | 475 (343 custom) |
| Compiled BSP | ~99 MB |

## Building

Compile with the Garry's Mod SDK tools (`vbsp`, `vvis`, `vrad`) against `garrysmod.fgd`.

The map will **not** compile usefully unless every referenced material and model resolves in
your `garrysmod` content path. `vbsp` reports missing materials as
`Failed to find material on disk` and carries on, so read the whole compile log rather than
trusting a successful exit.

### Content requirements

- Half-Life 2, Episode One and Episode Two, via Garry's Mod
- **Counter-Strike: Source.** 24 materials come from CS:S and CS:GO map folders (`de_train`,
  `de_dust`, `de_cache`, `de_chateau`, `de_prodigy`, `de_nuke`, `cs_assault`, `cs_havana`,
  `cs_italy`). These are not bundled with Garry's Mod. Mount CS:S, or pack them into the BSP
  and say so on the download page.
- The custom model and texture sets listed in `CREDITS`

### Packing for release

Content is not packed into the BSP by the compiler. A release build needs the custom
materials and models either packed in with VIDE or bspzip, or shipped loose in the addon
folder. Remember that every model drags in its own materials, named in the `.mdl` header
(`$cdmaterials` plus the texture names) and **not** listed anywhere in the `.vmf` — missing
those is the usual reason a published map is full of purple checkerboard.

## Known issues

- `nature/blendrockdirt008c_mod` is referenced by 110 faces of the lower ground plane around
  the desert bunker, and the texture is missing. A stand-in `.vmt` keeps it from
  checkerboarding.
- A handful of materials are referenced with odd paths (a leading slash, or folders named `0`
  and `6`). They resolve, but they are worth tidying.
- The AI nodegraph has 4,230 nodes against Valve's documented maximum of 1,500.
- `func_viscluster` is deprecated and still present in a few places.

## Assets and licensing

**The map source is in this repository. The assets it references are not.**

The textures and models belong to their original authors and are credited in `CREDITS`. They
are referenced by path, so cloning this repository does not redistribute any of them. If you
build on this map, credit those authors and get their permission before republishing their
work.

Treat the `.vmf` itself as covered by whatever licence is in `LICENSE`. If there is no
`LICENSE` file yet, assume all rights reserved and ask first.
