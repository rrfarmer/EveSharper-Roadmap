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
    F["Now, feature by feature<br/>foundation and corporations built,<br/>core systems under way"]:::now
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
| Features, one at a time | Every feature in the build order below; the foundation and corporation features are built | [Now](#feature-build-order) |
| Economy and territory | Mining, industry, market, planets, corporations, structures, sovereignty, wars | Planned; corporations are built and some other pieces already work |
| PvE content and events | Missions, exploration, wormholes, Abyssal, events, rewards | Planned |
| Player portal | Blazor account pages for game logins and passwords, with Razor Pages for sign-in, registration and sign-out | Implemented. Browser acceptance pending. |
| ACC-06 Character transfer | Operator web page for offline account transfers and public transfer dates | Partly built. Browser and Gridcheck coverage is registered. Verification and other timing cases are pending. |
| In-game operator tools | Give items or ISK, set skills, teleport and spawn ships | Planned |
| Wishlist | Load harness, mods and bots | Wishlist |

## Feature build order

Every feature, in the order it is being built: the features it needs come first, then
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
| 6 | FND-06 | Public gateway | Foundation | partly built | FND-05 |
| 7 | ACC-01 | Login and handshake | Foundation | built | FND-02, FND-06 |
| 8 | ACC-02 | Account roster | Foundation | built | ACC-01 |
| 9 | ACC-04 | Account settings | Foundation | built | ACC-01 |
| 10 | FND-07 | Game store and static data | Foundation | built |  |
| 11 | FND-08 | Owners, queues and transactions | Foundation | built | FND-07 |
| 12 | FND-09 | Time and durable jobs | Foundation | partly built | FND-08 |
| 13 | ACC-03 | Clone state and licenses | Foundation | built | ACC-01, FND-06, FND-09 |
| 14 | FND-10 | Client telemetry stubs | Foundation | built | FND-02 |
| 15 | FND-11 | Localization and word filter | Foundation | built | FND-02 |
| 16 | CHR-01 | Character creation | Core systems | verified | ACC-02 |
| 17 | CHR-02 | Character selection and docked entry | Core systems | built | CHR-01 |
| 18 | CHR-04 | Portraits | Core systems | built | CHR-01, FND-05 |
| 19 | CHR-05 | Appearance resculpt | Core systems | built | CHR-01 |
| 20 | CHR-06 | Attributes and remaps | Core systems | built | CHR-01 |
| 21 | CHR-08 | Standings | Core systems | built | CHR-01 |
| 22 | CHR-11 | Character titles | Core systems | built | CHR-01, FND-06 |
| 23 | CHR-13 | Personal wallet | Core systems | built | CHR-01 |
| 24 | CHR-14 | Character deletion and biomass | Core systems | partly built | CHR-01, CHR-02, CHR-13, FND-09 |
| 25 | CLN-01 | Medical clone and home station | Core systems | partly built | CHR-02 |
| 26 | COM-01 | Chat channels | Core systems | partly built | ACC-01, FND-06 |
| 27 | COM-02 | Chat moderation | Core systems | partly built | COM-01, FND-11 |
| 28 | COM-03 | Mail | Core systems | built | CHR-01, FND-11 |
| 29 | COM-04 | Mailing lists | Core systems | built | COM-03, FND-11, FND-04 |
| 30 | COM-05 | Player notifications | Core systems | built | FND-04 |
| 31 | CHR-09 | Contacts | Core systems | built | CHR-01, COM-05 |
| 32 | CHR-12 | Online status | Core systems | built | CHR-02, CHR-09, FND-06 |
| 33 | CRP-01 | Corporation founding and info | Core systems | built | CHR-13 |
| 34 | CRP-02 | Membership and recruitment | Core systems | built | CRP-01 |
| 35 | CRP-03 | Roles and titles | Core systems | built | CRP-02 |
| 36 | CRP-04 | Corporation wallets | Core systems | built | CRP-03 |
| 37 | CHR-10 | Medals and decorations | Core systems | built | CHR-01, CRP-01, CRP-03, CRP-04 |
| 38 | CRP-07 | Shares and votes | Core systems | built | CRP-04 |
| 39 | CRP-10 | Alliances | Core systems | partly built | CRP-03 |
| 40 | COM-06 | Calendar | Core systems | built | CHR-01, COM-03, CRP-10, FND-04 |
| 41 | CRP-11 | Access groups | Core systems | built | CRP-01 |
| 42 | CRP-12 | Corporation standings and contacts | Core systems | built | CRP-03, CHR-09 |
| 43 | FLT-01 | Fleet membership | Core systems | built | CHR-02 |
| 44 | FLT-03 | Fleet finder | Core systems | partly built | FLT-01 |
| 45 | FLT-04 | Fleet administration | Core systems | built | FLT-01 |
| 46 | FW-01 | Enlistment | Core systems | built | CHR-08, CRP-10, CRP-12 |
| 47 | CHR-03 | Character sheet and info | Core systems | partly built | CHR-01, CRP-02, FW-01 |
| 48 | GM-01 | Slash command framework | Core systems | partly built | COM-01 |
| 49 | GM-02 | Petitions and reports | Core systems | built | CHR-01 |
| 50 | GM-04 | Debug and QA services | Core systems | partly built | FND-02 |
| 51 | INV-01 | Item moves and stacks | Core systems | built | FND-07 |
| 52 | CRP-05 | Corporation hangars | Core systems | partly built | CRP-03, INV-01 |
| 53 | INV-02 | Containers | Core systems | partly built | INV-01 |
| 54 | INV-03 | Repackaging | Core systems | partly built | INV-01, INV-02 |
| 55 | INV-05 | Item locking | Core systems | built | INV-01, CRP-05, CRP-07 |
| 56 | INV-07 | Trashing items | Core systems | partly built | INV-01, INV-02, INV-05 |
| 57 | NAV-01 | Star map data | Core systems | built | FND-07 |
| 58 | NAV-03 | Map statistics | Core systems | built | NAV-01 |
| 59 | NAV-06 | Overview presets | Core systems | built | CHR-01 |
| 60 | NAV-07 | Search | Core systems | partly built | FND-07 |
| 61 | RWD-06 | Loyalty points and LP stores | Core systems | partly built | CHR-13, INV-01 |
| 62 | SHP-01 | Active ship and boarding | Core systems | partly built | INV-01 |
| 63 | SHP-02 | Dogma evaluator | Core systems | built | FND-07 |
| 64 | CLN-03 | Implants | Core systems | partly built | CHR-01, SHP-02 |
| 65 | CLN-02 | Jump clones | Core systems | partly built | CLN-01, CLN-03 |
| 66 | CLN-04 | Boosters | Core systems | partly built | CLN-03 |
| 67 | CLN-05 | Capsule death and clone wake-up | Core systems | built | CLN-01, CLN-03, CLN-04, SHP-01, CLN-02 |
| 68 | INV-06 | Mutated items | Core systems | partly built | INV-01, SHP-02 |
| 69 | SHP-03 | Docked fitting | Core systems | built | SHP-01, SHP-02 |
| 70 | SHP-04 | Saved fittings | Core systems | built | SHP-03, CRP-03, CRP-10 |
| 71 | SHP-05 | Module grouping | Core systems | built | SHP-03 |
| 72 | SHP-10 | Repair | Core systems | built | SHP-01, CHR-13 |
| 73 | SHP-13 | Ship SKINs | Core systems | partly built | SHP-01, FND-06 |
| 74 | SHP-14 | SKINR | Core systems | partly built | SHP-13, FND-09, FND-06 |
| 75 | SKL-01 | Skill queue editing | Core systems | built | CHR-01 |
| 76 | SKL-02 | Training and skill points | Core systems | built | SKL-01, CLN-03 |
| 77 | SKL-03 | Skill books | Core systems | built | SKL-01, CHR-13 |
| 78 | SKL-04 | Alpha training cap | Core systems | partly built | SKL-02, ACC-03 |
| 79 | SKL-05 | Free skill points | Core systems | built | SKL-01, SKL-02, SKL-04 |
| 80 | SKL-06 | Skill injectors and extractors | Core systems | built | SKL-02, SKL-04 |
| 81 | SKL-07 | Multi-character training | Core systems | built | SKL-02, ACC-03 |
| 82 | SKL-08 | Expert systems | Core systems | partly built | SKL-02, SKL-04, FND-09 |
| 83 | SKL-09 | Skill plans and certificates | Core systems | built | SKL-01, FND-06 |
| 84 | SKL-10 | Skill history | Core systems | built | SKL-02 |
| 85 | SPC-01 | Scenes and the ballpark | Core systems | built | FND-08, FND-09 |
| 86 | CMB-01 | Targeting | Core systems | built | SPC-01, SHP-02 |
| 87 | CMB-07 | Electronic warfare | Core systems | built | CMB-01 |
| 88 | CMB-08 | Capacitor warfare | Core systems | partly built | CMB-01 |
| 89 | CMB-09 | Remote assistance | Core systems | partly built | CMB-01 |
| 90 | NAV-04 | Personal bookmarks | Core systems | partly built | SPC-01 |
| 91 | NAV-05 | Shared bookmark folders | Core systems | built | NAV-04, CRP-11 |
| 92 | NPC-01 | NPC spawning | Core systems | partly built | SPC-01 |
| 93 | EXP-01 | Dungeons | Core systems | partly built | SPC-01, NPC-01 |
| 94 | FW-02 | Complexes and victory points | Core systems | not started | FW-01, EXP-01, RWD-06 |
| 95 | FW-03 | Warzone control | Core systems | partly built | FW-01, FW-02, NAV-01, FND-06, RWD-06 |
| 96 | FW-05 | Pirate insurgencies | Core systems | partly built | FW-03, EXP-01, RWD-06 |
| 97 | GM-03 | Dungeon editor | Core systems | not started | EXP-01 |
| 98 | NPC-05 | Ambient NPCs | Core systems | partly built | NPC-01 |
| 99 | SHP-06 | Module activation and cycles | Core systems | built | SHP-03, SHP-05, SPC-01 |
| 100 | CMB-02 | Turrets | Core systems | built | CMB-01, SHP-06 |
| 101 | CMB-03 | Missiles | Core systems | built | CMB-01, SHP-06 |
| 102 | CMB-05 | Drones | Core systems | built | SHP-06, CMB-01 |
| 103 | CMB-10 | Command bursts | Core systems | built | SHP-06, FLT-01 |
| 104 | CMB-15 | Breacher pods | Core systems | partly built | CMB-03 |
| 105 | NPC-02 | NPC behaviour | Core systems | partly built | NPC-01, CMB-02 |
| 106 | CHR-07 | Security status | Core systems | built | CHR-01, NPC-02 |
| 107 | LAW-01 | Crimewatch flags and timers | Core systems | built | CMB-01, CHR-07 |
| 108 | LAW-02 | Limited engagements and duels | Core systems | built | LAW-01, CHR-09, FND-09 |
| 109 | LAW-03 | CONCORD response | Core systems | partly built | LAW-01, NPC-02 |
| 110 | LAW-04 | Faction police | Core systems | partly built | CHR-07, NPC-02 |
| 111 | LAW-08 | Customs inspection | Core systems | partly built | LAW-01, NPC-02, FND-04, CHR-08, CHR-13, INV-01, INV-02 |
| 112 | NPC-03 | Faction behaviours | Core systems | partly built | NPC-02, CHR-08 |
| 113 | SHP-07 | Overheating | Core systems | built | SHP-06, SHP-02, SHP-10 |
| 114 | SHP-09 | Ship holds and transfers | Core systems | built | SHP-01, SPC-01, FLT-01, CRP-02 |
| 115 | SPC-02 | Undock and dock | Core systems | built | SPC-01, SHP-01 |
| 116 | SPC-03 | Piloting | Core systems | built | SPC-01 |
| 117 | SPC-04 | Warp | Core systems | built | SPC-03 |
| 118 | CMB-12 | Interdiction | Core systems | partly built | SPC-04, FW-05 |
| 119 | CMB-14 | Siege, triage and bastion modes | Core systems | built | SHP-06, LAW-01, SPC-04 |
| 120 | FLT-02 | Fleet warp and broadcasts | Core systems | built | FLT-01, SPC-04 |
| 121 | SPC-05 | Stargate jumps | Core systems | built | SPC-04 |
| 122 | SPC-06 | Grids and visibility | Core systems | built | SPC-01 |
| 123 | CMB-13 | Cloaking | Core systems | partly built | SPC-06 |
| 124 | SPC-07 | Time dilation | Core systems | built | SPC-01, FND-09 |
| 125 | SPC-08 | Celestials | Core systems | built | SPC-01 |
| 126 | SPC-09 | Capital jump drives | Core systems | built | SPC-05, CMB-01, FLT-01 |
| 127 | SPC-10 | Jettison, wrecks and salvage | Core systems | built | SPC-01, INV-01, LAW-01, INV-02, SHP-06, FLT-01, CRP-02, LAW-02, SHP-01 |
| 128 | CMB-04 | Damage and destruction | Core systems | built | CMB-02, CMB-03, SPC-10, SHP-09, CLN-05 |
| 129 | CMB-06 | Fighters | Core systems | built | CMB-05, CMB-04 |
| 130 | CMB-11 | Area weapons | Core systems | built | CMB-04, CMB-03, CMB-08, CMB-14 |
| 131 | LAW-05 | Killmails | Core systems | built | CMB-04, FND-04 |
| 132 | LAW-06 | Kill rights | Core systems | partly built | LAW-01, LAW-05, FND-04, CHR-13, COM-05 |
| 133 | LAW-07 | Player bounties | Core systems | partly built | LAW-05, CHR-13, FLT-01 |
| 134 | NPC-04 | NPC bounties | Core systems | built | NPC-02, CHR-13, LAW-05, CRP-04, FLT-01, FND-09 |
| 135 | SHP-15 | Ship kill counter | Core systems | built | SHP-01, INV-03, LAW-05 |
| 136 | SPC-11 | Deployables | Core systems | built | SPC-01, INV-02, SPC-09 |
| 137 | SPC-12 | Shipcasters | Core systems | partly built | SPC-05, SPC-08, FND-09, FW-01, FW-03, FW-05, RWD-06 |
| 138 | SPC-13 | Restricted stargates | Core systems | partly built | SPC-05 |
| 139 | STN-01 | Station services and info | Core systems | partly built | CHR-02 |
| 140 | STN-02 | Station guests | Core systems | built | STN-01 |
| 141 | STN-03 | Station taxes by standing | Core systems | built | STN-01, CHR-08 |
| 142 | MKT-01 | Market orders | Core systems | partly built | CHR-13, INV-01, STN-03 |
| 143 | MKT-02 | Market history and prices | Core systems | built | MKT-01 |
| 144 | INV-04 | Asset browser | Core systems | built | INV-01, MKT-02 |
| 145 | STR-01 | Deployment and anchoring | Core systems | partly built | SPC-01, CRP-01, CRP-03 |
| 146 | SOV-01 | Sovereignty hubs and claims | Core systems | partly built | STR-01, CRP-10, CRP-11, FND-06 |
| 147 | SOV-02 | Hub upgrades | Core systems | partly built | SOV-01, FND-06 |
| 148 | STR-02 | Docking and tethering | Core systems | partly built | STR-01, SPC-02, CRP-11 |
| 149 | STR-03 | Service modules and fuel | Core systems | partly built | STR-01, SHP-03 |
| 150 | STR-04 | Access profiles and settings | Core systems | built | STR-02, STR-03, CRP-11 |
| 151 | SHP-08 | Tactical modes | Core systems | built | SHP-01, SHP-02, SHP-06, STR-02, STR-04 |
| 152 | SHP-11 | Insurance | Core systems | built | SHP-01, CHR-13, INV-03, MKT-02, FND-09, LAW-03, CMB-04, CRP-04, CRP-05, STR-04 |
| 153 | SHP-12 | Self-destruct and eject | Core systems | built | SHP-01, FND-09, LAW-05, LAW-01, SHP-11, CLN-05, CMB-04 |
| 154 | STR-08 | Jump bridges | Core systems | partly built | STR-03, SPC-05, STR-04, SOV-01, SOV-02 |
| 155 | NAV-02 | Route planning and autopilot | Core systems | partly built | NAV-01, SPC-05, NAV-03, SPC-04, SPC-13, STR-08 |
| 156 | CRP-06 | Offices | Economy and territory | partly built | CRP-05, FND-09 |
| 157 | CRP-08 | Bills | Economy and territory | built | CRP-04, FND-09 |
| 158 | CRP-09 | Corporation projects | Economy and territory | partly built | CRP-04, FND-06 |
| 159 | CRP-13 | Member tracking and audit | Economy and territory | partly built | CRP-03 |
| 160 | IND-01 | Blueprints | Economy and territory | built | INV-01 |
| 161 | IND-02 | Facilities and cost indices | Economy and territory | built | NAV-01, STR-03, MKT-02, STN-03, STR-04, IND-01, CRP-05, FND-09 |
| 162 | IND-03 | Manufacturing | Economy and territory | built | IND-01, IND-02, INV-01, FND-09, CRP-04, CRP-05, CHR-13, SKL-02, CLN-03, SHP-02, MKT-02 |
| 163 | IND-04 | Research and copying | Economy and territory | built | IND-03, IND-01, IND-02, INV-05 |
| 164 | IND-05 | Invention | Economy and territory | built | IND-04, IND-01, IND-02, IND-03 |
| 165 | IND-06 | Reactions | Economy and territory | built | IND-03, STR-03, IND-01, IND-02 |
| 166 | MIN-01 | Mining cycles | Economy and territory | built | SHP-06, SPC-08, SHP-02, INV-01, CMB-10 |
| 167 | MIN-02 | Belts and ore sites | Economy and territory | partly built | SPC-08, MIN-01, SPC-04, NAV-01, FND-09, SPC-01 |
| 168 | MIN-04 | Survey scanning | Economy and territory | built | MIN-02, MIN-01, MKT-02 |
| 169 | MIN-06 | Compression | Economy and territory | built | MIN-01, FLT-01, CRP-05, STR-03, STR-04 |
| 170 | MIN-07 | Reprocessing | Economy and territory | partly built | INV-01, STN-03, MKT-02, CRP-05, STR-03, STR-04, SHP-02, SKL-02, CLN-03, CHR-08, CHR-13, FND-07, CRP-04 |
| 171 | MKT-03 | Direct trade | Economy and territory | built | INV-01, CHR-13 |
| 172 | MKT-04 | Item exchange contracts | Economy and territory | partly built | INV-05, CHR-13 |
| 173 | MKT-05 | Auction contracts | Economy and territory | built | MKT-04, FND-09 |
| 174 | MKT-06 | Courier contracts | Economy and territory | partly built | MKT-04 |
| 175 | MKT-07 | Market seeding | Economy and territory | not started | MKT-01, MKT-02, FND-07, INV-01, IND-01 |
| 176 | PI-01 | Colonies | Economy and territory | built | SPC-08 |
| 177 | PI-02 | Resource scanning | Economy and territory | built | PI-01 |
| 178 | PI-03 | Extraction | Economy and territory | built | PI-02 |
| 179 | PI-04 | Production | Economy and territory | built | PI-01 |
| 180 | PI-05 | Launches, customs offices and skyhooks | Economy and territory | partly built | PI-01 |
| 181 | POS-01 | Control towers | Economy and territory | built | SPC-01, CRP-01 |
| 182 | POS-02 | Starbase modules | Economy and territory | partly built | POS-01, IND-02, CMB-01, INV-01 |
| 183 | POS-03 | Starbase reinforcement | Economy and territory | partly built | POS-01, POS-02, CMB-04 |
| 184 | SOV-03 | Capture campaigns | Economy and territory | built | SOV-01, FND-09 |
| 185 | SOV-04 | Development indices | Economy and territory | built | SOV-01, NPC-04, MIN-01 |
| 186 | SOV-05 | Skyhooks and raids | Economy and territory | partly built | SOV-01, SOV-02, PI-05, FND-06, CRP-11, INV-01, CRP-04 |
| 187 | SOV-06 | Encounter surveillance system | Economy and territory | partly built | NPC-04, FND-09, EXP-01 |
| 188 | SOV-07 | Mercenary dens | Economy and territory | partly built | SOV-01, SOV-05, FND-06, ACC-03, SKL-02, EXP-01 |
| 189 | STR-05 | Vulnerability and reinforcement | Economy and territory | partly built | STR-01, STR-03, CMB-04, LAW-01 |
| 190 | STR-07 | Deliveries | Economy and territory | built | STR-03, LAW-01, INV-01, CRP-05, STR-02, COM-05 |
| 191 | STR-09 | Cyno beacons and jammers | Economy and territory | partly built | STR-03, SPC-09, STR-04, STR-01, SOV-02 |
| 192 | STR-10 | Directory and guests | Economy and territory | partly built | STR-02, STR-04, CRP-11, STR-03, STR-05, NAV-01 |
| 193 | STR-06 | Asset safety | Economy and territory | built | STR-05, FND-09, STR-02, STR-04, STR-10, INV-04, MKT-02, CHR-13, CHR-14 |
| 194 | IND-07 | Job management | Economy and territory | partly built | IND-03, FND-09, IND-04, IND-05, IND-06, STR-03, STR-06 |
| 195 | STR-11 | Structure paintwork | Economy and territory | built | STR-01, FND-06 |
| 196 | STR-12 | Structure combat | Economy and territory | partly built | STR-03, CMB-02, STR-04 |
| 197 | MIN-05 | Moon mining | Economy and territory | partly built | STR-01, MIN-01, STR-03, STR-04, COM-06, STR-12 |
| 198 | MIN-03 | Mining ledgers | Economy and territory | built | MIN-01, MIN-05, MKT-02, CRP-03 |
| 199 | MIN-08 | Moon resources and survey probes | Economy and territory | built | FND-07, FND-09, SPC-08, SHP-06, MIN-05 |
| 200 | WAR-01 | War declarations | Economy and territory | built | CRP-10, CRP-04, STR-05 |
| 201 | WAR-02 | Allies and mutual wars | Economy and territory | not started | WAR-01 |
| 202 | WAR-03 | War negotiation and peace | Economy and territory | not started | WAR-01 |
| 203 | WAR-04 | War reports | Economy and territory | not started | WAR-01, LAW-05 |
| 204 | AGT-01 | Agent conversations | PvE content and events | partly built | CHR-08 |
| 205 | AGT-02 | Mission offers | PvE content and events | not started | AGT-01, CHR-08 |
| 206 | AGT-03 | Mission content | PvE content and events | not started | AGT-02, EXP-01 |
| 207 | AGT-04 | Mission rewards | PvE content and events | not started | AGT-03, RWD-06 |
| 208 | AGT-05 | Storylines and epic arcs | PvE content and events | not started | AGT-04, CHR-08 |
| 209 | AGT-06 | Research and locator agents | PvE content and events | partly built | AGT-01, ACC-03, CHR-08, CHR-13, INV-01, COM-03 |
| 210 | AGT-07 | New player experience | PvE content and events | partly built | AGT-03 |
| 211 | AGT-08 | Aura guidance and operations | PvE content and events | not started | AGT-07, FND-06, EXP-01 |
| 212 | EVT-01 | Incursions | PvE content and events | not started | EXP-01, NPC-03, RWD-06 |
| 213 | EVT-02 | World events and tales | PvE content and events | not started | EXP-01 |
| 214 | EVT-03 | Homefront operations | PvE content and events | not started | EXP-01 |
| 215 | EVT-04 | Resource wars | PvE content and events | not started | EXP-01, RWD-06 |
| 216 | EVT-06 | HyperNet raffles | PvE content and events | built | INV-05, CHR-13 |
| 217 | EVT-07 | Freelance projects | PvE content and events | partly built | CRP-09, CRP-06, CRP-11, STR-04, SKL-02, INV-01, FND-06, COM-03 |
| 218 | EVT-09 | Tournaments | PvE content and events | built | SPC-01 |
| 219 | EXP-02 | Anomalies and signatures | PvE content and events | partly built | EXP-01, MIN-02, NAV-02 |
| 220 | AGT-09 | Agency | PvE content and events | not started | AGT-01, EXP-02, EXP-01 |
| 221 | EXP-03 | Probe scanning | PvE content and events | partly built | EXP-02, SHP-06 |
| 222 | EXP-04 | Directional scanner | PvE content and events | built | SPC-06 |
| 223 | EXP-05 | Hacking | PvE content and events | not started | EXP-02 |
| 224 | EXP-06 | Escalations | PvE content and events | not started | EXP-01 |
| 225 | EXP-07 | Wormholes | PvE content and events | partly built | EXP-02, SPC-05 |
| 226 | EXP-08 | Wormhole space | PvE content and events | partly built | EXP-07, NPC-03 |
| 227 | EXP-09 | Filament travel | PvE content and events | built | SPC-05 |
| 228 | EXP-10 | Abyssal deadspace | PvE content and events | not started | EXP-01, NPC-03 |
| 229 | EXP-11 | PvP filaments | PvE content and events | not started | EXP-09 |
| 230 | FW-04 | Militia ranks and rewards | PvE content and events | not started | FW-02, RWD-06, CRP-04, CHR-08 |
| 231 | RWD-05 | Reward delivery | PvE content and events | built | INV-01, ACC-03, CHR-13, SKL-07, RWD-06 |
| 232 | EVT-05 | Seasons and seasonal events | PvE content and events | built | RWD-05, ACC-03, MIN-01 |
| 233 | EVT-08 | Project Discovery | PvE content and events | built | RWD-05, ACC-03, CHR-13, SKL-02, SKL-07 |
| 234 | RWD-01 | Login campaigns | PvE content and events | built | RWD-05, ACC-03, ACC-01, FND-06 |
| 235 | RWD-02 | Daily goals and EverMarks | PvE content and events | built | RWD-05, RWD-06, FND-06, ACC-03, SPC-05 |
| 236 | RWD-03 | Achievements and milestones | PvE content and events | built | RWD-05, FND-06, CHR-11, ACC-03, NAV-04 |
| 237 | RWD-04 | Career program | PvE content and events | built | RWD-03, RWD-05 |
| 238 | RWD-07 | PLEX vault | PvE content and events | partly built | INV-01, FND-06 |
| 239 | RWD-08 | New Eden Store | PvE content and events | built | RWD-07, RWD-05, FND-06, ACC-03 |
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
