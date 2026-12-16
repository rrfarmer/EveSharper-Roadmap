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
    F["Now, feature by feature<br/>follow the numbered<br/>build order"]:::now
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
| Features, one at a time | 241 numbered features in prerequisite order | [Now](#feature-build-order) |
| Economy and territory | Mining, industry, market, planets, corporations, structures, sovereignty, wars | Planned; corporations are built and some other pieces already work |
| PvE content and events | Missions, exploration, wormholes, Abyssal, events, rewards | Planned |
| Player portal | Blazor account pages for game logins and passwords, with Razor Pages for sign-in, registration and sign-out | Implemented. Browser acceptance pending. |
| In-game operator tools | Give items or ISK, set skills, teleport and spawn ships | Planned |
| Public gateway | Signed login, subscriptions and account or character reads | Signed login and recurring subscription reads pass over TLS in the native client. Account and character reads across a native character switch, plus HTTPS reads for titles, achievements and map tags, remain to verify. |
| Overheating and paste repair | Rack heat and module repair | Native Play verified heat across a gate handoff, and paste repair and heat cooldown at normal and half speed. Grouped burnout parity remains open. |
| Wishlist | Load harness, mods and bots | Wishlist |

## Feature build order

The numbered features appear in build order. Prerequisites come first, then
foundation, core systems, economy and territory, and PvE content. Status is updated as work lands. A
feature marked built still has its proof to run.

<!-- feature-queue:start -->
| # | ID | Feature | Group | Status | Needs |
| --- | --- | --- | --- | --- | --- |
| 1 | FND-01 | Marshal and Macho transport | Foundation | built |  |
| 2 | FND-02 | Sessions and bound objects | Foundation | partly built | FND-01 |
| 3 | FND-03 | RPC errors | Foundation | built | FND-01 |
| 4 | FND-04 | Notification routing | Foundation | built | FND-02 |
| 5 | FND-05 | HTTP proxy, CDN and images | Foundation | built |  |
| 6 | FND-06 | Public gateway | Foundation | verified | FND-05 |
| 7 | ACC-01 | Login and handshake | Foundation | built | FND-02, FND-06 |
| 8 | ACC-02 | Account roster | Foundation | built | ACC-01 |
| 9 | ACC-04 | Account settings | Foundation | built | ACC-01 |
| 10 | CHR-01 | Character creation | Foundation | verified | ACC-02 |
| 11 | CHR-02 | Character selection and docked entry | Foundation | built | CHR-01 |
| 12 | CHR-13 | Personal wallet | Foundation | verified | CHR-01 |
| 13 | COM-01 | Chat channels | Foundation | partly built | ACC-01, FND-06 |
| 14 | FND-07 | Game store and static data | Foundation | built |  |
| 15 | FND-08 | Owners, queues and transactions | Foundation | built | FND-07 |
| 16 | ACC-05 | Account registration and passwords | Foundation | built | FND-07, FND-08, ACC-01, ACC-02 |
| 17 | FND-09 | Time and durable jobs | Foundation | verified | FND-08 |
| 18 | ACC-03 | Clone state and licenses | Foundation | built | ACC-01, FND-06, FND-09 |
| 19 | CHR-14 | Character deletion and biomass | Foundation | partly built | CHR-01, CHR-02, CHR-13, FND-09 |
| 20 | FND-10 | Client telemetry stubs | Foundation | built | FND-02 |
| 21 | FND-11 | Localization and word filter | Foundation | built | FND-02 |
| 22 | GM-01 | Slash command framework | Foundation | partly built | COM-01 |
| 23 | SHP-02 | Dogma evaluator | Foundation | built | FND-07 |
| 24 | CLN-03 | Implants | Foundation | partly built | CHR-01, SHP-02 |
| 25 | SKL-01 | Skill queue editing | Foundation | built | CHR-01 |
| 26 | SKL-02 | Training and skill points | Foundation | built | SKL-01, CLN-03 |
| 27 | SKL-07 | Multi-character training | Foundation | built | SKL-02, ACC-03 |
| 28 | ACC-06 | Character transfer | Foundation | partly built | ACC-05, ACC-02, CHR-14, GM-01, SKL-02, SKL-07 |
| 29 | CHR-04 | Portraits | Core systems | built | CHR-01, FND-05 |
| 30 | CHR-05 | Appearance resculpt | Core systems | built | CHR-01 |
| 31 | CHR-06 | Attributes and remaps | Core systems | built | CHR-01 |
| 32 | CHR-08 | Standings | Core systems | built | CHR-01 |
| 33 | CHR-11 | Character titles | Core systems | built | CHR-01, FND-06 |
| 34 | CLN-01 | Medical clone and home station | Core systems | partly built | CHR-02 |
| 35 | CLN-02 | Jump clones | Core systems | partly built | CLN-01, CLN-03 |
| 36 | CLN-04 | Boosters | Core systems | partly built | CLN-03 |
| 37 | COM-02 | Chat moderation | Core systems | partly built | COM-01, FND-11 |
| 38 | COM-03 | Mail | Core systems | partly built | CHR-01, FND-11 |
| 39 | COM-04 | Mailing lists | Core systems | built | COM-03, FND-11, FND-04 |
| 40 | COM-05 | Player notifications | Core systems | built | FND-04 |
| 41 | CHR-09 | Contacts | Core systems | verified | CHR-01, COM-05 |
| 42 | CHR-12 | Online status | Core systems | built | CHR-02, CHR-09, FND-06 |
| 43 | CRP-01 | Corporation founding and info | Core systems | partly built | CHR-13 |
| 44 | CRP-02 | Membership and recruitment | Core systems | built | CRP-01 |
| 45 | CRP-03 | Roles and titles | Core systems | built | CRP-02 |
| 46 | CRP-04 | Corporation wallets | Core systems | built | CRP-03 |
| 47 | CHR-10 | Medals and decorations | Core systems | built | CHR-01, CRP-01, CRP-03, CRP-04 |
| 48 | CRP-07 | Shares and votes | Core systems | built | CRP-04 |
| 49 | CRP-10 | Alliances | Core systems | partly built | CRP-03 |
| 50 | COM-06 | Calendar | Core systems | built | CHR-01, COM-03, CRP-10, FND-04 |
| 51 | CRP-11 | Access groups | Core systems | built | CRP-01 |
| 52 | CRP-12 | Corporation standings and contacts | Core systems | built | CRP-03, CHR-09 |
| 53 | FLT-01 | Fleet membership | Core systems | built | CHR-02 |
| 54 | FLT-03 | Fleet finder | Core systems | partly built | FLT-01 |
| 55 | FLT-04 | Fleet administration | Core systems | built | FLT-01 |
| 56 | FW-01 | Enlistment | Core systems | built | CHR-08, CRP-10, CRP-12 |
| 57 | CHR-03 | Character sheet and info | Core systems | partly built | CHR-01, CRP-02, FW-01 |
| 58 | GM-02 | Petitions and reports | Core systems | built | CHR-01 |
| 59 | GM-04 | Debug and QA services | Core systems | partly built | FND-02 |
| 60 | INV-01 | Item moves and stacks | Core systems | built | FND-07 |
| 61 | CRP-05 | Corporation hangars | Core systems | partly built | CRP-03, INV-01 |
| 62 | INV-02 | Containers | Core systems | partly built | INV-01 |
| 63 | INV-03 | Repackaging | Core systems | partly built | INV-01, INV-02 |
| 64 | INV-05 | Item locking | Core systems | built | INV-01, CRP-05, CRP-07 |
| 65 | INV-06 | Mutated items | Core systems | partly built | INV-01, SHP-02 |
| 66 | INV-07 | Trashing items | Core systems | partly built | INV-01, INV-02, INV-05 |
| 67 | NAV-01 | Star map data | Core systems | built | FND-07 |
| 68 | NAV-03 | Map statistics | Core systems | built | NAV-01 |
| 69 | NAV-06 | Overview presets | Core systems | built | CHR-01 |
| 70 | NAV-07 | Search | Core systems | partly built | FND-07 |
| 71 | RWD-06 | Loyalty points and LP stores | Core systems | partly built | CHR-13, INV-01 |
| 72 | SHP-01 | Active ship and boarding | Core systems | partly built | INV-01 |
| 73 | CLN-05 | Capsule death and clone wake-up | Core systems | built | CLN-01, CLN-03, CLN-04, SHP-01, CLN-02 |
| 74 | SHP-03 | Docked fitting | Core systems | built | SHP-01, SHP-02 |
| 75 | SHP-04 | Saved fittings | Core systems | built | SHP-03, CRP-03, CRP-10 |
| 76 | SHP-05 | Module grouping | Core systems | built | SHP-03 |
| 77 | SHP-10 | Repair | Core systems | verified | SHP-01, CHR-13 |
| 78 | SHP-13 | Ship SKINs | Core systems | partly built | SHP-01, FND-06 |
| 79 | SHP-14 | SKINR | Core systems | partly built | SHP-13, FND-09, FND-06 |
| 80 | SKL-03 | Skill books | Core systems | built | SKL-01, CHR-13 |
| 81 | SKL-04 | Alpha training cap | Core systems | partly built | SKL-02, ACC-03 |
| 82 | SKL-05 | Free skill points | Core systems | built | SKL-01, SKL-02, SKL-04 |
| 83 | SKL-06 | Skill injectors and extractors | Core systems | partly built | SKL-02, SKL-04 |
| 84 | SKL-08 | Expert systems | Core systems | partly built | SKL-02, SKL-04, FND-09 |
| 85 | SKL-09 | Skill plans and certificates | Core systems | built | SKL-01, FND-06 |
| 86 | SKL-10 | Skill history | Core systems | built | SKL-02 |
| 87 | SPC-01 | Scenes and the ballpark | Core systems | built | FND-08, FND-09 |
| 88 | CMB-01 | Targeting | Core systems | verified | SPC-01, SHP-02 |
| 89 | CMB-07 | Electronic warfare | Core systems | built | CMB-01 |
| 90 | CMB-08 | Capacitor warfare | Core systems | partly built | CMB-01 |
| 91 | CMB-09 | Remote assistance | Core systems | partly built | CMB-01 |
| 92 | NAV-04 | Personal bookmarks | Core systems | partly built | SPC-01 |
| 93 | NAV-05 | Shared bookmark folders | Core systems | built | NAV-04, CRP-11 |
| 94 | NPC-01 | NPC spawning | Core systems | partly built | SPC-01 |
| 95 | EXP-01 | Dungeons | Core systems | partly built | SPC-01, NPC-01 |
| 96 | FW-02 | Complexes and victory points | Core systems | not started | FW-01, EXP-01, RWD-06 |
| 97 | FW-03 | Warzone control | Core systems | partly built | FW-01, FW-02, NAV-01, FND-06, RWD-06 |
| 98 | FW-05 | Pirate insurgencies | Core systems | partly built | FW-03, EXP-01, RWD-06 |
| 99 | GM-03 | Dungeon editor | Core systems | not started | EXP-01 |
| 100 | NPC-05 | Ambient NPCs | Core systems | partly built | NPC-01 |
| 101 | SHP-06 | Module activation and cycles | Core systems | built | SHP-03, SHP-05, SPC-01 |
| 102 | CMB-02 | Turrets | Core systems | verified | CMB-01, SHP-06 |
| 103 | CMB-03 | Missiles | Core systems | verified | CMB-01, SHP-06 |
| 104 | CMB-05 | Drones | Core systems | built | SHP-06, CMB-01 |
| 105 | CMB-10 | Command bursts | Core systems | built | SHP-06, FLT-01 |
| 106 | CMB-15 | Breacher pods | Core systems | partly built | CMB-03 |
| 107 | NPC-02 | NPC behaviour | Core systems | partly built | NPC-01, CMB-02 |
| 108 | CHR-07 | Security status | Core systems | built | CHR-01, NPC-02 |
| 109 | LAW-01 | Crimewatch flags and timers | Core systems | built | CMB-01, CHR-07 |
| 110 | LAW-02 | Limited engagements and duels | Core systems | built | LAW-01, CHR-09, FND-09 |
| 111 | LAW-03 | CONCORD response | Core systems | partly built | LAW-01, NPC-02 |
| 112 | LAW-04 | Faction police | Core systems | partly built | CHR-07, NPC-02 |
| 113 | LAW-08 | Customs inspection | Core systems | partly built | LAW-01, NPC-02, FND-04, CHR-08, CHR-13, INV-01, INV-02 |
| 114 | NPC-03 | Faction behaviours | Core systems | partly built | NPC-02, CHR-08 |
| 115 | SHP-07 | Overheating | Core systems | verified | SHP-06, SHP-02, SHP-10 |
| 116 | SHP-09 | Ship holds and transfers | Core systems | built | SHP-01, SPC-01, FLT-01, CRP-02 |
| 117 | SPC-02 | Undock and dock | Core systems | built | SPC-01, SHP-01 |
| 118 | SPC-03 | Piloting | Core systems | built | SPC-01 |
| 119 | SPC-04 | Warp | Core systems | built | SPC-03 |
| 120 | CMB-12 | Interdiction | Core systems | partly built | SPC-04, FW-05 |
| 121 | CMB-14 | Siege, triage and bastion modes | Core systems | built | SHP-06, LAW-01, SPC-04 |
| 122 | FLT-02 | Fleet warp and broadcasts | Core systems | built | FLT-01, SPC-04 |
| 123 | SPC-05 | Stargate jumps | Core systems | built | SPC-04 |
| 124 | SPC-06 | Grids and visibility | Core systems | built | SPC-01 |
| 125 | CMB-13 | Cloaking | Core systems | partly built | SPC-06 |
| 126 | SPC-07 | Time dilation | Core systems | built | SPC-01, FND-09 |
| 127 | SPC-08 | Celestials | Core systems | built | SPC-01 |
| 128 | SPC-09 | Capital jump drives | Core systems | built | SPC-05, CMB-01, FLT-01 |
| 129 | SPC-10 | Jettison, wrecks and salvage | Core systems | built | SPC-01, INV-01, LAW-01, INV-02, SHP-06, FLT-01, CRP-02, LAW-02, SHP-01 |
| 130 | CMB-04 | Damage and destruction | Core systems | built | CMB-02, CMB-03, SPC-10, SHP-09, CLN-05 |
| 131 | CMB-06 | Fighters | Core systems | built | CMB-05, CMB-04 |
| 132 | CMB-11 | Area weapons | Core systems | built | CMB-04, CMB-03, CMB-08, CMB-14 |
| 133 | LAW-05 | Killmails | Core systems | built | CMB-04, FND-04 |
| 134 | LAW-06 | Kill rights | Core systems | partly built | LAW-01, LAW-05, FND-04, CHR-13, COM-05 |
| 135 | LAW-07 | Player bounties | Core systems | partly built | LAW-05, CHR-13, FLT-01 |
| 136 | NPC-04 | NPC bounties | Core systems | built | NPC-02, CHR-13, LAW-05, CRP-04, FLT-01, FND-09 |
| 137 | SHP-15 | Ship kill counter | Core systems | built | SHP-01, INV-03, LAW-05 |
| 138 | SPC-11 | Deployables | Core systems | built | SPC-01, INV-02, SPC-09 |
| 139 | SPC-12 | Shipcasters | Core systems | partly built | SPC-05, SPC-08, FND-09, FW-01, FW-03, FW-05, RWD-06 |
| 140 | SPC-13 | Restricted stargates | Core systems | partly built | SPC-05 |
| 141 | STN-01 | Station services and info | Core systems | partly built | CHR-02 |
| 142 | STN-02 | Station guests | Core systems | built | STN-01 |
| 143 | STN-03 | Station taxes by standing | Core systems | built | STN-01, CHR-08 |
| 144 | MKT-01 | Market orders | Core systems | partly built | CHR-13, INV-01, STN-03 |
| 145 | MKT-02 | Market history and prices | Core systems | built | MKT-01 |
| 146 | INV-04 | Asset browser | Core systems | built | INV-01, MKT-02 |
| 147 | STR-01 | Deployment and anchoring | Core systems | partly built | SPC-01, CRP-01, CRP-03 |
| 148 | SOV-01 | Sovereignty hubs and claims | Core systems | partly built | STR-01, CRP-10, CRP-11, FND-06 |
| 149 | SOV-02 | Hub upgrades | Core systems | partly built | SOV-01, FND-06 |
| 150 | STR-02 | Docking and tethering | Core systems | partly built | STR-01, SPC-02, CRP-11 |
| 151 | STR-03 | Service modules and fuel | Core systems | partly built | STR-01, SHP-03 |
| 152 | STR-04 | Access profiles and settings | Core systems | built | STR-02, STR-03, CRP-11 |
| 153 | SHP-08 | Tactical modes | Core systems | built | SHP-01, SHP-02, SHP-06, STR-02, STR-04 |
| 154 | SHP-11 | Insurance | Core systems | built | SHP-01, CHR-13, INV-03, MKT-02, FND-09, LAW-03, CMB-04, CRP-04, CRP-05, STR-04 |
| 155 | SHP-12 | Self-destruct and eject | Core systems | built | SHP-01, FND-09, LAW-05, LAW-01, SHP-11, CLN-05, CMB-04 |
| 156 | STR-08 | Jump bridges | Core systems | partly built | STR-03, SPC-05, STR-04, SOV-01, SOV-02 |
| 157 | NAV-02 | Route planning and autopilot | Core systems | partly built | NAV-01, SPC-05, NAV-03, SPC-04, SPC-13, STR-08 |
| 158 | CRP-06 | Offices | Economy and territory | partly built | CRP-05, FND-09 |
| 159 | CRP-08 | Bills | Economy and territory | built | CRP-04, FND-09 |
| 160 | CRP-09 | Corporation projects | Economy and territory | partly built | CRP-04, FND-06 |
| 161 | CRP-13 | Member tracking and audit | Economy and territory | partly built | CRP-03, LAW-05 |
| 162 | IND-01 | Blueprints | Economy and territory | built | INV-01 |
| 163 | IND-02 | Facilities and cost indices | Economy and territory | built | NAV-01, STR-03, MKT-02, STN-03, STR-04, IND-01, CRP-05, FND-09 |
| 164 | IND-03 | Manufacturing | Economy and territory | built | IND-01, IND-02, INV-01, FND-09, CRP-04, CRP-05, CHR-13, SKL-02, CLN-03, SHP-02, MKT-02 |
| 165 | IND-04 | Research and copying | Economy and territory | built | IND-03, IND-01, IND-02, INV-05 |
| 166 | IND-05 | Invention | Economy and territory | built | IND-04, IND-01, IND-02, IND-03 |
| 167 | IND-06 | Reactions | Economy and territory | built | IND-03, STR-03, IND-01, IND-02 |
| 168 | MIN-01 | Mining cycles | Economy and territory | built | SHP-06, SPC-08, SHP-02, INV-01, CMB-10 |
| 169 | MIN-02 | Belts and ore sites | Economy and territory | partly built | SPC-08, MIN-01, SPC-04, NAV-01, FND-09, SPC-01 |
| 170 | MIN-04 | Survey scanning | Economy and territory | built | MIN-02, MIN-01, MKT-02 |
| 171 | MIN-06 | Compression | Economy and territory | built | MIN-01, FLT-01, CRP-05, STR-03, STR-04 |
| 172 | MIN-07 | Reprocessing | Economy and territory | partly built | INV-01, STN-03, MKT-02, CRP-05, STR-03, STR-04, SHP-02, SKL-02, CLN-03, CHR-08, CHR-13, FND-07, CRP-04 |
| 173 | MKT-03 | Direct trade | Economy and territory | built | INV-01, CHR-13 |
| 174 | MKT-04 | Item exchange contracts | Economy and territory | partly built | INV-05, CHR-13 |
| 175 | MKT-05 | Auction contracts | Economy and territory | built | MKT-04, FND-09 |
| 176 | MKT-06 | Courier contracts | Economy and territory | partly built | MKT-04 |
| 177 | MKT-07 | Market seeding | Economy and territory | partly built | MKT-01, MKT-02, FND-07, INV-01, IND-01 |
| 178 | PI-01 | Colonies | Economy and territory | built | SPC-08 |
| 179 | PI-02 | Resource scanning | Economy and territory | built | PI-01 |
| 180 | PI-03 | Extraction | Economy and territory | built | PI-02 |
| 181 | PI-04 | Production | Economy and territory | built | PI-01 |
| 182 | PI-05 | Launches, customs offices and skyhooks | Economy and territory | partly built | PI-01 |
| 183 | POS-01 | Control towers | Economy and territory | built | SPC-01, CRP-01 |
| 184 | POS-02 | Starbase modules | Economy and territory | partly built | POS-01, IND-02, CMB-01, INV-01 |
| 185 | POS-03 | Starbase reinforcement | Economy and territory | partly built | POS-01, POS-02, CMB-04 |
| 186 | SOV-03 | Capture campaigns | Economy and territory | built | SOV-01, FND-09 |
| 187 | SOV-04 | Development indices | Economy and territory | built | SOV-01, NPC-04, MIN-01 |
| 188 | SOV-05 | Skyhooks and raids | Economy and territory | partly built | SOV-01, SOV-02, PI-05, FND-06, CRP-11, INV-01, CRP-04 |
| 189 | SOV-06 | Encounter surveillance system | Economy and territory | partly built | NPC-04, FND-09, EXP-01 |
| 190 | SOV-07 | Mercenary dens | Economy and territory | partly built | SOV-01, SOV-05, FND-06, ACC-03, SKL-02, EXP-01 |
| 191 | STR-05 | Vulnerability and reinforcement | Economy and territory | partly built | STR-01, STR-03, CMB-04, LAW-01 |
| 192 | STR-07 | Deliveries | Economy and territory | built | STR-03, LAW-01, INV-01, CRP-05, STR-02, COM-05 |
| 193 | STR-09 | Cyno beacons and jammers | Economy and territory | partly built | STR-03, SPC-09, STR-04, STR-01, SOV-02 |
| 194 | STR-10 | Directory and guests | Economy and territory | partly built | STR-02, STR-04, CRP-11, STR-03, STR-05, NAV-01 |
| 195 | STR-06 | Asset safety | Economy and territory | built | STR-05, FND-09, STR-02, STR-04, STR-10, INV-04, MKT-02, CHR-13, CHR-14 |
| 196 | IND-07 | Job management | Economy and territory | partly built | IND-03, FND-09, IND-04, IND-05, IND-06, STR-03, STR-06 |
| 197 | STR-11 | Structure paintwork | Economy and territory | built | STR-01, FND-06 |
| 198 | STR-12 | Structure combat | Economy and territory | partly built | STR-03, CMB-02, STR-04 |
| 199 | MIN-05 | Moon mining | Economy and territory | partly built | STR-01, MIN-01, STR-03, STR-04, COM-06, STR-12 |
| 200 | MIN-03 | Mining ledgers | Economy and territory | built | MIN-01, MIN-05, MKT-02, CRP-03 |
| 201 | MIN-08 | Moon resources and survey probes | Economy and territory | built | FND-07, FND-09, SPC-08, SHP-06, MIN-05 |
| 202 | WAR-01 | War declarations | Economy and territory | built | CRP-10, CRP-04, STR-05 |
| 203 | WAR-02 | Allies and mutual wars | Economy and territory | not started | WAR-01 |
| 204 | WAR-03 | War negotiation and peace | Economy and territory | not started | WAR-01 |
| 205 | WAR-04 | War reports | Economy and territory | not started | WAR-01, LAW-05 |
| 206 | AGT-01 | Agent conversations | PvE content and events | partly built | CHR-08 |
| 207 | AGT-02 | Mission offers | PvE content and events | not started | AGT-01, CHR-08 |
| 208 | AGT-03 | Mission content | PvE content and events | not started | AGT-02, EXP-01 |
| 209 | AGT-04 | Mission rewards | PvE content and events | not started | AGT-03, RWD-06 |
| 210 | AGT-05 | Storylines and epic arcs | PvE content and events | not started | AGT-04, CHR-08 |
| 211 | AGT-06 | Research and locator agents | PvE content and events | partly built | AGT-01, ACC-03, CHR-08, CHR-13, INV-01, COM-03 |
| 212 | AGT-07 | New player experience | PvE content and events | partly built | AGT-03 |
| 213 | AGT-08 | Aura guidance and operations | PvE content and events | not started | AGT-07, FND-06, EXP-01 |
| 214 | EVT-01 | Incursions | PvE content and events | not started | EXP-01, NPC-03, RWD-06 |
| 215 | EVT-02 | World events and tales | PvE content and events | not started | EXP-01 |
| 216 | EVT-03 | Homefront operations | PvE content and events | not started | EXP-01 |
| 217 | EVT-04 | Resource wars | PvE content and events | not started | EXP-01, RWD-06 |
| 218 | EVT-06 | HyperNet raffles | PvE content and events | built | INV-05, CHR-13 |
| 219 | EVT-07 | Freelance projects | PvE content and events | partly built | CRP-09, CRP-06, CRP-11, STR-04, SKL-02, INV-01, FND-06, COM-03 |
| 220 | EVT-09 | Tournaments | PvE content and events | built | SPC-01 |
| 221 | EXP-02 | Anomalies and signatures | PvE content and events | partly built | EXP-01, MIN-02, NAV-02 |
| 222 | AGT-09 | Agency | PvE content and events | not started | AGT-01, EXP-02, EXP-01 |
| 223 | EXP-03 | Probe scanning | PvE content and events | partly built | EXP-02, SHP-06 |
| 224 | EXP-04 | Directional scanner | PvE content and events | built | SPC-06 |
| 225 | EXP-05 | Hacking | PvE content and events | not started | EXP-02 |
| 226 | EXP-06 | Escalations | PvE content and events | not started | EXP-01 |
| 227 | EXP-07 | Wormholes | PvE content and events | partly built | EXP-02, SPC-05 |
| 228 | EXP-08 | Wormhole space | PvE content and events | partly built | EXP-07, NPC-03 |
| 229 | EXP-09 | Filament travel | PvE content and events | built | SPC-05 |
| 230 | EXP-10 | Abyssal deadspace | PvE content and events | not started | EXP-01, NPC-03 |
| 231 | EXP-11 | PvP filaments | PvE content and events | not started | EXP-09 |
| 232 | FW-04 | Militia ranks and rewards | PvE content and events | not started | FW-02, RWD-06, CRP-04, CHR-08 |
| 233 | RWD-05 | Reward delivery | PvE content and events | built | INV-01, ACC-03, CHR-13, SKL-07, RWD-06 |
| 234 | EVT-05 | Seasons and seasonal events | PvE content and events | built | RWD-05, ACC-03, MIN-01 |
| 235 | EVT-08 | Project Discovery | PvE content and events | built | RWD-05, ACC-03, CHR-13, SKL-02, SKL-07 |
| 236 | RWD-01 | Login campaigns | PvE content and events | built | RWD-05, ACC-03, ACC-01, FND-06 |
| 237 | RWD-02 | Daily goals and EverMarks | PvE content and events | built | RWD-05, RWD-06, FND-06, ACC-03, SPC-05 |
| 238 | RWD-03 | Achievements and milestones | PvE content and events | built | RWD-05, FND-06, CHR-11, ACC-03, NAV-04 |
| 239 | RWD-04 | Career program | PvE content and events | built | RWD-03, RWD-05 |
| 240 | RWD-07 | PLEX vault | PvE content and events | partly built | INV-01, FND-06 |
| 241 | RWD-08 | New Eden Store | PvE content and events | verified | RWD-07, RWD-05, FND-06, ACC-03 |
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
