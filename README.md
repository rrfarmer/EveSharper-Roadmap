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
    F["Core systems<br/>most built, gaps and<br/>checks in progress"]:::now
    G["Economy and territory<br/>most built, gaps and<br/>checks in progress"]:::now
    H["PvE content and events<br/>rewards, travel and<br/>combat sites built"]:::later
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
| Core systems | Characters, skills, inventory, ships, stations, combat, crimewatch, NPCs | Mostly built; [missing mechanics and checks](#progress) in progress |
| Economy and territory | Mining, industry, market, planets, corporations, structures, sovereignty, wars | Mostly built; [missing mechanics and checks](#progress) in progress |
| PvE content and events | Missions, exploration, wormholes, Abyssal, events, rewards | Rewards, seasons, the store, wormhole travel and courier missions are built. Combat anomalies, combat complexes and their escalations run from content packs. Native runs cover selected anomalies and complexes. Larger null security anomalies and broader complex coverage remain open. Incursions, faction warfare and most missions are on hold; other PvE work is open. |
| Player portal | Blazor account pages for game logins and passwords, with Razor Pages for sign-in, registration and sign-out | Partly built. The minimum username length and browser acceptance remain open. |
| In-game operator tools | Give items, blueprints or ISK, set skills, fit and copy ships, teleport, spawn ships, structures and NPCs | Partly built. The spammer controls still restrict one pilot instead of the account. |
| Public gateway | Signed login, account and character reads | Native checks cover pilot switching and the near-expiry Omega entry. Both payment schedule requests return 404. |
| Server modding | Trusted C# mods that react to the game, change rules and add NPCs and pilots | Partly built. Mod pilots in Local and observation of public gateway requests remain open. |
| Wishlist | Load harness, bots | Wishlist |

## Progress

The feature list was reviewed against the live game from 2026-12-31. The review added many
features and smaller mechanics. A feature that lacks one counts as partly built, even when
everything built earlier was verified, so the partly built count is high and the verified count low.

<!-- feature-totals:start -->
| Area | Features | Verified | Built | Partly built | On hold | Not started |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Foundation | 30 | 8 | 4 | 17 | 0 | 1 |
| Core systems | 157 | 1 | 15 | 130 | 1 | 10 |
| Economy and territory | 42 | 0 | 3 | 38 | 0 | 1 |
| PvE content and events | 64 | 0 | 1 | 29 | 13 | 21 |
| **Total** | **293** | **9** | **23** | **214** | **14** | **33** |
<!-- feature-totals:end -->

- **Verified:** the current feature's acceptance checks passed, including required real-client checks.
- **Built:** the in-scope mechanics are implemented and acceptance work remains.
- **Partly built:** some mechanics are implemented and others remain to build.
- **On hold:** waiting until work on PvE content resumes.
- **Not started:** no code yet.

## Feature build order

The current pass follows the FND entries in roadmap order. [Progress](#progress)
explains each status, which is updated as work lands.

<!-- feature-queue:start -->
| # | ID | Feature | Group | Status | Needs |
| --- | --- | --- | --- | --- | --- |
| 1 | FND-01 | Marshal and Macho transport | Foundation | verified |  |
| 2 | FND-02 | Sessions and bound objects | Foundation | verified | FND-01 |
| 3 | FND-03 | RPC errors | Foundation | verified | FND-01 |
| 4 | FND-04 | Notification routing | Foundation | verified | FND-02 |
| 5 | FND-05 | HTTP proxy, CDN and images | Foundation | verified |  |
| 6 | FND-06 | Public gateway | Foundation | verified | FND-05 |
| 7 | ACC-01 | Login and handshake | Foundation | partly built | FND-02, FND-06 |
| 8 | ACC-02 | Account roster | Foundation | built | ACC-01 |
| 9 | ACC-04 | Account settings | Foundation | partly built | ACC-01 |
| 10 | CHR-01 | Character creation | Foundation | partly built | ACC-02 |
| 11 | CHR-02 | Character selection and docked entry | Foundation | partly built | CHR-01 |
| 12 | CHR-13 | Personal wallet | Foundation | partly built | CHR-01 |
| 13 | COM-01 | Chat channels | Foundation | partly built | ACC-01, FND-06 |
| 14 | FND-07 | Game store and static data | Foundation | verified |  |
| 15 | FND-08 | Owners, queues and transactions | Foundation | verified | FND-07 |
| 16 | ACC-05 | Account registration and passwords | Foundation | partly built | FND-07, FND-08, ACC-01, ACC-02 |
| 17 | FND-09 | Time and durable jobs | Foundation | built | FND-08 |
| 18 | ACC-03 | Clone state and licenses | Foundation | partly built | ACC-01, FND-06, FND-09 |
| 19 | CHR-14 | Character deletion and biomass | Foundation | partly built | CHR-01, CHR-02, CHR-13, FND-09 |
| 20 | FND-10 | Client telemetry stubs | Foundation | partly built | FND-02 |
| 21 | FND-11 | Localization and word filter | Foundation | partly built | FND-02 |
| 22 | FND-12 | Content packs | Foundation | partly built | FND-07, FND-08, FND-09 |
| 23 | GM-01 | Slash command framework | Foundation | partly built | COM-01 |
| 24 | FND-13 | Planned shutdown | Foundation | not started | FND-04, FND-09, GM-01, ACC-01 |
| 25 | SHP-02 | Dogma evaluator | Foundation | partly built | FND-07 |
| 26 | CLN-03 | Implants | Foundation | partly built | CHR-01, SHP-02 |
| 27 | SKL-01 | Skill queue editing | Foundation | built | CHR-01 |
| 28 | SKL-02 | Training and skill points | Foundation | partly built | SKL-01, CLN-03 |
| 29 | SKL-07 | Multi-character training | Foundation | partly built | SKL-02, ACC-03 |
| 30 | ACC-06 | Character transfer | Foundation | built | ACC-05, ACC-02, CHR-14, GM-01, SKL-02, SKL-07 |
| 31 | CHR-04 | Portraits | Core systems | built | CHR-01, FND-05 |
| 32 | CHR-05 | Appearance resculpt | Core systems | partly built | CHR-01 |
| 33 | CHR-06 | Attributes and remaps | Core systems | partly built | CHR-01 |
| 34 | CHR-08 | Standings | Core systems | partly built | CHR-01 |
| 35 | AGT-01 | Agent conversations | Core systems | partly built | CHR-08 |
| 36 | CHR-11 | Character titles | Core systems | partly built | CHR-01, FND-06 |
| 37 | CLN-01 | Medical clone and home station | Core systems | partly built | CHR-02 |
| 38 | CLN-02 | Jump clones | Core systems | partly built | CLN-01, CLN-03 |
| 39 | CLN-04 | Boosters | Core systems | partly built | CLN-03 |
| 40 | COM-03 | Mail | Core systems | partly built | CHR-01, FND-11 |
| 41 | COM-04 | Mailing lists | Core systems | partly built | COM-03, FND-11, FND-04 |
| 42 | COM-05 | Player notifications | Core systems | built | FND-04 |
| 43 | CHR-09 | Contacts | Core systems | partly built | CHR-01, COM-05 |
| 44 | CHR-12 | Online status | Core systems | built | CHR-02, CHR-09, FND-06 |
| 45 | CRP-01 | Corporation founding and info | Core systems | partly built | CHR-13 |
| 46 | CRP-02 | Membership and recruitment | Core systems | partly built | CRP-01 |
| 47 | CRP-03 | Roles and titles | Core systems | partly built | CRP-02 |
| 48 | CRP-04 | Corporation wallets | Core systems | partly built | CRP-03 |
| 49 | CHR-10 | Medals and decorations | Core systems | partly built | CHR-01, CRP-01, CRP-03, CRP-04 |
| 50 | CRP-07 | Shares and votes | Core systems | partly built | CRP-04 |
| 51 | CRP-10 | Alliances | Core systems | partly built | CRP-03 |
| 52 | COM-06 | Calendar | Core systems | partly built | CHR-01, COM-03, CRP-10, FND-04 |
| 53 | CRP-11 | Access groups | Core systems | partly built | CRP-01 |
| 54 | CRP-12 | Corporation standings and contacts | Core systems | built | CRP-03, CHR-09 |
| 55 | FLT-01 | Fleet membership | Core systems | partly built | CHR-02 |
| 56 | FLT-03 | Fleet finder | Core systems | partly built | FLT-01 |
| 57 | FLT-04 | Fleet administration | Core systems | partly built | FLT-01 |
| 58 | FW-01 | Enlistment | Core systems | partly built | CHR-08, CRP-10, CRP-12 |
| 59 | CHR-03 | Character sheet and info | Core systems | partly built | CHR-01, CRP-02, FW-01 |
| 60 | CHR-15 | Notepad and notes | Core systems | partly built | CHR-01, CHR-03 |
| 61 | GM-02 | Petitions and reports | Core systems | partly built | CHR-01 |
| 62 | GM-04 | Debug and QA services | Core systems | built | FND-02 |
| 63 | GM-07 | Staff sanctions | Core systems | not started | GM-01, ACC-01, ACC-05, CHR-01, CHR-13, CHR-14, COM-05, CRP-01, CRP-10 |
| 64 | COM-02 | Chat moderation | Core systems | partly built | COM-01, FND-11, COM-03, GM-07 |
| 65 | INV-01 | Item moves and stacks | Core systems | partly built | FND-07 |
| 66 | CRP-05 | Corporation hangars | Core systems | partly built | CRP-03, INV-01 |
| 67 | IND-01 | Blueprints | Core systems | built | INV-01 |
| 68 | INV-02 | Containers | Core systems | partly built | INV-01 |
| 69 | INV-03 | Repackaging | Core systems | partly built | INV-01, INV-02 |
| 70 | INV-05 | Item locking | Core systems | partly built | INV-01, CRP-05, CRP-07 |
| 71 | INV-06 | Mutated items | Core systems | partly built | INV-01, SHP-02 |
| 72 | INV-07 | Trashing items | Core systems | built | INV-01, INV-02, INV-05 |
| 73 | INV-08 | Restricted items | Core systems | partly built | INV-01, INV-02, INV-07, FND-07 |
| 74 | MOD-01 | Server modding API | Core systems | partly built | FND-07, FND-08, FND-09 |
| 75 | NAV-01 | Star map data | Core systems | partly built | FND-07 |
| 76 | NAV-03 | Map statistics | Core systems | partly built | NAV-01 |
| 77 | NAV-06 | Overview presets | Core systems | partly built | CHR-01 |
| 78 | NAV-07 | Search | Core systems | built | FND-07 |
| 79 | RWD-06 | Loyalty points and LP stores | Core systems | partly built | CHR-13, INV-01, CRP-05 |
| 80 | SHP-01 | Active ship and boarding | Core systems | partly built | INV-01 |
| 81 | CLN-05 | Capsule death and clone wake-up | Core systems | partly built | CLN-01, CLN-03, CLN-04, SHP-01, CLN-02 |
| 82 | SHP-03 | Docked fitting | Core systems | partly built | SHP-01, SHP-02 |
| 83 | GM-06 | Online pilots and character inspector | Core systems | partly built | ACC-05, CHR-12, CHR-13, SKL-02, CLN-03, SHP-03 |
| 84 | SHP-04 | Saved fittings | Core systems | partly built | SHP-03, CRP-03, CRP-10 |
| 85 | SHP-05 | Module grouping | Core systems | partly built | SHP-03 |
| 86 | SHP-10 | Repair | Core systems | partly built | SHP-01, CHR-13 |
| 87 | SHP-13 | Ship SKINs | Core systems | partly built | SHP-01, FND-06 |
| 88 | SHP-14 | SKINR | Core systems | partly built | SHP-13, FND-09, FND-06, COM-05, CLN-01 |
| 89 | SKL-03 | Skill books | Core systems | partly built | SKL-01, CHR-13 |
| 90 | SKL-04 | Alpha training cap | Core systems | partly built | SKL-02, ACC-03 |
| 91 | SKL-05 | Free skill points | Core systems | partly built | SKL-01, SKL-02, SKL-04 |
| 92 | SKL-06 | Skill injectors and extractors | Core systems | partly built | SKL-02, SKL-04 |
| 93 | SKL-08 | Expert systems | Core systems | partly built | SKL-02, SKL-04, FND-09 |
| 94 | SKL-09 | Skill plans and certificates | Core systems | built | SKL-01, FND-06 |
| 95 | SKL-10 | Skill history | Core systems | verified | SKL-02 |
| 96 | SPC-01 | Scenes and the ballpark | Core systems | partly built | FND-08, FND-09 |
| 97 | CMB-01 | Targeting | Core systems | partly built | SPC-01, SHP-02 |
| 98 | CMB-07 | Electronic warfare | Core systems | partly built | CMB-01 |
| 99 | CMB-08 | Capacitor warfare | Core systems | partly built | CMB-01 |
| 100 | CMB-09 | Remote assistance | Core systems | partly built | CMB-01 |
| 101 | NAV-04 | Personal bookmarks | Core systems | partly built | SPC-01 |
| 102 | NAV-05 | Shared bookmark folders | Core systems | partly built | NAV-04, CRP-11 |
| 103 | NPC-01 | NPC spawning | Core systems | partly built | SPC-01 |
| 104 | EXP-01 | Dungeons | Core systems | partly built | SPC-01, NPC-01 |
| 105 | FW-02 | Complexes and victory points | Core systems | on hold | FW-01, EXP-01, RWD-06, CHR-08 |
| 106 | FW-03 | Warzone control | Core systems | partly built | FW-01, FW-02, NAV-01, FND-06, RWD-06 |
| 107 | FW-05 | Pirate insurgencies | Core systems | partly built | FW-03, EXP-01, RWD-06 |
| 108 | GM-03 | Dungeon editor | Core systems | not started | EXP-01 |
| 109 | NPC-05 | Ambient NPCs | Core systems | partly built | NPC-01 |
| 110 | POS-01 | Control towers | Core systems | partly built | SPC-01, CRP-01 |
| 111 | SHP-06 | Module activation and cycles | Core systems | partly built | SHP-03, SHP-05, SPC-01 |
| 112 | CMB-02 | Turrets | Core systems | partly built | CMB-01, SHP-06 |
| 113 | CMB-03 | Missiles | Core systems | partly built | CMB-01, SHP-06 |
| 114 | CMB-05 | Drones | Core systems | partly built | SHP-06, CMB-01 |
| 115 | CMB-10 | Command bursts | Core systems | partly built | SHP-06, FLT-01 |
| 116 | CMB-15 | Breacher pods | Core systems | partly built | CMB-03 |
| 117 | NPC-02 | NPC behaviour | Core systems | partly built | NPC-01, CMB-02 |
| 118 | CHR-07 | Security status | Core systems | partly built | CHR-01, NPC-02 |
| 119 | LAW-01 | Crimewatch flags and timers | Core systems | partly built | CMB-01, CHR-07 |
| 120 | LAW-02 | Limited engagements and duels | Core systems | partly built | LAW-01, CHR-09, FND-09 |
| 121 | LAW-03 | CONCORD response | Core systems | partly built | LAW-01, NPC-02 |
| 122 | LAW-04 | Faction police | Core systems | partly built | CHR-07, NPC-02 |
| 123 | LAW-08 | Customs inspection | Core systems | partly built | LAW-01, NPC-02, FND-04, CHR-08, CHR-13, INV-01, INV-02 |
| 124 | LAW-10 | Faction navy response | Core systems | not started | CHR-08, FW-01, FW-05, LAW-01, LAW-04, NPC-02 |
| 125 | NPC-03 | Faction behaviours | Core systems | partly built | NPC-02, CHR-08 |
| 126 | SHP-07 | Overheating | Core systems | partly built | SHP-06, SHP-02, SHP-10 |
| 127 | SHP-09 | Ship holds and transfers | Core systems | partly built | SHP-01, SPC-01, FLT-01, CRP-02 |
| 128 | CLN-06 | In-space recloning | Core systems | not started | CLN-04, CLN-05, FLT-01, SHP-06, SHP-09 |
| 129 | SPC-02 | Undock and dock | Core systems | partly built | SPC-01, SHP-01 |
| 130 | SPC-03 | Piloting | Core systems | partly built | SPC-01 |
| 131 | SPC-04 | Warp | Core systems | partly built | SPC-03 |
| 132 | CMB-12 | Interdiction | Core systems | partly built | SPC-04, FW-05 |
| 133 | CMB-14 | Siege, triage and bastion modes | Core systems | partly built | SHP-06, LAW-01, SPC-04 |
| 134 | FLT-02 | Fleet warp and broadcasts | Core systems | partly built | FLT-01, SPC-04 |
| 135 | SPC-05 | Stargate jumps | Core systems | partly built | SPC-04 |
| 136 | SPC-06 | Grids and visibility | Core systems | built | SPC-01 |
| 137 | CMB-13 | Cloaking | Core systems | partly built | SPC-06 |
| 138 | SPC-07 | Time dilation | Core systems | partly built | SPC-01, FND-09 |
| 139 | SPC-08 | Celestials | Core systems | built | SPC-01 |
| 140 | MIN-01 | Mining cycles | Core systems | partly built | SHP-06, SPC-08, SHP-02, INV-01, CMB-10 |
| 141 | MIN-02 | Belts and ore sites | Core systems | partly built | SPC-08, MIN-01, SPC-04, NAV-01, FND-09, SPC-01 |
| 142 | SPC-09 | Capital jump drives | Core systems | partly built | SPC-05, CMB-01, FLT-01 |
| 143 | SPC-10 | Jettison, wrecks and salvage | Core systems | partly built | SPC-01, INV-01, LAW-01, INV-02, SHP-06, FLT-01, CRP-02, LAW-02, SHP-01 |
| 144 | CMB-04 | Damage and destruction | Core systems | partly built | CMB-02, CMB-03, SPC-10, SHP-09, CLN-05 |
| 145 | CMB-06 | Fighters | Core systems | partly built | CMB-05, CMB-04 |
| 146 | CMB-11 | Area weapons | Core systems | partly built | CMB-04, CMB-03, CMB-08, CMB-14 |
| 147 | LAW-05 | Killmails | Core systems | partly built | CMB-04, FND-04 |
| 148 | LAW-06 | Kill rights | Core systems | partly built | LAW-01, LAW-05, FND-04, CHR-13, COM-05 |
| 149 | LAW-07 | Player bounties | Core systems | built | LAW-05, CHR-13, FLT-01 |
| 150 | LAW-09 | Gate and station sentries | Core systems | not started | LAW-01, CHR-07, NPC-02, SPC-08, CMB-06 |
| 151 | NPC-04 | NPC bounties | Core systems | partly built | NPC-02, CHR-13, LAW-05, CRP-04, FLT-01, FND-09 |
| 152 | SHP-15 | Ship kill counter | Core systems | built | SHP-01, INV-03, LAW-05 |
| 153 | SPC-11 | Deployables | Core systems | partly built | SPC-01, INV-02, SPC-09 |
| 154 | SPC-12 | Shipcasters | Core systems | partly built | SPC-05, SPC-08, FND-09, FW-01, FW-03, FW-05, RWD-06 |
| 155 | SPC-13 | Restricted stargates | Core systems | partly built | SPC-05 |
| 156 | SPC-14 | Zarzakh gravity hazard | Core systems | not started | SPC-06, SPC-12, SPC-13, CMB-04 |
| 157 | SPC-15 | Warp vector items | Core systems | not started | SPC-04, INV-01 |
| 158 | SPC-16 | Tactical movement modules | Core systems | partly built | SPC-04, SHP-06, CMB-01, SPC-10 |
| 159 | SPC-17 | Stargate holograms | Core systems | not started | SPC-05, NAV-03, FW-03 |
| 160 | STN-01 | Station services and info | Core systems | partly built | CHR-02 |
| 161 | STN-02 | Station guests | Core systems | built | STN-01 |
| 162 | STN-03 | Station taxes by standing | Core systems | partly built | STN-01, CHR-08 |
| 163 | MKT-01 | Market orders | Core systems | partly built | CHR-13, INV-01, STN-03 |
| 164 | MKT-02 | Market history and prices | Core systems | partly built | MKT-01 |
| 165 | INV-04 | Asset browser | Core systems | partly built | INV-01, MKT-02 |
| 166 | STR-01 | Deployment and anchoring | Core systems | partly built | SPC-01, CRP-01, CRP-03 |
| 167 | SOV-01 | Sovereignty hubs and claims | Core systems | partly built | STR-01, CRP-10, CRP-11, FND-06 |
| 168 | SOV-02 | Hub upgrades | Core systems | partly built | SOV-01, FND-06 |
| 169 | STR-02 | Docking and tethering | Core systems | partly built | STR-01, SPC-02, CRP-11 |
| 170 | GM-05 | Operator toolkit | Core systems | partly built | GM-01, INV-01, CHR-13, SKL-02, SPC-05, STR-02 |
| 171 | STR-03 | Service modules and fuel | Core systems | partly built | STR-01, SHP-03 |
| 172 | STR-04 | Access profiles and settings | Core systems | partly built | STR-02, STR-03, CRP-11 |
| 173 | IND-02 | Facilities and cost indices | Core systems | partly built | NAV-01, STR-03, MKT-02, STN-03, STR-04, IND-01, CRP-05, FND-09 |
| 174 | POS-02 | Starbase modules | Core systems | partly built | POS-01, IND-02, CMB-01, INV-01 |
| 175 | SHP-08 | Tactical modes | Core systems | partly built | SHP-01, SHP-02, SHP-06, STR-02, STR-04 |
| 176 | SHP-11 | Insurance | Core systems | partly built | SHP-01, CHR-13, INV-03, MKT-02, FND-09, LAW-03, CMB-04, CRP-04, CRP-05, STR-04 |
| 177 | SHP-12 | Self-destruct and eject | Core systems | partly built | SHP-01, FND-09, LAW-05, LAW-01, SHP-11, CLN-05, CMB-04 |
| 178 | SHP-16 | Fitting in space | Core systems | partly built | SHP-03, SHP-06, SHP-09, POS-02, SPC-11, LAW-01 |
| 179 | STR-05 | Vulnerability and reinforcement | Core systems | partly built | STR-01, STR-03, CMB-04, LAW-01 |
| 180 | STR-08 | Jump bridges | Core systems | partly built | STR-03, SPC-05, STR-04, SOV-01, SOV-02 |
| 181 | NAV-02 | Route planning and autopilot | Core systems | built | NAV-01, SPC-05, NAV-03, SPC-04, SPC-13, STR-08 |
| 182 | EXP-02 | Anomalies and signatures | Core systems | partly built | EXP-01, MIN-02, NAV-02, FW-03, FW-05 |
| 183 | AGT-09 | Agency | Core systems | partly built | AGT-01, EXP-02, EXP-01 |
| 184 | EXP-03 | Probe scanning | Core systems | partly built | EXP-02, SHP-06 |
| 185 | STR-12 | Structure combat | Core systems | partly built | STR-03, CMB-02, STR-04 |
| 186 | NPC-07 | Pirate strongholds | Core systems | not started | NPC-02, EXP-01, EXP-03, AGT-09, CMB-04, CHR-13, NPC-04, NPC-05, STR-12, LAW-05, SPC-10, CHR-08 |
| 187 | NPC-06 | Blood Raider shipyard | Core systems | not started | NPC-07, STR-05, EXP-01, NPC-05, CHR-07, STR-12, LAW-05 |
| 188 | CRP-06 | Offices | Economy and territory | partly built | CRP-05, FND-09 |
| 189 | CRP-08 | Bills | Economy and territory | partly built | CRP-04, FND-09 |
| 190 | CRP-09 | Corporation projects | Economy and territory | partly built | CRP-04, FND-06, LAW-05 |
| 191 | CRP-13 | Member tracking and audit | Economy and territory | partly built | CRP-03, LAW-05 |
| 192 | IND-03 | Manufacturing | Economy and territory | partly built | IND-01, IND-02, INV-01, FND-09, CRP-04, CRP-05, CHR-13, SKL-02, CLN-03, SHP-02, MKT-02 |
| 193 | IND-04 | Research and copying | Economy and territory | partly built | IND-03, IND-01, IND-02, INV-05 |
| 194 | IND-05 | Invention | Economy and territory | built | IND-04, IND-01, IND-02, IND-03 |
| 195 | IND-06 | Reactions | Economy and territory | partly built | IND-03, STR-03, IND-01, IND-02 |
| 196 | MIN-04 | Survey scanning | Economy and territory | built | MIN-02, MIN-01, MKT-02 |
| 197 | MIN-05 | Moon mining | Economy and territory | partly built | STR-01, MIN-01, STR-03, STR-04, COM-06, STR-12, NPC-01 |
| 198 | MIN-03 | Mining ledgers | Economy and territory | partly built | MIN-01, MIN-05, MKT-02, CRP-03 |
| 199 | MIN-06 | Compression | Economy and territory | partly built | MIN-01, FLT-01, CRP-05, STR-03, STR-04 |
| 200 | MIN-07 | Reprocessing | Economy and territory | partly built | INV-01, STN-03, MKT-02, CRP-05, STR-03, STR-04, SHP-02, SKL-02, CLN-03, CHR-08, CHR-13, FND-07, CRP-04 |
| 201 | MIN-08 | Moon resources and survey probes | Economy and territory | partly built | FND-07, FND-09, SPC-08, SHP-06, MIN-05 |
| 202 | MIN-09 | Industrial cores and PANIC | Economy and territory | partly built | SHP-06, MIN-01, MIN-06, CMB-05, CMB-10, CMB-14, FLT-01, LAW-01 |
| 203 | MIN-10 | Starter mining sites | Economy and territory | not started | MIN-02, MIN-01, EXP-01, NPC-05 |
| 204 | MKT-03 | Direct trade | Economy and territory | partly built | INV-01, CHR-13 |
| 205 | MKT-04 | Item exchange contracts | Economy and territory | partly built | INV-05, CHR-13 |
| 206 | MKT-05 | Auction contracts | Economy and territory | partly built | MKT-04, FND-09 |
| 207 | MKT-06 | Courier contracts | Economy and territory | partly built | MKT-04 |
| 208 | MKT-07 | Market seeding | Economy and territory | partly built | MKT-01, MKT-02, FND-07, INV-01, IND-01 |
| 209 | PI-01 | Colonies | Economy and territory | partly built | SPC-08 |
| 210 | PI-02 | Resource scanning | Economy and territory | partly built | PI-01 |
| 211 | PI-03 | Extraction | Economy and territory | partly built | PI-02 |
| 212 | PI-04 | Production | Economy and territory | partly built | PI-01 |
| 213 | PI-05 | Launches, customs offices and skyhooks | Economy and territory | partly built | PI-01 |
| 214 | POS-03 | Starbase reinforcement | Economy and territory | partly built | POS-01, POS-02, CMB-04 |
| 215 | SOV-03 | Capture campaigns | Economy and territory | partly built | SOV-01, FND-09 |
| 216 | SOV-04 | Development indices | Economy and territory | partly built | SOV-01, NPC-04, MIN-01 |
| 217 | SOV-05 | Skyhooks and raids | Economy and territory | partly built | SOV-01, SOV-02, PI-05, FND-06, CRP-11, INV-01, CRP-04 |
| 218 | SOV-06 | Encounter surveillance system | Economy and territory | partly built | NPC-04, FND-09, EXP-01 |
| 219 | SOV-07 | Mercenary dens | Economy and territory | partly built | SOV-01, SOV-05, FND-06, ACC-03, SKL-02, EXP-01 |
| 220 | STR-07 | Deliveries | Economy and territory | partly built | STR-03, LAW-01, INV-01, CRP-05, STR-02, COM-05 |
| 221 | STR-09 | Cyno beacons and jammers | Economy and territory | partly built | STR-03, SPC-09, STR-04, STR-01, SOV-02 |
| 222 | STR-10 | Directory and guests | Economy and territory | partly built | STR-02, STR-04, CRP-11, STR-03, STR-05, NAV-01 |
| 223 | STR-06 | Asset safety | Economy and territory | partly built | STR-05, FND-09, STR-02, STR-04, STR-10, INV-04, MKT-02, CHR-13, CHR-14 |
| 224 | IND-07 | Job management | Economy and territory | partly built | IND-03, FND-09, IND-04, IND-05, IND-06, STR-03, STR-06 |
| 225 | STR-11 | Structure paintwork | Economy and territory | built | STR-01, FND-06 |
| 226 | WAR-01 | War declarations | Economy and territory | partly built | CRP-10, CRP-04, STR-05, CRP-07 |
| 227 | WAR-02 | Allies and mutual wars | Economy and territory | partly built | WAR-01 |
| 228 | WAR-03 | War negotiation and peace | Economy and territory | partly built | WAR-01 |
| 229 | WAR-04 | War reports | Economy and territory | partly built | WAR-01, LAW-05 |
| 230 | AGT-02 | Mission offers | PvE content and events | partly built | AGT-01, CHR-08, COM-05 |
| 231 | AGT-03 | Mission content | PvE content and events | partly built | AGT-02, EXP-01 |
| 232 | AGT-04 | Mission rewards | PvE content and events | partly built | AGT-03, RWD-06 |
| 233 | AGT-05 | Storylines and epic arcs | PvE content and events | on hold | AGT-04, CHR-08, COM-05 |
| 234 | AGT-06 | Research and locator agents | PvE content and events | partly built | AGT-01, ACC-03, CHR-08, CHR-13, INV-01, COM-05 |
| 235 | AGT-07 | New player experience | PvE content and events | partly built | AGT-03, MKT-01, MKT-07 |
| 236 | AGT-08 | Aura guidance and operations | PvE content and events | on hold | AGT-07, FND-06, EXP-01 |
| 237 | AGT-11 | COSMOS agents and constellations | PvE content and events | on hold | AGT-02, AGT-03, EXP-01, EXP-02, INV-01, CHR-08, NPC-01, NPC-04 |
| 238 | AGT-12 | Data centre and circle agents | PvE content and events | not started | AGT-01, AGT-02, AGT-03, CHR-08, INV-01, EXP-01, NPC-02 |
| 239 | AGT-15 | Security missions | PvE content and events | on hold | AGT-02, AGT-03, AGT-04, EXP-01, NPC-02, NPC-04, FND-12 |
| 240 | AGT-13 | Special mission families | PvE content and events | on hold | AGT-02, AGT-03, AGT-04, AGT-15, CHR-07, EXP-01, NPC-02, NPC-04 |
| 241 | AGT-19 | Storyline missions | PvE content and events | on hold | AGT-02, AGT-03, AGT-04, AGT-05, AGT-15, EXP-01, NPC-02, SPC-10, FND-12 |
| 242 | EVT-02 | World events and tales | PvE content and events | not started | EXP-01 |
| 243 | EVT-03 | Homefront operations | PvE content and events | not started | EXP-01, SHP-06, NPC-03 |
| 244 | EVT-04 | Resource wars | PvE content and events | not started | EXP-01, RWD-06 |
| 245 | EVT-06 | HyperNet raffles | PvE content and events | partly built | INV-05, CHR-13, COM-05 |
| 246 | EVT-07 | Freelance projects | PvE content and events | partly built | CRP-09, CRP-06, CRP-11, STR-04, SKL-02, INV-01, FND-06, COM-03 |
| 247 | EVT-12 | Item traders | PvE content and events | not started | INV-01, CHR-13, SPC-08 |
| 248 | EXP-04 | Directional scanner | PvE content and events | partly built | SPC-06 |
| 249 | EXP-05 | Hacking | PvE content and events | partly built | EXP-02 |
| 250 | AGT-16 | Career agent chains | PvE content and events | on hold | AGT-02, AGT-03, AGT-04, AGT-07, EXP-01, EXP-03, EXP-05, IND-03, MIN-01, SPC-10 |
| 251 | AGT-17 | Data centre certificate stories | PvE content and events | on hold | AGT-02, AGT-03, AGT-12, CHR-08, INV-01, EXP-01, EXP-05, NPC-02 |
| 252 | AGT-18 | Epic arc missions | PvE content and events | on hold | AGT-03, AGT-04, AGT-05, EXP-01, EXP-02, EXP-05, NPC-02, MIN-01, SPC-10, FND-12 |
| 253 | EVT-01 | Incursions | PvE content and events | on hold | EXP-01, EXP-05, NPC-03, RWD-06, FND-12 |
| 254 | EVT-11 | Campaign activities | PvE content and events | on hold | EXP-01, EXP-02, EXP-05, FW-03, MIN-02, MIN-07, LAW-01 |
| 255 | EXP-06 | Escalations | PvE content and events | partly built | EXP-01 |
| 256 | EXP-07 | Wormholes | PvE content and events | partly built | EXP-02, SPC-05 |
| 257 | EXP-08 | Wormhole space | PvE content and events | partly built | EXP-07, NPC-03 |
| 258 | EXP-09 | Filament travel | PvE content and events | partly built | SPC-05, SHP-09, SOV-05 |
| 259 | EXP-10 | Abyssal deadspace | PvE content and events | not started | EXP-01, NPC-03 |
| 260 | EXP-11 | PvP filaments | PvE content and events | partly built | EXP-09 |
| 261 | EXP-12 | Rogue analysis beacons | PvE content and events | not started | SPC-10, SPC-11, SOV-05, NAV-01, NPC-01, NPC-02, NPC-04, FND-12 |
| 262 | EXP-13 | Pochven encounters | PvE content and events | not started | EXP-01, EXP-02, EXP-05, NPC-02, NPC-03, CHR-08, FLT-01 |
| 263 | EXP-14 | Metaliminal storms | PvE content and events | not started | NAV-01, EXP-02, SHP-02, CMB-13, FND-09 |
| 264 | EXP-15 | Jove Observatories | PvE content and events | partly built | EXP-01, EXP-07, NPC-03, SOV-03 |
| 265 | EXP-16 | Ghost sites and Sleeper Caches | PvE content and events | partly built | EXP-01, EXP-02, EXP-05, NPC-03 |
| 266 | EXP-17 | Rated complexes | PvE content and events | partly built | EXP-01, EXP-02, EXP-06, NPC-01, FND-12 |
| 267 | EXP-18 | Sovereignty exploration sites | PvE content and events | not started | SOV-02, EXP-02, EXP-03, EXP-05, EXP-06 |
| 268 | EXP-19 | AEGIS capital component sites | PvE content and events | not started | EXP-01, EXP-02, EXP-05, EXP-06, NPC-02 |
| 269 | EXP-20 | SCC Secure Key Storage | PvE content and events | not started | EXP-01, EXP-02, EXP-05, NPC-02, SOV-06 |
| 270 | EXP-21 | Data and relic sites | PvE content and events | partly built | EXP-01, EXP-02, EXP-05, FND-12 |
| 271 | EXP-22 | Crisis sites | PvE content and events | not started | EXP-01, EXP-02, EXP-05, NPC-02, SPC-10, CMB-09, FLT-01 |
| 272 | EXP-23 | Sleeper sites | PvE content and events | partly built | EXP-01, EXP-02, EXP-07, EXP-21, NPC-02, NPC-03, SPC-10, FND-12 |
| 273 | EXP-24 | Booster material sites | PvE content and events | not started | EXP-01, EXP-02, EXP-05, EXP-21, NPC-02, FND-12 |
| 274 | EXP-25 | Combat relic sites | PvE content and events | not started | EXP-01, EXP-02, EXP-05, EXP-21, NPC-02, FND-12 |
| 275 | EXP-26 | Besieged Covert Research Facility | PvE content and events | not started | EXP-01, EXP-02, NPC-02, FND-12 |
| 276 | EXP-27 | Deepflow Rifts | PvE content and events | not started | EXP-01, EXP-02, EXP-03, SPC-10, SPC-16, NPC-02, CHR-08, FLT-01 |
| 277 | EXP-28 | Victory system sites | PvE content and events | not started | EXP-01, EXP-02, EXP-08, NPC-02, NPC-03, CHR-08, FLT-01, FND-12 |
| 278 | EXP-29 | Landmark sites | PvE content and events | not started | EXP-01, EXP-02, NPC-01, NPC-02, SPC-08, FND-12 |
| 279 | EXP-30 | Dungeon music | PvE content and events | not started | EXP-01, FW-02, FND-12 |
| 280 | FW-04 | Militia ranks and rewards | PvE content and events | partly built | FW-01, RWD-06, LAW-05, CHR-08, SHP-11, CRP-04 |
| 281 | FW-06 | Advantage objectives | PvE content and events | on hold | FW-01, FW-02, FW-03, EXP-02, EXP-05, SPC-11, NPC-02, RWD-06 |
| 282 | RWD-05 | Reward delivery | PvE content and events | partly built | INV-01, ACC-03, CHR-13, SKL-07, RWD-06 |
| 283 | EVT-05 | Seasons and seasonal events | PvE content and events | partly built | RWD-05, ACC-03, MIN-01, COM-05 |
| 284 | EVT-08 | Project Discovery | PvE content and events | partly built | RWD-05, ACC-03, CHR-13, SKL-02, SKL-07, CRP-04 |
| 285 | RWD-01 | Login campaigns | PvE content and events | partly built | RWD-05, ACC-03, ACC-01, FND-06 |
| 286 | RWD-03 | Achievements and milestones | PvE content and events | partly built | RWD-05, FND-06, CHR-11, ACC-03, NAV-04, CLN-01 |
| 287 | EVT-10 | Military campaigns | PvE content and events | on hold | FND-06, FW-03, AGT-04, RWD-03, RWD-05, RWD-06, EVT-12 |
| 288 | RWD-04 | Career program | PvE content and events | partly built | RWD-03, RWD-05 |
| 289 | RWD-07 | PLEX vault | PvE content and events | partly built | INV-01, FND-06, CRP-09 |
| 290 | RWD-02 | Daily goals and EverMarks | PvE content and events | partly built | RWD-05, RWD-06, FND-06, ACC-03, SPC-05, RWD-07, CRP-04, COM-05 |
| 291 | AGT-10 | Paragon missions | PvE content and events | not started | AGT-02, AGT-04, RWD-02, RWD-06, ACC-03, INV-01 |
| 292 | AGT-14 | Opportunities window | PvE content and events | built | AGT-02, AGT-09, CRP-09, EVT-07, EXP-02, EXP-06, FND-06, RWD-02 |
| 293 | RWD-08 | New Eden Store | PvE content and events | partly built | RWD-07, RWD-05, FND-06, ACC-03, COM-05 |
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
