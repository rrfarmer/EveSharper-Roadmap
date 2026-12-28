# EveSharper roadmap

EveSharper is an emulator, written in C#, that is compatible with the
EVE Online game client (build 3724492). It is not an EVE Online server. It ships no CCP code
or game files, and it is not affiliated with or endorsed by CCP hf. EVE Online and all
related marks are the property of CCP hf.

This page shows where the project stands, what is being built now and what comes next.

Join the community on [Discord](https://discord.gg/5q5NjWvBpe).

## How we check our work

Every feature is checked against the real client before we call it verified. Four tools do that:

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
    D["Destiny, Dogma<br/>and the combat core"]:::done
    E["Architecture"]:::done
    F["Core systems<br/>nearly all built,<br/>checks running"]:::now
    G["Economy and territory<br/>nearly all built,<br/>checks running"]:::now
    H["PvE content and events<br/>rewards and travel built,<br/>combat content on hold"]:::later
    I["Wishlist"]:::later
    A --> B --> C --> D --> E --> F --> G --> H --> I
    classDef done fill:#2e7d32,color:#fff,stroke:#1b5e20
    classDef now fill:#f9a825,color:#000,stroke:#f57f17
    classDef later fill:#eceff1,color:#000,stroke:#90a4ae
```

| Stage | Focus | State |
| --- | --- | --- |
| Foundation | Protocol, chat, login, station entry, undock, warp, gate jump, dock | Done |
| Durable game store | PostgreSQL | Done |
| Character login | Account roster, character creation, docked entry, relog and restart | Done |
| Destiny, Dogma and the combat core | Space simulation, modules in space, NPC combat, crimewatch, mining cycles, fleets | Done |
| Architecture | Clear ownership of game state, crash safety, many players at once | Done |
| Core systems | Characters, skills, inventory, ships, stations, combat, crimewatch, NPCs | Nearly all built; [checks running](#progress) |
| Economy and territory | Mining, industry, market, planets, corporations, structures, sovereignty, wars | Nearly all built; [checks running](#progress) |
| PvE content and events | Missions, exploration, wormholes, Abyssal, events, rewards | Rewards, seasons, the store, wormhole travel and courier missions are built. Combat content is on hold. |
| Player portal | Blazor account pages for game logins and passwords, with Razor Pages for sign-in, registration and sign-out | Implemented. Browser acceptance pending. |
| In-game operator tools | Give items, blueprints or ISK, set skills, fit and copy ships, teleport, spawn ships, structures and NPCs | Built |
| Public gateway | Signed login, subscriptions, account and character reads | Verified in the real client |
| Wishlist | Load harness, mods and bots | Wishlist |

## Progress

<!-- feature-totals:start -->
| Area | Features | Verified | Built | Partly built | On hold | Not started |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Foundation | 28 | 11 | 17 | 0 | 0 | 0 |
| Core systems | 136 | 13 | 105 | 15 | 2 | 1 |
| Economy and territory | 44 | 1 | 38 | 5 | 0 | 0 |
| PvE content and events | 36 | 1 | 12 | 14 | 9 | 0 |
| **Total** | **244** | **26** | **172** | **34** | **11** | **1** |
<!-- feature-totals:end -->

- **Verified:** the acceptance checks passed, including those in the real client.
- **Built:** the code is in place and some checks are still to run, often in the real client.
- **Partly built:** some of it works. [What is left](#what-is-left) lists the rest.
- **On hold:** waiting until work on PvE content resumes.
- **Not started:** no code yet.

## What is left

These features are partly built. "On hold" means the missing part is PvE content.

<!-- feature-left:start -->
| ID | Feature | What is left |
| --- | --- | --- |
| CMB-09 | Remote assistance | Repairing faction warfare facilities, which waits on FW-02. |
| NPC-01 | NPC spawning | Gate patrols, reinforcements and NPCs in combat sites, on hold. Belt pirates and mining field guards work. |
| EXP-01 | Dungeons | Room messages and triggers, combat sites, rewards, site expiry, and gates that need a key or skill. On hold. |
| FW-03 | Warzone control | Capturing systems, which waits on FW-02. Hubs, donations and upgrades are built. |
| FW-05 | Pirate insurgencies | The campaigns, their sites and payouts. On hold. |
| NPC-05 | Ambient NPCs | Convoys and response fleets, on hold. |
| NPC-02 | NPC behaviour | Scripted encounters and special NPC roles, on hold. Belt pirates fight, repair and use electronic warfare. |
| LAW-03 | CONCORD response | Different response rules for sites and insurgency systems, which wait on EXP-01 and FW-05. |
| LAW-04 | Faction police | The police ships that warn and chase pilots. On hold. |
| LAW-08 | Customs inspection | The customs official who scans, seizes and fines. On hold. The cargo warning before undock is built. |
| NPC-03 | Faction behaviours | Retaliation, phases and other behaviour special to a faction. On hold. |
| CMB-12 | Interdiction | Interdiction rules that change with an insurgency, which wait on FW-05. |
| SPC-12 | Shipcasters | Deathless routes, which wait on FW-05. Starter and faction shipcasters are built. |
| STN-01 | Station services and info | Office rent, docking cost and ship volume limits per station, which the public data does not give. The Academy stations wait on the new player experience. |
| SOV-02 | Hub upgrades | Hacking a sovereignty hub, which waits on EXP-05. |
| CRP-09 | Corporation projects | Projects for NPC kills and faction warfare complexes. They wait on PvE content and FW-02. |
| SOV-06 | Encounter surveillance system | The site in space: linking, keys and theft. On hold. |
| SOV-07 | Mercenary dens | Den operations and their sites. On hold. |
| STR-05 | Vulnerability and reinforcement | Hacking a structure to read its schedule, which waits on EXP-05. |
| STR-10 | Directory and guests | Hacking a structure to read its schedule, which waits on EXP-05. |
| AGT-01 | Agent conversations | Career agents, storylines, and talking to agents remotely or in space. On hold. |
| AGT-02 | Mission offers | Offers other than ordinary courier missions, and missions shared with a fleet. On hold. |
| AGT-03 | Mission content | Combat, mining and trade missions. On hold. Courier missions are built. |
| AGT-04 | Mission rewards | Fleet shares, career rewards and storyline rewards. On hold. |
| AGT-06 | Research and locator agents | Research missions, on hold, and the daily limits, which need research. |
| AGT-07 | New player experience | The tutorial, career agent missions and the Academy. On hold. |
| EVT-07 | Freelance projects | Jobs for NPC kills and faction warfare complexes. They wait on PvE content and FW-02. |
| EXP-02 | Anomalies and signatures | Combat sites, on hold. How many sites appear and how fast they return needs research. |
| AGT-09 | Agency | The pages for content that is on hold. |
| EXP-03 | Probe scanning | Exact scan strength and timing, which need research. |
| EXP-07 | Wormholes | Exact odds for exits and discovery, which need research. Drifter and Pochven encounters are on hold. |
| EXP-08 | Wormhole space | Sleeper combat sites, on hold. System effects, delayed Local, and Sleepers at ore and gas fields work. |
| EXP-11 | PvP filaments | The arenas, queue and matches. Only the window is built. |
| FW-04 | Militia ranks and rewards | Rewards for objectives, which wait on FW-02 and FW-05. Ranks and kill rewards are built. |
<!-- feature-left:end -->

## Feature build order

Every numbered feature, in build order. A feature comes after the features it needs.
[Progress](#progress) explains each status, which is updated as work lands.

<!-- feature-queue:start -->
| # | ID | Feature | Group | Status | Needs |
| --- | --- | --- | --- | --- | --- |
| 1 | FND-01 | Marshal and Macho transport | Foundation | built |  |
| 2 | FND-02 | Sessions and bound objects | Foundation | verified | FND-01 |
| 3 | FND-03 | RPC errors | Foundation | verified | FND-01 |
| 4 | FND-04 | Notification routing | Foundation | verified | FND-02 |
| 5 | FND-05 | HTTP proxy, CDN and images | Foundation | built |  |
| 6 | FND-06 | Public gateway | Foundation | verified | FND-05 |
| 7 | ACC-01 | Login and handshake | Foundation | built | FND-02, FND-06 |
| 8 | ACC-02 | Account roster | Foundation | verified | ACC-01 |
| 9 | ACC-04 | Account settings | Foundation | verified | ACC-01 |
| 10 | CHR-01 | Character creation | Foundation | verified | ACC-02 |
| 11 | CHR-02 | Character selection and docked entry | Foundation | built | CHR-01 |
| 12 | CHR-13 | Personal wallet | Foundation | verified | CHR-01 |
| 13 | COM-01 | Chat channels | Foundation | built | ACC-01, FND-06 |
| 14 | FND-07 | Game store and static data | Foundation | built |  |
| 15 | FND-08 | Owners, queues and transactions | Foundation | built | FND-07 |
| 16 | ACC-05 | Account registration and passwords | Foundation | built | FND-07, FND-08, ACC-01, ACC-02 |
| 17 | FND-09 | Time and durable jobs | Foundation | verified | FND-08 |
| 18 | ACC-03 | Clone state and licenses | Foundation | verified | ACC-01, FND-06, FND-09 |
| 19 | CHR-14 | Character deletion and biomass | Foundation | built | CHR-01, CHR-02, CHR-13, FND-09 |
| 20 | FND-10 | Client telemetry stubs | Foundation | built | FND-02 |
| 21 | FND-11 | Localization and word filter | Foundation | built | FND-02 |
| 22 | GM-01 | Slash command framework | Foundation | built | COM-01 |
| 23 | SHP-02 | Dogma evaluator | Foundation | built | FND-07 |
| 24 | CLN-03 | Implants | Foundation | built | CHR-01, SHP-02 |
| 25 | SKL-01 | Skill queue editing | Foundation | built | CHR-01 |
| 26 | SKL-02 | Training and skill points | Foundation | built | SKL-01, CLN-03 |
| 27 | SKL-07 | Multi-character training | Foundation | built | SKL-02, ACC-03 |
| 28 | ACC-06 | Character transfer | Foundation | verified | ACC-05, ACC-02, CHR-14, GM-01, SKL-02, SKL-07 |
| 29 | CHR-04 | Portraits | Core systems | built | CHR-01, FND-05 |
| 30 | CHR-05 | Appearance resculpt | Core systems | built | CHR-01 |
| 31 | CHR-06 | Attributes and remaps | Core systems | verified | CHR-01 |
| 32 | CHR-08 | Standings | Core systems | built | CHR-01 |
| 33 | CHR-11 | Character titles | Core systems | built | CHR-01, FND-06 |
| 34 | CLN-01 | Medical clone and home station | Core systems | built | CHR-02 |
| 35 | CLN-02 | Jump clones | Core systems | built | CLN-01, CLN-03 |
| 36 | CLN-04 | Boosters | Core systems | built | CLN-03 |
| 37 | COM-02 | Chat moderation | Core systems | built | COM-01, FND-11 |
| 38 | COM-03 | Mail | Core systems | built | CHR-01, FND-11 |
| 39 | COM-04 | Mailing lists | Core systems | built | COM-03, FND-11, FND-04 |
| 40 | COM-05 | Player notifications | Core systems | verified | FND-04 |
| 41 | CHR-09 | Contacts | Core systems | verified | CHR-01, COM-05 |
| 42 | CHR-12 | Online status | Core systems | verified | CHR-02, CHR-09, FND-06 |
| 43 | CRP-01 | Corporation founding and info | Core systems | built | CHR-13 |
| 44 | CRP-02 | Membership and recruitment | Core systems | built | CRP-01 |
| 45 | CRP-03 | Roles and titles | Core systems | built | CRP-02 |
| 46 | CRP-04 | Corporation wallets | Core systems | built | CRP-03 |
| 47 | CHR-10 | Medals and decorations | Core systems | built | CHR-01, CRP-01, CRP-03, CRP-04 |
| 48 | CRP-07 | Shares and votes | Core systems | built | CRP-04 |
| 49 | CRP-10 | Alliances | Core systems | built | CRP-03 |
| 50 | COM-06 | Calendar | Core systems | built | CHR-01, COM-03, CRP-10, FND-04 |
| 51 | CRP-11 | Access groups | Core systems | built | CRP-01 |
| 52 | CRP-12 | Corporation standings and contacts | Core systems | built | CRP-03, CHR-09 |
| 53 | FLT-01 | Fleet membership | Core systems | built | CHR-02 |
| 54 | FLT-03 | Fleet finder | Core systems | built | FLT-01 |
| 55 | FLT-04 | Fleet administration | Core systems | built | FLT-01 |
| 56 | FW-01 | Enlistment | Core systems | built | CHR-08, CRP-10, CRP-12 |
| 57 | CHR-03 | Character sheet and info | Core systems | built | CHR-01, CRP-02, FW-01 |
| 58 | GM-02 | Petitions and reports | Core systems | built | CHR-01 |
| 59 | GM-04 | Debug and QA services | Core systems | built | FND-02 |
| 60 | INV-01 | Item moves and stacks | Core systems | built | FND-07 |
| 61 | CRP-05 | Corporation hangars | Core systems | built | CRP-03, INV-01 |
| 62 | IND-01 | Blueprints | Core systems | built | INV-01 |
| 63 | INV-02 | Containers | Core systems | built | INV-01 |
| 64 | INV-03 | Repackaging | Core systems | built | INV-01, INV-02 |
| 65 | INV-05 | Item locking | Core systems | built | INV-01, CRP-05, CRP-07 |
| 66 | INV-06 | Mutated items | Core systems | built | INV-01, SHP-02 |
| 67 | INV-07 | Trashing items | Core systems | built | INV-01, INV-02, INV-05 |
| 68 | MOD-01 | Server modding API | Core systems | not started | FND-07, FND-08, FND-09 |
| 69 | NAV-01 | Star map data | Core systems | built | FND-07 |
| 70 | NAV-03 | Map statistics | Core systems | built | NAV-01 |
| 71 | NAV-06 | Overview presets | Core systems | built | CHR-01 |
| 72 | NAV-07 | Search | Core systems | built | FND-07 |
| 73 | RWD-06 | Loyalty points and LP stores | Core systems | built | CHR-13, INV-01 |
| 74 | SHP-01 | Active ship and boarding | Core systems | built | INV-01 |
| 75 | CLN-05 | Capsule death and clone wake-up | Core systems | built | CLN-01, CLN-03, CLN-04, SHP-01, CLN-02 |
| 76 | SHP-03 | Docked fitting | Core systems | built | SHP-01, SHP-02 |
| 77 | SHP-04 | Saved fittings | Core systems | built | SHP-03, CRP-03, CRP-10 |
| 78 | SHP-05 | Module grouping | Core systems | built | SHP-03 |
| 79 | SHP-10 | Repair | Core systems | verified | SHP-01, CHR-13 |
| 80 | SHP-13 | Ship SKINs | Core systems | built | SHP-01, FND-06 |
| 81 | SHP-14 | SKINR | Core systems | built | SHP-13, FND-09, FND-06 |
| 82 | SKL-03 | Skill books | Core systems | built | SKL-01, CHR-13 |
| 83 | SKL-04 | Alpha training cap | Core systems | built | SKL-02, ACC-03 |
| 84 | SKL-05 | Free skill points | Core systems | built | SKL-01, SKL-02, SKL-04 |
| 85 | SKL-06 | Skill injectors and extractors | Core systems | built | SKL-02, SKL-04 |
| 86 | SKL-08 | Expert systems | Core systems | built | SKL-02, SKL-04, FND-09 |
| 87 | SKL-09 | Skill plans and certificates | Core systems | built | SKL-01, FND-06 |
| 88 | SKL-10 | Skill history | Core systems | verified | SKL-02 |
| 89 | SPC-01 | Scenes and the ballpark | Core systems | built | FND-08, FND-09 |
| 90 | CMB-01 | Targeting | Core systems | verified | SPC-01, SHP-02 |
| 91 | CMB-07 | Electronic warfare | Core systems | verified | CMB-01 |
| 92 | CMB-08 | Capacitor warfare | Core systems | built | CMB-01 |
| 93 | CMB-09 | Remote assistance | Core systems | partly built | CMB-01 |
| 94 | NAV-04 | Personal bookmarks | Core systems | built | SPC-01 |
| 95 | NAV-05 | Shared bookmark folders | Core systems | built | NAV-04, CRP-11 |
| 96 | NPC-01 | NPC spawning | Core systems | partly built | SPC-01 |
| 97 | EXP-01 | Dungeons | Core systems | partly built | SPC-01, NPC-01 |
| 98 | FW-02 | Complexes and victory points | Core systems | on hold | FW-01, EXP-01, RWD-06 |
| 99 | FW-03 | Warzone control | Core systems | partly built | FW-01, FW-02, NAV-01, FND-06, RWD-06 |
| 100 | FW-05 | Pirate insurgencies | Core systems | partly built | FW-03, EXP-01, RWD-06 |
| 101 | GM-03 | Dungeon editor | Core systems | on hold | EXP-01 |
| 102 | NPC-05 | Ambient NPCs | Core systems | partly built | NPC-01 |
| 103 | POS-01 | Control towers | Core systems | built | SPC-01, CRP-01 |
| 104 | SHP-06 | Module activation and cycles | Core systems | built | SHP-03, SHP-05, SPC-01 |
| 105 | CMB-02 | Turrets | Core systems | verified | CMB-01, SHP-06 |
| 106 | CMB-03 | Missiles | Core systems | verified | CMB-01, SHP-06 |
| 107 | CMB-05 | Drones | Core systems | built | SHP-06, CMB-01 |
| 108 | CMB-10 | Command bursts | Core systems | built | SHP-06, FLT-01 |
| 109 | CMB-15 | Breacher pods | Core systems | built | CMB-03 |
| 110 | NPC-02 | NPC behaviour | Core systems | partly built | NPC-01, CMB-02 |
| 111 | CHR-07 | Security status | Core systems | built | CHR-01, NPC-02 |
| 112 | LAW-01 | Crimewatch flags and timers | Core systems | built | CMB-01, CHR-07 |
| 113 | LAW-02 | Limited engagements and duels | Core systems | built | LAW-01, CHR-09, FND-09 |
| 114 | LAW-03 | CONCORD response | Core systems | partly built | LAW-01, NPC-02 |
| 115 | LAW-04 | Faction police | Core systems | partly built | CHR-07, NPC-02 |
| 116 | LAW-08 | Customs inspection | Core systems | partly built | LAW-01, NPC-02, FND-04, CHR-08, CHR-13, INV-01, INV-02 |
| 117 | NPC-03 | Faction behaviours | Core systems | partly built | NPC-02, CHR-08 |
| 118 | SHP-07 | Overheating | Core systems | verified | SHP-06, SHP-02, SHP-10 |
| 119 | SHP-09 | Ship holds and transfers | Core systems | built | SHP-01, SPC-01, FLT-01, CRP-02 |
| 120 | SPC-02 | Undock and dock | Core systems | verified | SPC-01, SHP-01 |
| 121 | SPC-03 | Piloting | Core systems | built | SPC-01 |
| 122 | SPC-04 | Warp | Core systems | built | SPC-03 |
| 123 | CMB-12 | Interdiction | Core systems | partly built | SPC-04, FW-05 |
| 124 | CMB-14 | Siege, triage and bastion modes | Core systems | built | SHP-06, LAW-01, SPC-04 |
| 125 | FLT-02 | Fleet warp and broadcasts | Core systems | built | FLT-01, SPC-04 |
| 126 | SPC-05 | Stargate jumps | Core systems | built | SPC-04 |
| 127 | SPC-06 | Grids and visibility | Core systems | built | SPC-01 |
| 128 | CMB-13 | Cloaking | Core systems | verified | SPC-06 |
| 129 | SPC-07 | Time dilation | Core systems | built | SPC-01, FND-09 |
| 130 | SPC-08 | Celestials | Core systems | built | SPC-01 |
| 131 | SPC-09 | Capital jump drives | Core systems | built | SPC-05, CMB-01, FLT-01 |
| 132 | SPC-10 | Jettison, wrecks and salvage | Core systems | built | SPC-01, INV-01, LAW-01, INV-02, SHP-06, FLT-01, CRP-02, LAW-02, SHP-01 |
| 133 | CMB-04 | Damage and destruction | Core systems | built | CMB-02, CMB-03, SPC-10, SHP-09, CLN-05 |
| 134 | CMB-06 | Fighters | Core systems | built | CMB-05, CMB-04 |
| 135 | CMB-11 | Area weapons | Core systems | built | CMB-04, CMB-03, CMB-08, CMB-14 |
| 136 | LAW-05 | Killmails | Core systems | built | CMB-04, FND-04 |
| 137 | LAW-06 | Kill rights | Core systems | built | LAW-01, LAW-05, FND-04, CHR-13, COM-05 |
| 138 | LAW-07 | Player bounties | Core systems | built | LAW-05, CHR-13, FLT-01 |
| 139 | NPC-04 | NPC bounties | Core systems | built | NPC-02, CHR-13, LAW-05, CRP-04, FLT-01, FND-09 |
| 140 | SHP-15 | Ship kill counter | Core systems | built | SHP-01, INV-03, LAW-05 |
| 141 | SPC-11 | Deployables | Core systems | built | SPC-01, INV-02, SPC-09 |
| 142 | SPC-12 | Shipcasters | Core systems | partly built | SPC-05, SPC-08, FND-09, FW-01, FW-03, FW-05, RWD-06 |
| 143 | SPC-13 | Restricted stargates | Core systems | built | SPC-05 |
| 144 | STN-01 | Station services and info | Core systems | partly built | CHR-02 |
| 145 | STN-02 | Station guests | Core systems | built | STN-01 |
| 146 | STN-03 | Station taxes by standing | Core systems | built | STN-01, CHR-08 |
| 147 | MKT-01 | Market orders | Core systems | built | CHR-13, INV-01, STN-03 |
| 148 | MKT-02 | Market history and prices | Core systems | built | MKT-01 |
| 149 | INV-04 | Asset browser | Core systems | built | INV-01, MKT-02 |
| 150 | STR-01 | Deployment and anchoring | Core systems | built | SPC-01, CRP-01, CRP-03 |
| 151 | SOV-01 | Sovereignty hubs and claims | Core systems | built | STR-01, CRP-10, CRP-11, FND-06 |
| 152 | SOV-02 | Hub upgrades | Core systems | partly built | SOV-01, FND-06 |
| 153 | STR-02 | Docking and tethering | Core systems | built | STR-01, SPC-02, CRP-11 |
| 154 | GM-05 | Operator toolkit | Core systems | built | GM-01, INV-01, CHR-13, SKL-02, SPC-05, STR-02 |
| 155 | STR-03 | Service modules and fuel | Core systems | built | STR-01, SHP-03 |
| 156 | STR-04 | Access profiles and settings | Core systems | built | STR-02, STR-03, CRP-11 |
| 157 | IND-02 | Facilities and cost indices | Core systems | built | NAV-01, STR-03, MKT-02, STN-03, STR-04, IND-01, CRP-05, FND-09 |
| 158 | POS-02 | Starbase modules | Core systems | built | POS-01, IND-02, CMB-01, INV-01 |
| 159 | SHP-08 | Tactical modes | Core systems | built | SHP-01, SHP-02, SHP-06, STR-02, STR-04 |
| 160 | SHP-11 | Insurance | Core systems | built | SHP-01, CHR-13, INV-03, MKT-02, FND-09, LAW-03, CMB-04, CRP-04, CRP-05, STR-04 |
| 161 | SHP-12 | Self-destruct and eject | Core systems | built | SHP-01, FND-09, LAW-05, LAW-01, SHP-11, CLN-05, CMB-04 |
| 162 | SHP-16 | Fitting in space | Core systems | built | SHP-03, SHP-06, SHP-09, POS-02, SPC-11, LAW-01 |
| 163 | STR-08 | Jump bridges | Core systems | built | STR-03, SPC-05, STR-04, SOV-01, SOV-02 |
| 164 | NAV-02 | Route planning and autopilot | Core systems | built | NAV-01, SPC-05, NAV-03, SPC-04, SPC-13, STR-08 |
| 165 | CRP-06 | Offices | Economy and territory | built | CRP-05, FND-09 |
| 166 | CRP-08 | Bills | Economy and territory | built | CRP-04, FND-09 |
| 167 | CRP-09 | Corporation projects | Economy and territory | partly built | CRP-04, FND-06 |
| 168 | CRP-13 | Member tracking and audit | Economy and territory | built | CRP-03, LAW-05 |
| 169 | IND-03 | Manufacturing | Economy and territory | built | IND-01, IND-02, INV-01, FND-09, CRP-04, CRP-05, CHR-13, SKL-02, CLN-03, SHP-02, MKT-02 |
| 170 | IND-04 | Research and copying | Economy and territory | built | IND-03, IND-01, IND-02, INV-05 |
| 171 | IND-05 | Invention | Economy and territory | built | IND-04, IND-01, IND-02, IND-03 |
| 172 | IND-06 | Reactions | Economy and territory | built | IND-03, STR-03, IND-01, IND-02 |
| 173 | MIN-01 | Mining cycles | Economy and territory | verified | SHP-06, SPC-08, SHP-02, INV-01, CMB-10 |
| 174 | MIN-02 | Belts and ore sites | Economy and territory | built | SPC-08, MIN-01, SPC-04, NAV-01, FND-09, SPC-01 |
| 175 | MIN-04 | Survey scanning | Economy and territory | built | MIN-02, MIN-01, MKT-02 |
| 176 | MIN-06 | Compression | Economy and territory | built | MIN-01, FLT-01, CRP-05, STR-03, STR-04 |
| 177 | MIN-07 | Reprocessing | Economy and territory | built | INV-01, STN-03, MKT-02, CRP-05, STR-03, STR-04, SHP-02, SKL-02, CLN-03, CHR-08, CHR-13, FND-07, CRP-04 |
| 178 | MKT-03 | Direct trade | Economy and territory | built | INV-01, CHR-13 |
| 179 | MKT-04 | Item exchange contracts | Economy and territory | built | INV-05, CHR-13 |
| 180 | MKT-05 | Auction contracts | Economy and territory | built | MKT-04, FND-09 |
| 181 | MKT-06 | Courier contracts | Economy and territory | built | MKT-04 |
| 182 | MKT-07 | Market seeding | Economy and territory | built | MKT-01, MKT-02, FND-07, INV-01, IND-01 |
| 183 | PI-01 | Colonies | Economy and territory | built | SPC-08 |
| 184 | PI-02 | Resource scanning | Economy and territory | built | PI-01 |
| 185 | PI-03 | Extraction | Economy and territory | built | PI-02 |
| 186 | PI-04 | Production | Economy and territory | built | PI-01 |
| 187 | PI-05 | Launches, customs offices and skyhooks | Economy and territory | built | PI-01 |
| 188 | POS-03 | Starbase reinforcement | Economy and territory | built | POS-01, POS-02, CMB-04 |
| 189 | SOV-03 | Capture campaigns | Economy and territory | built | SOV-01, FND-09 |
| 190 | SOV-04 | Development indices | Economy and territory | built | SOV-01, NPC-04, MIN-01 |
| 191 | SOV-05 | Skyhooks and raids | Economy and territory | built | SOV-01, SOV-02, PI-05, FND-06, CRP-11, INV-01, CRP-04 |
| 192 | SOV-06 | Encounter surveillance system | Economy and territory | partly built | NPC-04, FND-09, EXP-01 |
| 193 | SOV-07 | Mercenary dens | Economy and territory | partly built | SOV-01, SOV-05, FND-06, ACC-03, SKL-02, EXP-01 |
| 194 | STR-05 | Vulnerability and reinforcement | Economy and territory | partly built | STR-01, STR-03, CMB-04, LAW-01 |
| 195 | STR-07 | Deliveries | Economy and territory | built | STR-03, LAW-01, INV-01, CRP-05, STR-02, COM-05 |
| 196 | STR-09 | Cyno beacons and jammers | Economy and territory | built | STR-03, SPC-09, STR-04, STR-01, SOV-02 |
| 197 | STR-10 | Directory and guests | Economy and territory | partly built | STR-02, STR-04, CRP-11, STR-03, STR-05, NAV-01 |
| 198 | STR-06 | Asset safety | Economy and territory | built | STR-05, FND-09, STR-02, STR-04, STR-10, INV-04, MKT-02, CHR-13, CHR-14 |
| 199 | IND-07 | Job management | Economy and territory | built | IND-03, FND-09, IND-04, IND-05, IND-06, STR-03, STR-06 |
| 200 | STR-11 | Structure paintwork | Economy and territory | built | STR-01, FND-06 |
| 201 | STR-12 | Structure combat | Economy and territory | built | STR-03, CMB-02, STR-04 |
| 202 | MIN-05 | Moon mining | Economy and territory | built | STR-01, MIN-01, STR-03, STR-04, COM-06, STR-12 |
| 203 | MIN-03 | Mining ledgers | Economy and territory | built | MIN-01, MIN-05, MKT-02, CRP-03 |
| 204 | MIN-08 | Moon resources and survey probes | Economy and territory | built | FND-07, FND-09, SPC-08, SHP-06, MIN-05 |
| 205 | WAR-01 | War declarations | Economy and territory | built | CRP-10, CRP-04, STR-05 |
| 206 | WAR-02 | Allies and mutual wars | Economy and territory | built | WAR-01 |
| 207 | WAR-03 | War negotiation and peace | Economy and territory | built | WAR-01 |
| 208 | WAR-04 | War reports | Economy and territory | built | WAR-01, LAW-05 |
| 209 | AGT-01 | Agent conversations | PvE content and events | partly built | CHR-08 |
| 210 | AGT-02 | Mission offers | PvE content and events | partly built | AGT-01, CHR-08 |
| 211 | AGT-03 | Mission content | PvE content and events | partly built | AGT-02, EXP-01 |
| 212 | AGT-04 | Mission rewards | PvE content and events | partly built | AGT-03, RWD-06 |
| 213 | AGT-05 | Storylines and epic arcs | PvE content and events | on hold | AGT-04, CHR-08 |
| 214 | AGT-06 | Research and locator agents | PvE content and events | partly built | AGT-01, ACC-03, CHR-08, CHR-13, INV-01, COM-03 |
| 215 | AGT-07 | New player experience | PvE content and events | partly built | AGT-03 |
| 216 | AGT-08 | Aura guidance and operations | PvE content and events | on hold | AGT-07, FND-06, EXP-01 |
| 217 | EVT-01 | Incursions | PvE content and events | on hold | EXP-01, NPC-03, RWD-06 |
| 218 | EVT-02 | World events and tales | PvE content and events | on hold | EXP-01 |
| 219 | EVT-03 | Homefront operations | PvE content and events | on hold | EXP-01 |
| 220 | EVT-04 | Resource wars | PvE content and events | on hold | EXP-01, RWD-06 |
| 221 | EVT-06 | HyperNet raffles | PvE content and events | built | INV-05, CHR-13 |
| 222 | EVT-07 | Freelance projects | PvE content and events | partly built | CRP-09, CRP-06, CRP-11, STR-04, SKL-02, INV-01, FND-06, COM-03 |
| 223 | EVT-09 | Tournaments | PvE content and events | built | SPC-01 |
| 224 | EXP-02 | Anomalies and signatures | PvE content and events | partly built | EXP-01, MIN-02, NAV-02 |
| 225 | AGT-09 | Agency | PvE content and events | partly built | AGT-01, EXP-02, EXP-01 |
| 226 | EXP-03 | Probe scanning | PvE content and events | partly built | EXP-02, SHP-06 |
| 227 | EXP-04 | Directional scanner | PvE content and events | built | SPC-06 |
| 228 | EXP-05 | Hacking | PvE content and events | on hold | EXP-02 |
| 229 | EXP-06 | Escalations | PvE content and events | on hold | EXP-01 |
| 230 | EXP-07 | Wormholes | PvE content and events | partly built | EXP-02, SPC-05 |
| 231 | EXP-08 | Wormhole space | PvE content and events | partly built | EXP-07, NPC-03 |
| 232 | EXP-09 | Filament travel | PvE content and events | built | SPC-05 |
| 233 | EXP-10 | Abyssal deadspace | PvE content and events | on hold | EXP-01, NPC-03 |
| 234 | EXP-11 | PvP filaments | PvE content and events | partly built | EXP-09 |
| 235 | FW-04 | Militia ranks and rewards | PvE content and events | partly built | FW-01, RWD-06, LAW-05, CHR-08, SHP-11, CRP-04 |
| 236 | RWD-05 | Reward delivery | PvE content and events | built | INV-01, ACC-03, CHR-13, SKL-07, RWD-06 |
| 237 | EVT-05 | Seasons and seasonal events | PvE content and events | built | RWD-05, ACC-03, MIN-01 |
| 238 | EVT-08 | Project Discovery | PvE content and events | built | RWD-05, ACC-03, CHR-13, SKL-02, SKL-07 |
| 239 | RWD-01 | Login campaigns | PvE content and events | built | RWD-05, ACC-03, ACC-01, FND-06 |
| 240 | RWD-02 | Daily goals and EverMarks | PvE content and events | built | RWD-05, RWD-06, FND-06, ACC-03, SPC-05 |
| 241 | RWD-03 | Achievements and milestones | PvE content and events | built | RWD-05, FND-06, CHR-11, ACC-03, NAV-04 |
| 242 | RWD-04 | Career program | PvE content and events | built | RWD-03, RWD-05 |
| 243 | RWD-07 | PLEX vault | PvE content and events | built | INV-01, FND-06 |
| 244 | RWD-08 | New Eden Store | PvE content and events | verified | RWD-07, RWD-05, FND-06, ACC-03 |
<!-- feature-queue:end -->

## How the architecture fits together

```mermaid
flowchart TB
    Client["EVE client 3724492"]
    Companion["Web Companion"]
    subgraph Edge
        Gateway["Gateway<br/>proxy, CDN, images"]
        Chat["Chat"]
        Protocol["Protocol"]
    end
    Services["Services<br/>game service calls"]
    Simulation["Simulation<br/>solar systems, Destiny,<br/>Dogma, combat"]
    Authorities["Domain authorities<br/>accounts, characters,<br/>inventory, skills, ..."]
    Store["Store<br/>PostgreSQL"]
    Data["Static game data"]
    Client --> Gateway & Chat & Protocol
    Companion --> Protocol
    Protocol --> Services
    Chat --> Services
    Gateway --> Services
    Services --> Simulation & Authorities
    Simulation --> Authorities
    Authorities --> Store
    Simulation --> Data
    Authorities --> Data
```
