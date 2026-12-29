# Game Demos — Charles Humble

Showcase for two games in development. Live site: https://chumble93.github.io/game-demos/

## N.O.R.T.O.N.

Unity co-op multiplayer FPS for 1–8 players. A rogue network AI has turned a robot army against you. Each level is one of its nodes, defended by escalating waves and a boss; kill the boss and that node goes offline. Difficulty grows with time survived, and every run makes you stronger through XP level-ups, resources and permanent Credit upgrades.

In the game now:

- Co-op for 1–8 players over Unity Relay with join codes; solo play hosts itself
- Waves that escalate every 15 seconds with no difficulty ceiling, scaled by player count
- Three ground nodes (scrapyard, factory, power plant), each ending in a boss fight
- The Scrap Reaver boss, and the Assault Mech mini-boss with lock-on and charge-up telegraphs
- Timed floor hazards, bonus loot from mini-boss and Heavy-tier kills, and node-clear resource rewards
- A ship ending, space flight through an asteroid field with four relay stations, and an on-foot Core Arena with the two-form core boss
- Blaster, shotgun, launcher, melee stick with block, five grenade types and a jetpack
- Level-up upgrades, a permanent Credit shop, a local top-10 leaderboard, and a crosshair hitmarker

Art: Bipedal Assault Mech v7, Heavy Damaged Assault Mech v5, N.O.R.T.O.N. v6.6 Heavy Boss Mech v2 (in `assets/`).

## Borrowed Time

Asymmetric survival game, rebuilt in the Kilonova / Starforge engine (C++20, DirectX 12). One survivor is hunted by one killer. The survivor wins by leaving the map; the killer wins when the survivor is dead. A session runs three rounds: Mall, Night Market, Warehouse.

In the game now:

- Three maps in a fixed session order, with the score carried across rounds
- Calm, Shaken and Dead statuses; hide spots, doors, stairs and contact hazards
- A killer with a sight cone and hearing
- Survivor abilities on Q: Flash, Disrupt, Decoy and Surge, chosen with `--ability=`
- Killer Dread, chain-reaction hazard rules with warning cues, and a versioned career save
- Minimap, status screen tint, HUD readouts and a saved best session score

No art yet.

## Downloads

No playable builds are posted yet. Playable builds will be posted under [Releases](https://github.com/Chumble93/game-demos/releases).
