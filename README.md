# EveSharper roadmap

EveSharper is a legally built, clean-room emulator, written in C#, that is compatible with the
EVE Online game client (build 3724492). It is not an EVE Online server. It ships no CCP code
or game files, and it is not affiliated with or endorsed by CCP hf. EVE Online and all
related marks are the property of CCP hf.

This page shows where the project stands, what is being built now and what comes next.

Join the community on [Discord](https://discord.gg/5q5NjWvBpe).

## How we check our work

Every feature is checked against the real client before we call it done. Four tools do that:

- **Harness:** runs scripted journeys (log in, undock, warp, dock and so on) against a test
  instance of the emulator with a virtual clock, so every run is repeatable.
- **Client oracle:** an offline checker that confirms every message the emulator sends
  follows the protocol the game client expects.
- **Gridcheck:** drives pilots through scripted actions and records what they observe on grid,
  either headless or through the real client.
- **Native client acceptance:** the final check, playing the feature in the real 3724492
  client.

## At a glance

```mermaid
flowchart LR
    A["Foundation<br/>protocol, chat, login,<br/>station, undock, warp, dock"]:::done
    B["Now<br/>Destiny + Dogma"]:::now
    C["Next<br/>PostgreSQL<br/>durable saves"]:::next
    D["Then<br/>full character login"]:::next
    E["Core systems<br/>inventory, skills,<br/>NPCs and combat"]:::later
    X["Open platform<br/>mods, bots,<br/>Web Companion"]:::ext
    F["Scale<br/>scene actors,<br/>stress target"]:::later
    G["Economy and<br/>territory"]:::later
    H["PvE content<br/>and events"]:::later
    I["Wishlist"]:::later
    A --> B --> C --> D --> E --> F --> G --> H --> I
    D --> X
    X -. "works with every<br/>later system" .-> F
    classDef done fill:#2e7d32,color:#fff,stroke:#1b5e20
    classDef now fill:#f9a825,color:#000,stroke:#f57f17
    classDef next fill:#1565c0,color:#fff,stroke:#0d47a1
    classDef ext fill:#6a1b9a,color:#fff,stroke:#4a148c
    classDef later fill:#eceff1,color:#000,stroke:#90a4ae
```

| Stage | Focus | State |
| --- | --- | --- |
| Foundation | Protocol, chat, login, station entry, undock, warp, gate jump, dock | Done |
| Now | Destiny (space simulation) and Dogma (attributes and modules) | In progress |
| Next | PostgreSQL durable game store | Up next |
| Then | Full character login and activation | Planned |
| Core systems | Inventory, ship and fitting; skills; NPCs, combat and crimewatch | Planned |
| Open platform | Mod layer, bots, Web Companion, Gridcheck MCP | Planned (Gridcheck MCP started) |
| Scale | Scene actors on a worker pool, per-system time dilation, stress target | Planned |
| Economy and territory | Mining, industry, market, planets, corporations, structures, sovereignty, wars | Planned |
| PvE content and events | Missions, exploration, wormholes, Abyssal, events, rewards | Planned |
| Wishlist | Native load harness with a web interface | Planned |

## Where the project is

The native 3724492 client logs in, enters a station, undocks, flies, warps, jumps gates and
docks again against EveSharper, with chat working. Each step is checked with the harness,
the client oracle, Gridcheck and the real client.

| Area | State |
| --- | --- |
| Protocol (marshal, Macho packets, sessions, bound objects) | Working; accepted by the client oracle |
| Store and static data | Working in disposable fixture mode |
| Login, accounts and users | Station entry, logoff and re-entry work in the real client |
| Characters | Design settled; logging in to an NPC station works |
| Chat (XMPP with TLS, Local, Corporation, private channels) | Working; accepted by the client oracle |
| Docked startup (skills, notifications, standings, corporation, security, journal, ship appearance, map) | Working; accepted by the client oracle or the real client |
| First undock and station round trip | Verified in the real client |
| Disposable Destiny world (warps, gate transfer, docking, fitted-item custody, seed reset) | Verified in the real client |
| Fleets (membership, invitations, warp consent, fleet warp) | Core working; administration still to come |

Today every emulator process starts from a versioned set of synthetic fixtures and resets on
restart. That is deliberate: it keeps test runs repeatable while the durable store is built.

## What is being worked on

### Destiny

Destiny is the space simulation. The ballpark, which each solar system owns, runs movement
on the retail tick. It covers:

- Subwarp orders, follow, orbit and align.
- Solo warp and gate jumps.
- Micro Jump Drives and Micro Jump Field Generators.
- Tractor beams and cargo containers.
- Warp scrambling and warp disruption.
- Capital movement modes: Siege, Bastion, Triage and Industrial Cores.
- Fighters, missiles and deployables.

Most open items already work and pass the virtual clock and Gridcheck, and are in final
verification. Examples are NPC warp-in placement, fleet warp formations, target locks across
a ballpark replacement and force-field targeting boundaries.

### Dogma

Dogma is EVE's attribute and effect system. EveSharper is building one evaluator that fitting
previews, docked fitting and live space all share. It is delivered in slices:

| Slice | Delivers |
| --- | --- |
| 0. Contracts and baseline | Wire, storage and lifetime contracts; current cost profile; reference cases from the SDE |
| 1. Shared numeric core | Full rebuild for hull, skills, fitted and online effects, charges and stacking |
| 2. Docked fitting and preview | Docked reads through the core, fitting commands, saved fits, isolated previews |
| 3. Live scene cutover | Scene-owned evaluation; prime, module getters, targeting and Destiny projections move to it |
| 4. External effects | Command bursts, remote assistance, EWAR, system effects, drones, fighters, structures |
| 5. Stress and completion | Arithmetic census, load journey, removal of the old calculators |

Drone, fighter and mining module work is already moving through the live paths.

### Self-contained tooling

Alongside gameplay work, everything needed to build, run and test EveSharper is moving into
the project's own tools.

## What is next

### 1. PostgreSQL durable game store

This gives EveSharper save state that survives restarts and crashes. It uses PostgreSQL,
Npgsql and code-first Entity Framework Core migrations that EveSharper owns.

The first migration covers what login and the station journey need: accounts, characters,
item custody roots and their subtrees, and activation jobs. To pass, it must prove:

- Undock, gate transfer and dock with durable custody.
- Rejection of stale writes by custody version.
- Recovery from process loss before commit, and after commit but before delivery.
- Indexed owner and location reads.
- Backup and restore.
- Independent scenes committing at once, and contention on shared rows.
- The stress workload with durable settings, on Windows and in Docker.

The schema then grows with each system. Fixtures stay for repeatable test runs.

### 2. Full character login

With durable saves in place, login becomes a complete flow instead of a fixture pilot:

- Account login, character selection and character creation, all saved.
- Character activation: load the pilot's working set and current ship, and load hangars when
  they are needed.
- Login in space as well as docked, including logoff and reconnect timing.
- Crash and restart journeys that were waiting on the durable store.
- Wallet display and other remaining login gaps.

### 3. Next core systems

These follow character login. The order may shift as dependencies become clear.

| System | Scope |
| --- | --- |
| Inventory, ship and fitting | Station hangars, item moves and stacking, containers, ship boarding and assembly, fitting persistence through the Dogma core, repair |
| Skills and training | A running skill queue, skill point accrual, injectors and extractors, clones and implants |
| NPCs, combat and crimewatch | NPC behaviour, weapons and damage, drones and fighters, killmails, insurance, bounties, crimewatch flags |

### 4. Open platform: mods, bots and the Web Companion

EveSharper is built to be extended. Mods, bots and alternate clients are planned as
supported features, not workarounds, and they work with every system that comes after them.

```mermaid
flowchart LR
    subgraph Clients["Ways to play"]
        EC["EVE client"]
        WC["Web Companion<br/>browser client,<br/>one tab per pilot"]
    end
    subgraph Automation["Automation"]
        BB["Bot Builder<br/>block-built bots,<br/>shared as JSON"]
        GM["Gridcheck MCP<br/>scripted actions for<br/>tools and agents"]
    end
    subgraph Server["EveSharper: the single authority"]
        Calls["Game service calls<br/>validated the same way<br/>for every client"]
        Mods["Mod layer<br/>extension points<br/>in the emulator"]
        Rules["Game rules<br/>Destiny, Dogma,<br/>inventory, combat"]
    end
    BB --> WC
    EC --> Calls
    WC --> Calls
    GM --> Calls
    Calls --> Rules
    Mods --> Rules
    classDef ext fill:#6a1b9a,color:#fff,stroke:#4a148c
    class WC,BB,GM,Mods ext
```

- **Web Companion:** a no-graphics client
  that runs in a web page. It shows the game as lists, panels and a HUD, and sends the same
  service calls the EVE client sends. Each browser tab is one pilot, so you can fly several
  characters from one browser without extra client copies or a GPU.
- **Bots:** the Web Companion's Bot Builder assembles a bot from ready-made blocks, such as
  undock, mine at a belt, deliver ore or run a mission. Watches like "shield below 50%:
  repair" keep it safe. A bot exports as a small JSON file you can share. Bots run in the
  browser, so closing the tab stops the bot.
- **Mod layer:** extension points in the emulator let mods add or change game behaviour
  without forking EveSharper.
- **Gridcheck MCP:** exposes Gridcheck's scripted actions and observations over MCP, so
  tools and AI agents can drive pilots and read what they see. Work on this has started.
- **One authority:** every action from a bot, a browser tab or an agent goes through the
  same checks in the emulator as the EVE client. Bots and alternate clients can do only what a
  player could.

## Later phases

### Scale: scene actors and the stress target

Each solar system gets its own executor on a bounded worker pool. Time dilation runs per
system, as it does on retail. The target is hundreds of pilots or NPCs in one system while
other systems stay at full speed.

### Economy and territory

In roughly this order:

1. Character, clones and station services in full
2. Mining, moon mining and reprocessing
3. Industry, blueprints and facilities
4. Market, trade and contracts
5. Planetary interaction
6. Corporations, alliances, roles, wallets, offices
7. Upwell structures
8. Sovereignty and ESS
9. Starbases
10. Wars

### PvE content and events

Agents and missions, dungeons and sites, exploration and hacking, wormholes, Abyssal,
incursions, faction warfare and other events, SKINR, the New Eden Store, rewards and
achievements.

### Wishlist

A native load harness: many headless pilots connect over real TCP from a separate process,
and a web interface lets you watch and direct the run.

## How the architecture fits together

```mermaid
flowchart TB
    Client["EVE client 3724492"]
    WebC["Web Companion<br/>browser client and bots"]:::ext
    Mods["Mod layer<br/>extension points"]:::ext
    subgraph Edge
        Gateway["Gateway<br/>proxy, gRPC gateway,<br/>CDN, images, local CA"]
        Chat["Chat<br/>XMPP with TLS"]
        Protocol["Protocol<br/>marshal, Macho packets"]
    end
    Services["Services<br/>Macho RPC handlers,<br/>sessions, notifications"]
    Simulation["Simulation<br/>scenes, Destiny,<br/>in-space Dogma, combat"]
    Authorities["Domain authorities<br/>accounts, characters,<br/>inventory, skills, ..."]
    Store["Store<br/>PostgreSQL, EF Core,<br/>durable jobs"]
    Data["Data<br/>static game data"]
    Client --> Gateway & Chat & Protocol
    WebC --> Gateway & Protocol
    Mods -.-> Services & Simulation & Authorities
    Protocol --> Services
    Chat --> Services
    Gateway --> Services
    Services --> Simulation & Authorities
    Simulation -- "typed messages" --> Authorities
    Authorities --> Store
    Simulation --> Data
    Authorities --> Data
    classDef ext fill:#6a1b9a,color:#fff,stroke:#4a148c
```

The main rules:

- **Project references are the architecture.** Each project may reference only what its
  boundary table allows. The build fails otherwise.
- **One owner per piece of state.** Each solar system scene owns everything in space in it.
  Domain authorities own station-side state such as hangars, wallets and skills. Nothing
  else writes that state; other owners send messages.
- **Ownership follows location.** A ship in space belongs to its scene; a docked ship belongs
  to Inventory. Docking, undocking, jumping and dying hand custody over in one transaction
  with a version check. A crash never leaves an item with two owners or with none.
- **One transaction per command.** An acknowledged change survives a crash. Work that spans
  owners uses durable jobs with explicit recovery.
- **Write less.** Ships save on events and on a slow sweep, not on a timer per entity. Scene
  writes are batched per tick.
- **Extensible by design.** Mods plug into defined extension points. Bots and alternate
  clients use the same service calls as the EVE client and pass the same checks.
- **Repeatable testing.** A virtual clock, seeded random streams and single-stepped ticks
  drive the harness journeys.
- **Proof against the real client.** We prove features with the harness, the client oracle,
  Gridcheck and the real client instead of unit tests.
