<p align="center">
  <img src="https://raw.githubusercontent.com/helix-bedrock/brand/main/helix-wordmark-light.svg#gh-light-mode-only" alt="Helix" width="420">
  <img src="https://raw.githubusercontent.com/helix-bedrock/brand/main/helix-wordmark-dark.svg#gh-dark-mode-only" alt="Helix" width="420">
</p>

<p align="center"><b>A source-available Minecraft: Bedrock Edition server engine, written in Go.</b><br>
BDS, but better: the same mechanics, with access to everything from the lowest level to the highest.</p>

<p align="center"><a href="https://discord.gg/Fbmc69Gqr7"><img src="https://img.shields.io/discord/1568071670097518763?label=discord&logo=discord&logoColor=white&color=5865F2" alt="Discord"></a></p>

No Bedrock server software matches the official Bedrock Dedicated Server (BDS) one-to-one yet.
Helix aims to be the first, and to run any kind of server.

- **Running a survival SMP?** Turn on vanilla: world generation, mobs, villages, redstone, the
  Nether and the End, all working exactly as in BDS.
- **Building Skyblock or minigames?** Turn vanilla off, keep the fast core, and write your own
  rules.

Every mechanic is BDS's by default and can be replaced. Every feature is a module on the same API
plugins use, and even the engine's fundamentals can be replaced.

> **Status: building** (as of 2026-12-02). Live progress, by feature: [helixbedrock.com/progress](https://helixbedrock.com/progress/).
> Follow along in [Discussions](https://github.com/orgs/helix-bedrock/discussions) or chat with us on [Discord](https://discord.gg/Fbmc69Gqr7).

Helix is **in early development and not ready for real servers yet**. The road to a stable release:

1. ✅ Engine core: networking, world storage, regions, terrain (done, Oct to Nov 2026).
2. 🟡 Every vanilla mechanic, one-to-one with BDS (in progress, aiming for summer 2027).
3. ⬜ Plugin API and custom content (2027 to 2028).
4. ⬜ Testing on real servers, then a stable release (around 2028).

Our **main focus right now** is adding every entity in the game and a fully working entity AI
system, checked against BDS one mob at a time.

### What works

- Joining (NetherNet, Xbox Live login, encryption, resource packs), vanilla terrain, the Nether and
  the End, light, weather, and regions ticking on many cores.
- Worlds in Helix's own format; BDS worlds are converted on start and exported back.
- Players: movement, health, hunger, combat, shields, totems, elytra, portals, beds.
- Inventory and every common container and work block: chests, furnaces, hoppers, crafting,
  smithing, enchanting, anvils.
- Redstone, pistons, observers, TNT, rails and minecarts.
- Farming and plants, falling blocks, fire, fishing, bundles, fireworks, goat horns.
- Mobs spawn (with the `mob-spawning` setting on), fight back, wear equipment and drop loot.

### Built, being tested in game

- Potions, tipped arrows, status effects, brewing, crossbows, tridents, the mace, spears, wind charges.
- Breeding, taming, riding, leads, mob spawners, spawn eggs, name tags, mobs saved with the world.
- Villages, villagers, trading and curing zombie villagers; structure mobs and structure loot.
- Bees and beehives, parrots, camels, golem building.
- Armour stands, candles, cakes, campfires, barrels, stonecutters, maps, beacons, cauldrons, sculk
  sensors.

### Still to build

- Raids and patrols; the Ender Dragon and the Wither; conduits; most vanilla commands, forms and UI.
- Load testing at 400 players.
- The plugin API.
- These lists only cover what we know about: there are surely mechanics we have not found yet that still need to be added.

We are **actively looking for contributors**. If you know Go or Minecraft's mechanics, there is plenty to add: start with
[your first contribution](https://github.com/helix-bedrock/.github/blob/main/FIRST_CONTRIBUTION.md).

### Repositories

| Repo | What it is |
|---|---|
| [helix](https://github.com/helix-bedrock/helix) | The server engine |
| [protocol](https://github.com/helix-bedrock/protocol) | Packets, NBT, login and connections |
| [raknet](https://github.com/helix-bedrock/raknet), [nethernet](https://github.com/helix-bedrock/nethernet) | The two network transports, with full low-level access |
| [world](https://github.com/helix-bedrock/world) | Helix's own world format, and BDS worlds read and written |
| [worldgen](https://github.com/helix-bedrock/worldgen) | Vanilla world generation, one-to-one with BDS |
| [entity](https://github.com/helix-bedrock/entity) | Mob AI and pathfinding, one-to-one with BDS |
| [redstone](https://github.com/helix-bedrock/redstone) | Redstone circuits, one-to-one with BDS |
| [helix-data](https://github.com/helix-bedrock/helix-data) | Game data from Mojang's files and the scripts that build it |
| [multiversion](https://github.com/helix-bedrock/multiversion) | Support for older Minecraft versions |

### Principles

- **Vanilla one-to-one:** behaviour matches BDS exactly, checked against the official server.
- **Rich API:** everything is reachable and replaceable, from packets and chunks to gameplay.
- **Fast on every core:** regions tick in parallel, and you choose how many cores Helix uses.
- **Stable:** Go, no panics, and a strict no-allocation rule on hot paths.
- **Data-driven:** game content loads from Mojang's own data files.
- **Open:** free for noncommercial use (sell your plugins, never Helix), game behaviour re-engineered from BDS, AI-assisted contributions welcome under our
  [AI policy](https://github.com/helix-bedrock/.github/blob/main/AI_POLICY.md).

### Get involved

- [Join the Discord](https://discord.gg/Fbmc69Gqr7): chat, get help, report bugs and see live progress
- [Your first contribution, step by step](https://github.com/helix-bedrock/.github/blob/main/FIRST_CONTRIBUTION.md)
- [Contributing guide](https://github.com/helix-bedrock/.github/blob/main/CONTRIBUTING.md)
- [API design status](https://github.com/helix-bedrock/.github/blob/main/API_DESIGN.md)
- [Code of conduct](https://github.com/helix-bedrock/.github/blob/main/CODE_OF_CONDUCT.md)
