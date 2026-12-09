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
    D["Destiny, Dogma<br/>and the combat core"]:::done
    E["Architecture"]:::done
    F["Now, feature by feature<br/>foundation first,<br/>then core systems"]:::now
    G["Economy and<br/>territory"]:::later
    H["PvE content<br/>and events"]:::later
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
| Features, one at a time | Every feature in the build order below, foundation first | Now |
| Economy and territory | Mining, industry, market, planets, corporations, structures, sovereignty, wars | Planned; some pieces already work |
| PvE content and events | Missions, exploration, wormholes, Abyssal, events, rewards | Planned |
| Wishlist | Load harness, mods, bots and a browser client | Wishlist |

## Where the project is

The early phases and the architecture work are finished. The native 3724492 client logs in,
creates a character, enters a station, fits a ship, undocks, flies, warps, jumps gates, fights
and docks again against EveSharper, with chat working. Pilots, ships, cargo and fittings are
saved in PostgreSQL and survive a restart.

Work now goes one feature at a time. Each feature has its own spec sheet, and it is built and
proved against the real client. Much of the game already works in
part; the build order below shows the state of each feature.

## What is next

Features are built in the order of the table below, foundation first, then core systems,
economy and territory, and PvE content.

## Feature build order

Every feature, in the order it is being built: the features it needs come first, then
foundation, core systems, economy and territory, and PvE content. Status is updated as work lands.

<!-- feature-queue:start -->
| # | ID | Feature | Group | Status | Needs |
| --- | --- | --- | --- | --- | --- |
| 1 | FND-01 | Marshal and Macho transport | Foundation | built (proof to re-run) |  |
| 2 | FND-02 | Sessions and bound objects | Foundation | partly built | FND-01 |
| 3 | FND-03 | RPC errors | Foundation | partly built | FND-01 |
| 4 | FND-04 | Notification routing | Foundation | partly built | FND-02 |
| 5 | FND-05 | HTTP proxy, CDN and images | Foundation | built (proof to re-run) |  |
| 6 | FND-06 | Public gateway | Foundation | partly built | FND-05 |
| 7 | ACC-01 | Login and handshake | Foundation | partly built | FND-02, FND-06 |
| 8 | ACC-02 | Account roster | Foundation | partly built | ACC-01 |
| 9 | ACC-04 | Account settings | Foundation | partly built | ACC-01 |
| 10 | FND-07 | Game store and static data | Foundation | partly built |  |
| 11 | FND-08 | Owners, queues and transactions | Foundation | built (proof to re-run) | FND-07 |
| 12 | FND-09 | Time and durable jobs | Foundation | partly built | FND-08 |
| 13 | ACC-03 | Clone state and licenses | Foundation | partly built | ACC-01, FND-06, FND-09 |
| 14 | FND-10 | Client telemetry stubs | Foundation | partly built | FND-02 |
| 15 | FND-11 | Localization and word filter | Foundation | not started | FND-02 |
| 16 | CHR-01 | Character creation | Core systems | partly built | ACC-02 |
| 17 | CHR-02 | Character selection and docked entry | Core systems | partly built | CHR-01 |
| 18 | CHR-04 | Portraits | Core systems | partly built | CHR-01, FND-05 |
| 19 | CHR-05 | Appearance resculpt | Core systems | partly built | CHR-01 |
| 20 | CHR-06 | Attributes and remaps | Core systems | not started | CHR-01 |
| 21 | CHR-08 | Standings | Core systems | partly built | CHR-01 |
| 22 | CHR-11 | Character titles | Core systems | not started | CHR-01, FND-06 |
| 23 | CHR-13 | Personal wallet | Core systems | partly built | CHR-01 |
| 24 | CHR-14 | Character deletion and biomass | Core systems | partly built | CHR-01, CHR-02, CHR-13, FND-09 |
| 25 | CLN-01 | Medical clone and home station | Core systems | partly built | CHR-02 |
| 26 | COM-01 | Chat channels | Core systems | partly built | ACC-01, FND-06 |
| 27 | COM-02 | Chat moderation | Core systems | partly built | COM-01, FND-11 |
| 28 | COM-03 | Mail | Core systems | not started | CHR-01, FND-11 |
| 29 | COM-04 | Mailing lists | Core systems | not started | COM-03, FND-11, FND-04 |
| 30 | COM-05 | Player notifications | Core systems | not started | FND-04 |
| 31 | CHR-09 | Contacts | Core systems | partly built | CHR-01, COM-05 |
| 32 | CHR-12 | Online status | Core systems | partly built | CHR-02, CHR-09, FND-06 |
| 33 | CRP-01 | Corporation founding and info | Core systems | partly built | CHR-13 |
| 34 | CRP-02 | Membership and recruitment | Core systems | not started | CRP-01 |
| 35 | CRP-03 | Roles and titles | Core systems | not started | CRP-02 |
| 36 | CRP-04 | Corporation wallets | Core systems | partly built | CRP-03 |
| 37 | CHR-10 | Medals and decorations | Core systems | not started | CHR-01, CRP-01, CRP-03, CRP-04 |
| 38 | CRP-07 | Shares and votes | Core systems | not started | CRP-04 |
| 39 | CRP-10 | Alliances | Core systems | not started | CRP-03 |
| 40 | COM-06 | Calendar | Core systems | not started | CHR-01, COM-03, CRP-10, FND-04 |
| 41 | CRP-11 | Access groups | Core systems | not started | CRP-01 |
| 42 | CRP-12 | Corporation standings and contacts | Core systems | not started | CRP-03, CHR-09 |
| 43 | FLT-01 | Fleet membership | Core systems | partly built | CHR-02 |
| 44 | FLT-03 | Fleet finder | Core systems | not started | FLT-01 |
| 45 | FLT-04 | Fleet administration | Core systems | partly built | FLT-01 |
| 46 | FW-01 | Enlistment | Core systems | not started | CHR-08, CRP-10, CRP-12 |
| 47 | CHR-03 | Character sheet and info | Core systems | partly built | CHR-01, CRP-02, FW-01 |
| 48 | GM-01 | Slash command framework | Core systems | not started | COM-01 |
| 49 | GM-02 | Petitions and reports | Core systems | not started | CHR-01 |
| 50 | GM-04 | Debug and QA services | Core systems | not started | FND-02 |
| 51 | INV-01 | Item moves and stacks | Core systems | partly built | FND-07 |
| 52 | CRP-05 | Corporation hangars | Core systems | not started | CRP-03, INV-01 |
| 53 | INV-02 | Containers | Core systems | partly built | INV-01 |
| 54 | INV-03 | Repackaging | Core systems | not started | INV-01, INV-02 |
| 55 | INV-05 | Item locking | Core systems | not started | INV-01, CRP-05, CRP-07 |
| 56 | INV-07 | Trashing items | Core systems | not started | INV-01, INV-02, INV-05 |
| 57 | NAV-01 | Star map data | Core systems | partly built | FND-07 |
| 58 | NAV-03 | Map statistics | Core systems | not started | NAV-01 |
| 59 | NAV-06 | Overview presets | Core systems | not started | CHR-01 |
| 60 | NAV-07 | Search | Core systems | not started | FND-07 |
| 61 | RWD-06 | Loyalty points and LP stores | Core systems | not started | CHR-13, INV-01 |
| 62 | SHP-01 | Active ship and boarding | Core systems | partly built | INV-01 |
| 63 | SHP-02 | Dogma evaluator | Core systems | partly built | FND-07 |
| 64 | CLN-03 | Implants | Core systems | built (proof to re-run) | CHR-01, SHP-02 |
| 65 | CLN-02 | Jump clones | Core systems | not started | CLN-01, CLN-03 |
| 66 | CLN-04 | Boosters | Core systems | built (proof to re-run) | CLN-03 |
| 67 | CLN-05 | Capsule death and clone wake-up | Core systems | not started | CLN-01, CLN-03, CLN-04, SHP-01, CLN-02 |
| 68 | INV-06 | Mutated items | Core systems | partly built | INV-01, SHP-02 |
| 69 | SHP-03 | Docked fitting | Core systems | partly built | SHP-01, SHP-02 |
| 70 | SHP-04 | Saved fittings | Core systems | partly built | SHP-03, CRP-03, CRP-10 |
| 71 | SHP-05 | Module grouping | Core systems | partly built | SHP-03 |
| 72 | SHP-10 | Repair | Core systems | not started | SHP-01, CHR-13 |
| 73 | SHP-13 | Ship SKINs | Core systems | not started | SHP-01, FND-06 |
| 74 | SHP-14 | SKINR | Core systems | not started | SHP-13, FND-09, FND-06 |
| 75 | SKL-01 | Skill queue editing | Core systems | built (proof to re-run) | CHR-01 |
| 76 | SKL-02 | Training and skill points | Core systems | partly built | SKL-01, CLN-03 |
| 77 | SKL-03 | Skill books | Core systems | built (proof to re-run) | SKL-01, CHR-13 |
| 78 | SKL-04 | Alpha training cap | Core systems | built (proof to re-run) | SKL-02, ACC-03 |
| 79 | SKL-05 | Free skill points | Core systems | partly built | SKL-01, SKL-02, SKL-04 |
| 80 | SKL-06 | Skill injectors and extractors | Core systems | partly built | SKL-02, SKL-04 |
| 81 | SKL-07 | Multi-character training | Core systems | partly built | SKL-02, ACC-03 |
| 82 | SKL-08 | Expert systems | Core systems | not started | SKL-02, SKL-04, FND-09 |
| 83 | SKL-09 | Skill plans and certificates | Core systems | not started | SKL-01, FND-06 |
| 84 | SKL-10 | Skill history | Core systems | partly built | SKL-02 |
| 85 | SPC-01 | Scenes and the ballpark | Core systems | built (proof to re-run) | FND-08 |
| 86 | CMB-01 | Targeting | Core systems | partly built | SPC-01, SHP-02 |
| 87 | CMB-07 | Electronic warfare | Core systems | partly built | CMB-01 |
| 88 | CMB-08 | Capacitor warfare | Core systems | built (proof to re-run) | CMB-01 |
| 89 | CMB-09 | Remote assistance | Core systems | partly built | CMB-01 |
| 90 | NAV-04 | Personal bookmarks | Core systems | partly built | SPC-01 |
| 91 | NAV-05 | Shared bookmark folders | Core systems | not started | NAV-04, CRP-11 |
| 92 | NPC-01 | NPC spawning | Core systems | partly built | SPC-01 |
| 93 | EXP-01 | Dungeons | Core systems | partly built | SPC-01, NPC-01 |
| 94 | FW-02 | Complexes and victory points | Core systems | not started | FW-01, EXP-01, RWD-06 |
| 95 | FW-03 | Warzone control | Core systems | not started | FW-02, FND-06 |
| 96 | FW-05 | Pirate insurgencies | Core systems | not started | FW-03, EXP-01, RWD-06 |
| 97 | GM-03 | Dungeon editor | Core systems | not started | EXP-01 |
| 98 | NPC-05 | Ambient NPCs | Core systems | not started | NPC-01 |
| 99 | SHP-06 | Module activation and cycles | Core systems | partly built | SHP-03, SPC-01 |
| 100 | CMB-02 | Turrets | Core systems | partly built | CMB-01, SHP-06 |
| 101 | CMB-03 | Missiles | Core systems | partly built | CMB-01, SHP-06 |
| 102 | CMB-04 | Damage and destruction | Core systems | partly built | CMB-02 |
| 103 | CMB-05 | Drones | Core systems | partly built | SHP-06, CMB-01 |
| 104 | CMB-06 | Fighters | Core systems | partly built | CMB-05 |
| 105 | CMB-10 | Command bursts | Core systems | partly built | SHP-06, FLT-01 |
| 106 | CMB-11 | Area weapons | Core systems | partly built | CMB-04 |
| 107 | CMB-15 | Breacher pods | Core systems | built (proof to re-run) | CMB-03 |
| 108 | LAW-05 | Killmails | Core systems | not started | CMB-04, FND-04 |
| 109 | LAW-06 | Kill rights | Core systems | not started | LAW-05, FND-04 |
| 110 | LAW-07 | Player bounties | Core systems | partly built | LAW-05, CHR-13 |
| 111 | NPC-02 | NPC behaviour | Core systems | partly built | NPC-01, CMB-02 |
| 112 | CHR-07 | Security status | Core systems | partly built | CHR-01, NPC-02 |
| 113 | LAW-01 | Crimewatch flags and timers | Core systems | partly built | CMB-01, CHR-07 |
| 114 | CMB-14 | Siege, triage and bastion modes | Core systems | partly built | SHP-06, LAW-01 |
| 115 | LAW-02 | Limited engagements and duels | Core systems | partly built | LAW-01 |
| 116 | LAW-03 | CONCORD response | Core systems | partly built | LAW-01, NPC-02 |
| 117 | LAW-04 | Faction police | Core systems | not started | CHR-07, NPC-02 |
| 118 | LAW-08 | Customs inspection | Core systems | not started | LAW-01, NPC-02, FND-04 |
| 119 | NPC-03 | Faction behaviours | Core systems | not started | NPC-02 |
| 120 | NPC-04 | NPC bounties | Core systems | not started | NPC-02, CHR-13, LAW-05, CRP-04 |
| 121 | SHP-07 | Overheating | Core systems | partly built | SHP-06 |
| 122 | SHP-08 | Tactical modes | Core systems | partly built | SHP-06 |
| 123 | SHP-09 | Ship holds and transfers | Core systems | partly built | SHP-01, SPC-01, FLT-01, CRP-02 |
| 124 | SHP-11 | Insurance | Core systems | not started | SHP-01, CHR-13, LAW-05, CRP-04 |
| 125 | SHP-12 | Self-destruct and eject | Core systems | partly built | SHP-01, FND-09, LAW-05 |
| 126 | SHP-15 | Ship kill counter | Core systems | not started | SHP-01, LAW-05 |
| 127 | SPC-02 | Undock and dock | Core systems | partly built | SPC-01, SHP-01 |
| 128 | SPC-03 | Piloting | Core systems | built (proof to re-run) | SPC-01 |
| 129 | SPC-04 | Warp | Core systems | built (proof to re-run) | SPC-03 |
| 130 | CMB-12 | Interdiction | Core systems | partly built | SPC-04, FW-05 |
| 131 | FLT-02 | Fleet warp and broadcasts | Core systems | partly built | FLT-01, SPC-04 |
| 132 | SPC-05 | Stargate jumps | Core systems | built (proof to re-run) | SPC-04 |
| 133 | NAV-02 | Route planning and autopilot | Core systems | partly built | NAV-01, SPC-05, NAV-03 |
| 134 | SPC-06 | Grids and visibility | Core systems | built (proof to re-run) | SPC-01 |
| 135 | CMB-13 | Cloaking | Core systems | built (proof to re-run) | SPC-06 |
| 136 | SPC-07 | Time dilation | Core systems | built (proof to re-run) | SPC-01, FND-09 |
| 137 | SPC-08 | Celestials | Core systems | partly built | SPC-01 |
| 138 | SPC-09 | Capital jump drives | Core systems | not started | SPC-05, CMB-01, FLT-01 |
| 139 | SPC-10 | Jettison, wrecks and salvage | Core systems | partly built | SPC-01, INV-01, LAW-01 |
| 140 | SPC-11 | Deployables | Core systems | partly built | SPC-01, INV-02, SPC-09 |
| 141 | SPC-12 | Shipcasters | Core systems | not started | SPC-05, FW-01, FW-03, FW-05, RWD-06 |
| 142 | SPC-13 | Restricted stargates | Core systems | not started | SPC-05 |
| 143 | STN-01 | Station services and info | Core systems | partly built | CHR-02 |
| 144 | STN-02 | Station guests | Core systems | partly built | STN-01 |
| 145 | STN-03 | Station taxes by standing | Core systems | not started | STN-01, CHR-08 |
| 146 | MKT-01 | Market orders | Core systems | partly built | CHR-13, INV-01, STN-03 |
| 147 | MKT-02 | Market history and prices | Core systems | partly built | MKT-01 |
| 148 | INV-04 | Asset browser | Core systems | not started | INV-01, MKT-02 |
| 149 | CRP-06 | Offices | Economy and territory | not started | CRP-05, FND-09 |
| 150 | CRP-08 | Bills | Economy and territory | not started | CRP-04, FND-09 |
| 151 | CRP-09 | Corporation projects | Economy and territory | not started | CRP-04, FND-06 |
| 152 | CRP-13 | Member tracking and audit | Economy and territory | partly built | CRP-03 |
| 153 | IND-01 | Blueprints | Economy and territory | not started | INV-01 |
| 154 | MIN-01 | Mining cycles | Economy and territory | partly built | SHP-06, SPC-08 |
| 155 | MIN-02 | Belts and ore sites | Economy and territory | partly built | SPC-08 |
| 156 | MIN-03 | Mining ledgers | Economy and territory | partly built | MIN-01, MKT-02, CRP-03 |
| 157 | MIN-04 | Survey scanning | Economy and territory | partly built | MIN-02, MKT-02 |
| 158 | MIN-06 | Compression | Economy and territory | not started | MIN-01, FLT-01 |
| 159 | MIN-07 | Reprocessing | Economy and territory | not started | INV-01, STN-03, MKT-02 |
| 160 | MKT-03 | Direct trade | Economy and territory | not started | INV-01, CHR-13 |
| 161 | MKT-04 | Item exchange contracts | Economy and territory | not started | INV-05, CHR-13 |
| 162 | MKT-05 | Auction contracts | Economy and territory | not started | MKT-04, FND-09 |
| 163 | MKT-06 | Courier contracts | Economy and territory | not started | MKT-04 |
| 164 | PI-01 | Colonies | Economy and territory | not started | SPC-08 |
| 165 | PI-02 | Resource scanning | Economy and territory | not started | PI-01 |
| 166 | PI-03 | Extraction | Economy and territory | not started | PI-02 |
| 167 | PI-04 | Production | Economy and territory | not started | PI-01 |
| 168 | PI-05 | Launches, customs offices and skyhooks | Economy and territory | not started | PI-01 |
| 169 | POS-01 | Control towers | Economy and territory | not started | SPC-01, CRP-01 |
| 170 | POS-03 | Starbase reinforcement | Economy and territory | not started | POS-01, CMB-04 |
| 171 | SOV-06 | Encounter surveillance system | Economy and territory | not started | NPC-04 |
| 172 | STR-01 | Deployment and anchoring | Economy and territory | not started | SPC-01, CRP-01, CRP-03 |
| 173 | SOV-01 | Sovereignty hubs and claims | Economy and territory | not started | STR-01, CRP-10, CRP-11, FND-06 |
| 174 | SOV-02 | Hub upgrades | Economy and territory | not started | SOV-01, FND-06 |
| 175 | SOV-03 | Capture campaigns | Economy and territory | not started | SOV-01, FND-09 |
| 176 | SOV-04 | Development indices | Economy and territory | not started | SOV-01, NPC-04, MIN-01 |
| 177 | SOV-05 | Skyhooks and raids | Economy and territory | not started | SOV-01, SOV-02, PI-05, FND-06 |
| 178 | SOV-07 | Mercenary dens | Economy and territory | not started | SOV-01, SOV-05, FND-06, EXP-01 |
| 179 | STR-02 | Docking and tethering | Economy and territory | not started | STR-01, SPC-02, CRP-11 |
| 180 | STR-03 | Service modules and fuel | Economy and territory | not started | STR-01, SHP-03 |
| 181 | IND-02 | Facilities and cost indices | Economy and territory | not started | NAV-01, STR-03, MKT-02 |
| 182 | IND-03 | Manufacturing | Economy and territory | not started | IND-01, IND-02 |
| 183 | IND-04 | Research and copying | Economy and territory | not started | IND-03 |
| 184 | IND-05 | Invention | Economy and territory | not started | IND-04 |
| 185 | IND-06 | Reactions | Economy and territory | not started | IND-03, STR-03 |
| 186 | IND-07 | Job management | Economy and territory | not started | IND-03, FND-09 |
| 187 | MIN-05 | Moon mining | Economy and territory | not started | STR-01, MIN-01, STR-03 |
| 188 | POS-02 | Starbase modules | Economy and territory | not started | POS-01, IND-02, CMB-01 |
| 189 | STR-04 | Access profiles and settings | Economy and territory | partly built | STR-03, CRP-11 |
| 190 | STR-05 | Vulnerability and reinforcement | Economy and territory | not started | STR-01, CMB-04 |
| 191 | STR-06 | Asset safety | Economy and territory | not started | STR-05, FND-09 |
| 192 | STR-07 | Deliveries | Economy and territory | not started | STR-03 |
| 193 | STR-08 | Jump bridges | Economy and territory | not started | STR-03, SPC-05, STR-04 |
| 194 | STR-09 | Cyno beacons and jammers | Economy and territory | not started | STR-03, SPC-09, STR-04 |
| 195 | STR-10 | Directory and guests | Economy and territory | partly built | STR-02, STR-04, CRP-11 |
| 196 | STR-11 | Structure paintwork | Economy and territory | not started | STR-01, FND-06 |
| 197 | STR-12 | Structure combat | Economy and territory | partly built | STR-03, CMB-02, STR-04 |
| 198 | WAR-01 | War declarations | Economy and territory | not started | CRP-10, CRP-04, STR-05 |
| 199 | WAR-02 | Allies and mutual wars | Economy and territory | not started | WAR-01 |
| 200 | WAR-03 | War negotiation and peace | Economy and territory | not started | WAR-01 |
| 201 | WAR-04 | War reports | Economy and territory | not started | WAR-01, LAW-05 |
| 202 | AGT-01 | Agent conversations | PvE content and events | partly built | CHR-08 |
| 203 | AGT-02 | Mission offers | PvE content and events | not started | AGT-01, CHR-08 |
| 204 | AGT-03 | Mission content | PvE content and events | not started | AGT-02, EXP-01 |
| 205 | AGT-04 | Mission rewards | PvE content and events | not started | AGT-03, RWD-06 |
| 206 | AGT-05 | Storylines and epic arcs | PvE content and events | not started | AGT-04, CHR-08 |
| 207 | AGT-06 | Research and locator agents | PvE content and events | not started | AGT-01 |
| 208 | AGT-07 | New player experience | PvE content and events | partly built | AGT-03 |
| 209 | AGT-08 | Aura guidance and operations | PvE content and events | not started | AGT-07, FND-06, EXP-01 |
| 210 | EVT-01 | Incursions | PvE content and events | not started | EXP-01, NPC-03, RWD-06 |
| 211 | EVT-02 | World events and tales | PvE content and events | not started | EXP-01 |
| 212 | EVT-03 | Homefront operations | PvE content and events | not started | EXP-01 |
| 213 | EVT-04 | Resource wars | PvE content and events | not started | EXP-01, RWD-06 |
| 214 | EVT-06 | HyperNet raffles | PvE content and events | not started | INV-05, CHR-13 |
| 215 | EVT-07 | Freelance projects | PvE content and events | not started | CRP-09 |
| 216 | EVT-09 | Tournaments | PvE content and events | not started | SPC-01 |
| 217 | EXP-02 | Anomalies and signatures | PvE content and events | partly built | EXP-01 |
| 218 | AGT-09 | Agency | PvE content and events | not started | AGT-01, EXP-02, EXP-01 |
| 219 | EXP-03 | Probe scanning | PvE content and events | partly built | EXP-02, SHP-06 |
| 220 | EXP-04 | Directional scanner | PvE content and events | built (proof to re-run) | SPC-06 |
| 221 | EXP-05 | Hacking | PvE content and events | not started | EXP-02 |
| 222 | EXP-06 | Escalations | PvE content and events | not started | EXP-01 |
| 223 | EXP-07 | Wormholes | PvE content and events | not started | EXP-02, SPC-05 |
| 224 | EXP-08 | Wormhole space | PvE content and events | partly built | EXP-07, NPC-03 |
| 225 | EXP-09 | Filament travel | PvE content and events | not started | SPC-05 |
| 226 | EXP-10 | Abyssal deadspace | PvE content and events | not started | EXP-01, NPC-03 |
| 227 | EXP-11 | PvP filaments | PvE content and events | not started | EXP-09 |
| 228 | FW-04 | Militia ranks and rewards | PvE content and events | not started | FW-02, RWD-06, CRP-04, CHR-08 |
| 229 | RWD-05 | Reward delivery | PvE content and events | partly built | INV-01 |
| 230 | EVT-05 | Seasons and seasonal events | PvE content and events | not started | RWD-05 |
| 231 | EVT-08 | Project Discovery | PvE content and events | not started | RWD-05 |
| 232 | RWD-01 | Login campaigns | PvE content and events | not started | RWD-05 |
| 233 | RWD-02 | Daily goals and EverMarks | PvE content and events | not started | RWD-05, RWD-06, FND-06 |
| 234 | RWD-03 | Achievements and milestones | PvE content and events | not started | RWD-05, FND-06 |
| 235 | RWD-04 | Career program | PvE content and events | not started | RWD-03, RWD-05 |
| 236 | RWD-07 | PLEX vault | PvE content and events | partly built | INV-01, FND-06 |
| 237 | RWD-08 | New Eden Store | PvE content and events | not started | RWD-07, RWD-05, FND-06 |
<!-- feature-queue:end -->

## Later phases

The economy, territory and PvE features are all in the build order above. In broad strokes:

- **Economy and territory:** mining, industry, market and contracts, planetary interaction,
  corporations and alliances, Upwell structures, sovereignty, starbases and wars.
- **PvE content and events:** agents and missions, exploration, wormholes, Abyssal,
  incursions, faction warfare and other events, rewards and achievements.

### Wishlist

- **Load harness:** many headless pilots connecting at once, with a web page to watch and
  direct the run.
- **Open platform:** mods, bots and a browser client as supported features. They would use
  the same game calls as the EVE client and pass the same checks, so they can do only what a
  player could.

## How the architecture fits together

```mermaid
flowchart TB
    Client["EVE client 3724492"]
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
    Protocol --> Services
    Chat --> Services
    Gateway --> Services
    Services --> Simulation & Authorities
    Simulation --> Authorities
    Authorities --> Store
    Simulation --> Data
    Authorities --> Data
```

The main rules:

- **One owner per piece of state.** Each solar system owns everything in space in it; domain
  authorities own station-side state such as hangars, wallets and skills. Each owner does its
  work in order, and different owners run in parallel, so one player's action never holds up
  an unrelated player.
- **Crash safe.** A change that has been acknowledged survives a crash, and an item is never
  left with two owners or with none.
- **Repeatable testing.** A virtual clock and seeded randomness make every test run repeatable.
- **Proof against the real client.** Features are proved with the harness, the client oracle,
  Gridcheck and the real client.
