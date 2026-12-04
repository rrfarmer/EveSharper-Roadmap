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
    B["PostgreSQL<br/>durable game store"]:::done
    C["Character login<br/>roster, creation,<br/>docked entry"]:::done
    D["Now<br/>Destiny, Dogma<br/>and combat"]:::now
    E["Next<br/>characters, skills,<br/>inventory, ship, station"]:::next
    X["Open platform<br/>mods, bots,<br/>Web Companion"]:::ext
    F["Scale<br/>scene actors,<br/>stress target"]:::later
    G["Economy and<br/>territory"]:::later
    H["PvE content<br/>and events"]:::later
    I["Wishlist"]:::later
    A --> B --> C --> D --> E --> F --> G --> H --> I
    C --> X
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
| Durable game store | PostgreSQL with code-first EF Core migrations | Done |
| Character login | Account roster, character creation, docked entry, starter hull, relog and restart | Done; in-session wallet display still open |
| Now | Destiny (space simulation), Dogma (attributes and modules) and combat | In progress; most module families verified |
| Next | Characters, skills, inventory, ship and station in full | Up next |
| Open platform | Mod layer, bots, Web Companion, Gridcheck MCP | Planned (Gridcheck MCP started) |
| Scale | Scene actors on a worker pool, per-system time dilation, stress target | Planned; early load runs pass |
| Economy and territory | Mining, industry, market, planets, corporations, structures, sovereignty, wars | Mining and personal market orders started |
| PvE content and events | Missions, exploration, wormholes, Abyssal, events, rewards | Planned |
| Wishlist | Native load harness with a web interface | Planned |

## Where the project is

The native 3724492 client logs in, creates a character, enters a station, fits a ship,
undocks, flies, warps, jumps gates, fights and docks again against EveSharper, with chat
working. Pilots, ships, cargo and fittings are saved in PostgreSQL and survive a restart.
Each step is checked with the harness, the client oracle, Gridcheck and the real client.

| Area | State |
| --- | --- |
| Protocol (marshal, Macho packets, sessions, bound objects) | Working; accepted by the client oracle |
| Durable store and static data | PostgreSQL store reviewed: typed round trips, a two-process proof, and startup without loading whole tables |
| Login, accounts and users | Reviewed. Account roster, station entry, logoff and re-entry work in the real client; in-session wallet display is open |
| Characters | Character creation verified in the real client, including recovery from a crash mid-creation; remaining gates open |
| Station inventory and fitting | Hangar moves, fitting, saved fits, rigs, charges and subsystems persist through travel and restart |
| Chat (XMPP with TLS; Local, Corporation, Alliance, private and player channels) | Working; accepted by the client oracle and the real client. Slash commands still to come |
| Docked startup (skills, notifications, standings, corporation, security, journal, ship appearance, map) | Working; accepted by the client oracle or the real client |
| Space runtime and Destiny (undock, warp, gate transfer, docking, custody) | Verified in the real client |
| Modules in space | Propulsion and overheat, turrets, missiles, command bursts, cloaks, warp scramblers and disruptors, interdiction, probes, field generators, siege modes, smartbombs, repairs, tractor beams, salvagers and sensor arrays pass their checks |
| Crimewatch and CONCORD | Suspect and criminal flags, CONCORD response, hull loss with capsule, wreck and loot, all recovering from a crash |
| Mining | Fitted mining cycles, ore ledger and crystal wear verified at a native belt |
| Market | Personal market orders with escrow, matching, settlement, history and expiry |
| Fleets (membership, invitations, warp consent, fleet warp) | Core working; administration still to come |
| Gateway, proxy and image server | Working in every client run; formal acceptance still to come |

A disposable fixture mode stays alongside the durable store so test runs remain repeatable.

## What is being worked on

### Destiny

Destiny is the space simulation. The ballpark, which each solar system owns, runs movement
on the client's one-second Destiny tick. It covers:

- Subwarp orders, follow, orbit and align.
- Solo warp and gate jumps.
- Micro Jump Drives and Micro Jump Field Generators.
- Tractor beams and cargo containers.
- Warp scrambling and warp disruption.
- Capital movement modes: Siege, Bastion, Triage and Industrial Cores.
- Fighters, missiles and deployables.

The core engine is verified in the real client. The remaining items are follow-ups such as
collision details and wormhole traversal.

### Dogma

Dogma is EVE's attribute and effect system. EveSharper has one evaluator that fitting
previews, docked fitting and live space all share. It is delivered in slices:

| Slice | Delivers | State |
| --- | --- | --- |
| 0. Contracts and baseline | Wire, storage and lifetime contracts; current cost profile; reference cases from the SDE | Done |
| 1. Shared numeric core | Full rebuild for hull, skills, fitted and online effects, charges and stacking | Done |
| 2. Docked fitting and preview | Docked reads through the core, fitting commands, saved fits, isolated previews | Done |
| 3. Live scene cutover | Scene-owned evaluation; prime, module getters, targeting and Destiny projections move to it | Most module families moved |
| 4. External effects | Command bursts, remote assistance, EWAR, system effects, drones, fighters, structures | In progress |
| 5. Stress and completion | Arithmetic census, load journey, removal of the old calculators | Started: census and 256-pilot load runs pass |

### Combat

NPC combat, CONCORD, crimewatch, hull loss, wrecks and loot already run through the live
Dogma and custody paths. NPC behaviour, killmails, insurance and bounties are still to come.

### Self-contained tooling

Alongside gameplay work, everything needed to build, run and test EveSharper is moving into
the project's own tools.

## What is next

### 1. Characters, skills and the station

These finish the station side of the game:

- Characters: finish the remaining acceptance gates and the in-session wallet display.
- Skills and training: a running skill queue, skill point accrual, injectors and extractors,
  clones and implants.
- Inventory and ship in full: containers, ship boarding and assembly, repair.
- Station services, map, bookmarks, mail, notifications, calendar, overview and search.

### 2. NPCs and combat in full

NPC behaviour, weapons and damage for every module family, drones and fighters, killmails,
insurance and bounties.

### 3. Open platform: mods, bots and the Web Companion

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
system. Early load runs with 256 pilots already pass their time budgets. The target is
hundreds of pilots or NPCs in one system while other systems stay at full speed.

### Economy and territory

In roughly this order:

1. Mining, moon mining and reprocessing (fitted mining cycles already work)
2. Industry, blueprints and facilities
3. Market, trade and contracts (personal market orders already work)
4. Planetary interaction
5. Corporations, alliances, roles, wallets, offices
6. Upwell structures
7. Sovereignty and ESS
8. Starbases
9. Wars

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
