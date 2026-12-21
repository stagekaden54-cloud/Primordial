# Primordial

**Life Begins. Evolution Never Ends.**

Primordial is a planned open-world evolution and prehistoric survival simulation. Players choose a species and a compatible historical era, survive within a living ecosystem, and guide a lineage through generations of adaptation.

> **Project status:** Concept and design stage. This repository currently documents the vision and intended architecture. It does not yet contain a playable game or engine implementation.

## Vision

Primordial aims to combine species-specific survival, natural evolution and player-selected adaptations, genetics and generational progression, persistent ecosystems, massive procedural planetary worlds, multiplayer exploration, scalable high-fidelity graphics, and community modding.

The intended engine is proprietary and primarily developed in **C++ and Rust**, with additional languages used where appropriate.

## Core game loop

1. Choose **Play**, then select a species.
2. Select a historical era compatible with that species.
3. Enter the era's world and survive in its ecosystem.
4. Explore, find resources, interact with wildlife, and make discoveries.
5. Earn evolutionary progress and choose adaptations.
6. Reproduce and continue the lineage through future generations.
7. Develop social structures and technology where biology and intelligence make that plausible.

## Species, eras, and evolution

The selection menu is intended to show each species' habitat, diet, movement, intelligence, difficulty, and possible evolutionary branches. Example groups include prehistoric arthropods, dinosaurs, early humans, and aquatic species.

Each historical era has its own ecosystem and separate multiplayer server environment. Species must be compatible with the selected era.

Scientific information will distinguish between:
- **Real:** supported by scientific evidence.
- **Hypothetical:** plausible but not established.
- **Fictional:** deliberately invented for gameplay.

The overall approach is scientifically grounded while allowing clearly identified speculative species and evolutionary branches.

### Generational evolution and genetics

Evolution combines gameplay-earned progress with player-selected adaptations. An individual does not instantly transform into an unrelated species. When an individual dies, the player can continue through a descendant or next generation, inheriting some lineage traits.

The genetics model is planned to include inherited traits, genetic variation, dominant and recessive traits where appropriate, mutations that may be beneficial/neutral/disadvantageous, environmental selection, and trade-offs.

Individual creature progression and lineage progression are tracked separately. Literal memories are not genetically inherited; behavioral tendencies may be influenced by inheritance, experience, and social learning.

### Ecosystem simulation

The intended simulation includes wildlife populations, food webs, reproduction, migration, ecological relationships, resource availability, and environmental change. Species may have neutral, cooperative, fearful, competitive, predatory, or symbiotic relationships.

Environmental systems may include scientifically grounded weather, seasons, droughts, floods, wildfires, and volcanic activity. Historical extinction events will be distinguished from extinctions emerging dynamically in a simulated world.

## Worlds and environment

The long-term world-generation vision includes:
- Procedurally generated, planet-scale spherical worlds.
- Multiple continents, oceans, biomes, and climate regions.
- Continuous exploration with natural terrain and environmental obstacles rather than instant fast travel.
- Local gravity oriented toward the planet's surface.
- Regional weather, atmosphere, clouds, fog, and day/night cycles.
- Oceans with waves, currents, tides, depth, and marine ecosystems.
- Underground caves, caverns, tunnels, subterranean water, and specialized wildlife.
- Persistent world state, scheduled backups, and recoverable save points.

The simulation is intended to use different levels of detail: nearby creatures receive more detailed simulation, while distant populations can be updated less frequently or represented statistically.

## Gameplay systems

Planned features include first-person and third-person camera options; species-specific movement, survival needs, and interactions; a five-slot inventory HUD for applicable tools and items; crafting and technology progression where biologically and historically appropriate; intelligence progression that may unlock communication, toolmaking, tribes, or civilization for suitable species; natural resources and, for advanced societies, trade and settlement economies; cosmetic customization and inherited biological variation; and a discovery database or field encyclopedia.

Communication is planned to include text chat, optional proximity voice, and species-specific calls or signals. Survival interactions are intended to be species-specific, with stamina, defensive behavior, escape, and territory systems.

## Multiplayer and private servers

The multiplayer goal is cross-platform play where supported, with an option to disable cross-play or use platform-specific matchmaking. Separate historical eras remain separate world/server environments.

Private servers are planned to support:
- Persistent worlds and configurable access.
- Invitations and player management.
- Custom staff roles and granular permissions.
- Moderation tools, reports, warnings, and audit logs.
- Custom events with objectives, conditions, rewards, and schedules.
- Spectator mode with free cameras and creature tracking.
- Replay tools with timeline controls, camera movement, and cinematic playback.

Temporary replay buffers are intended to let players save notable moments manually. Recording and replay features must respect player privacy and server settings.

## Modding and creator ecosystem

### Distribution

The initial mod distribution target is **Steam Workshop for Windows and Linux**. The game is also intended to offer an in-game mod browser.

The longer-term concept is to let players on supported mobile and console versions browse compatible mod listings from the game's main menu and use approved mods on private servers. This cross-platform experience is subject to platform-holder approval, Steamworks/service terms, and technical validation; Steam Workshop access should not be assumed to work identically on every platform.

A C++-based game-side integration may communicate with the appropriate platform or backend interfaces to display mod listings, search results, metadata, and compatibility information. Platform-specific adapters will be required.

### Mod tools and APIs

The modding system is intended to provide both beginner-friendly and advanced APIs.

Potential creator languages include:
- **C++** for advanced native extensions, subject to strict isolation and review.
- **Rust** for performance-oriented extensions where supported.
- **Lua** for gameplay and behavior scripting.
- **Python** for development tools and asset pipelines.

Scripts should run in a permissioned sandbox with resource limits and controlled engine API access. Native code requires stronger isolation than ordinary scripts and must not be treated as safe merely because it is compiled.

Creator resources are planned to include written documentation and API references, video tutorials, downloadable example projects, official sample mods, and occasional free developer-created content packs.

Creators may choose whether to share their mod source code. Source availability, licensing, modification, and redistribution permissions must be clearly stated.

### Discovery, collections, and compatibility

The mod browser is intended to support:
- Search by name, creator, species, era, and category.
- Categories, popularity, trending, recent releases, and recommendations.
- Ratings and written reviews with moderation and reporting.
- Favorites and creator pages.
- Compatibility and version information.
- Shareable mod collections with dependency and conflict checks.

When a player joins a modded private server, the game should identify the server's required mod collection, check platform and game compatibility, find missing dependencies, and synchronize supported versions before allowing entry.

Server owners should be able to stage mod updates in the background and choose when the updated collection becomes active. Failed updates should be recoverable by restoring the previous known-good configuration.

### API lifecycle

The mod API is intended to be versioned and stable. Breaking changes should have advance warnings, deprecation periods, migration tools, and manual verification. Older supported API versions should remain usable during a defined compatibility period.

## Technology direction

The planned engine is proprietary. The language split is a design direction, not a finalized implementation decision.

| Area | Intended direction |
|---|---|
| Core engine, rendering, physics | Primarily C++ |
| Networking and selected security-sensitive services | Rust and/or C++ |
| World and ecosystem simulation | C++ and Rust |
| Mod scripting | Sandboxed scripting APIs, with controlled native extensions |
| Creator utilities and asset pipelines | Additional languages where useful |

The project may use appropriately licensed third-party libraries and tools. A proprietary engine does not require reinventing every supporting component. Dependencies must be reviewed for license compatibility, security, and platform support.

## Platforms

The current platform vision is Windows, Linux, macOS, PlayStation 5, Xbox Series X|S, and potentially iOS and Android.

Windows is the intended primary development and initial PC target. Other platforms depend on engineering capacity, hardware testing, store requirements, and platform-holder approvals.

## Performance goals

These are **aspirational targets**, not measured or guaranteed results. Actual performance will depend on hardware, world complexity, graphics settings, server conditions, and optimization.

| Platform / device class | Initial target |
|---|---:|
| High-end Windows and Linux PCs | 120 FPS target; higher refresh-rate options where practical |
| Mainstream Windows and Linux PCs | 60 FPS target |
| macOS | 60 FPS target |
| PlayStation 5 and Xbox Series X | 60 FPS target; 120 FPS mode where feasible |
| Xbox Series S | 60 FPS target; scalable settings, with 120 FPS investigated where feasible |
| Supported iPhone and Android devices | 60 FPS target on capable devices; lower-power fallback where necessary |

The game should offer an FPS cap appropriate to the display and device, including common options such as 30, 60, 90, 120, 144, 165, 240, and unlimited where supported. V-Sync, refresh-rate detection, dynamic resolution, and a performance-oriented preset are also planned.

Rendering and simulation should be decoupled. The renderer may target a high refresh rate while gameplay, AI, and networking use independently scheduled update rates. Distant entities should use reduced simulation detail to help maintain stable frame times.

## Development principles

1. Build and validate the engine in stages rather than attempting every large-world feature at once.
2. Establish profiling, automated tests, and performance budgets early.
3. Keep multiplayer gameplay authoritative on trusted servers where appropriate.
4. Treat mod content as untrusted input and validate packages, permissions, dependencies, and resource use.
5. Design platform-specific integrations behind clear interfaces.
6. Preserve scientific distinctions between evidence-based, hypothetical, and fictional content.
7. Prioritize stability, recoverable saves, and player privacy.

## Suggested development roadmap

1. **Specification:** finalize core requirements, constraints, and technical feasibility.
2. **Engine foundation:** windowing, input, asset pipeline, rendering baseline, profiling, and build system.
3. **Playable prototype:** one small environment, one or two species, movement, camera, and basic survival loop.
4. **Simulation prototype:** genetics, reproduction, a small ecosystem, and generational progression.
5. **World technology:** streaming terrain, procedural biomes, weather, and persistence.
6. **Multiplayer prototype:** authoritative server model, synchronization, private-server foundations, and moderation.
7. **Creator ecosystem:** stable mod API, sandbox, documentation, and initial Workshop integration.
8. **Platform expansion and optimization:** additional PC platforms, then console and mobile feasibility and certification work.

## Repository

This repository is the central place for Primordial's design documents, technical decisions, and (as development begins) source code.

Contributions, licensing, and public release policies will be defined before accepting external code or distributing builds.
