# In-Game Guide

Everything you need to know to play **Dynamic Bulwarks – FDFk Edition**.

---

## Lobby & Parameters

Before the mission starts, the host can adjust the following parameters in the multiplayer lobby:

| Parameter | Effect |
|-----------|--------|
| **Hostile Multiplier** | Scales the number of enemies per wave |
| **Hostile Team Multiplier** | Adds extra units per connected player |
| **Pistol Hostiles** | Wave at which enemies stop using pistols only |
| **Bulwark Radius** | Size of the defence zone |
| **Bulwark Min Size** | Minimum floor area for the chosen spawn building |
| **Loot House Density** | Minimum buildings required in the area |
| **Loot House Distribution** | Every Nth house spawns loot |
| **Loot Room Distribution** | Every Nth room within a house spawns loot |
| **Supply Drop Radius** | Radius for supply drop items |
| **Paratroop Count** | Number of paratroopers in the paraDrop support |
| **Respawn Time** | Seconds before a dead player can respawn |
| **Respawn Tickets** | Number of respawn tickets per player |
| **Player Start Weapon** | Toggle starting weapon on/off |
| **Player Start NVG** | Toggle starting with night-vision goggles |
| **Player Start Map & Compass** | Give every player a map and compass on spawn |
| **Starter MediKits** | Number of medikits each player spawns with |
| **Time of Day** | Mission start time: Morning/Day/Afternoon/Evening/Night/Random |
| **Weather** | Mission weather: Clear/Overcast/Rainy/Foggy/Storm/Random |
| **Friendly Fire** | Enable or disable friendly fire |
| **LAMBS AI Behaviour** | Sets enemy squad tactics: Off / Random (20% each incl. vanilla) / CQB / Creep / Hunt / Rush. Requires [LAMBS Danger FSM](https://steamcommunity.com/sharedfiles/filedetails/?id=1858075458) + CBA_A3. Falls back to vanilla AI if mods are absent. |
| **SIGINT Jammer** | Enable the Jammer side mission (wave 10+): enemy jammer disables the support menu until it is destroyed. |
| **VIP Extraction** | Enable the VIP Extraction side mission (wave 10+): rescue a stranded friendly officer and escort them back to the Bulwark. |
| **Ammunition Heist** | Enable the Ammo Heist side mission (wave 10+): steal an enemy supply truck and drive it back for a persistent ammo cache. |
| **Score: Kill / Hit / Damage** | Configure base point values |
| **Enemy Faction** | Selects enemy unit faction (Vanilla/CUP/RHS/Apex/Contact/WS/GM/SOG PF/CSLA) |
| **Friendly Faction** | Selects the faction used for paratroop and land support reinforcements. "Match enemy faction" (default) uses the friendly side of whatever **Enemy Faction** is set to; "Northern Fronts Cold War" spawns Finnish Defence Forces instead. Does not affect defectors. |
| **Lootable Weapons & Gear** | *(v1.1.0, was "Weapon, Gear & Vehicle Faction")* Filters the loot players can find in the world. "Match enemy faction" auto-syncs with Enemy Faction. "Northern Fronts CW" makes all world loot Finnish — pair it with Enemy Faction = RHS and Friendly Faction = Northern Fronts Cold War. Since v1.1.0 this **only** affects world loot; enemy equipment has its own parameter. |
| **Enemy Weapons, Gear & Vehicles** | *(new in v1.1.0)* Which faction the enemy infantry and vehicles are drawn from, independently of the loot pool. Options: Match enemy faction (default), All loaded content, Vanilla + official DLC, CUP (all / Takistani / Russian / ChDKZ), RHS (all / AFRF / USAF / GREF / SAF), Global Mobilization, S.O.G. Prairie Fire, CSLA Iron Curtain, Northern Fronts CW. Left at the default it behaves exactly as before. Note that when set to a specific faction it, not **Enemy Faction**, decides which infantry spawn — Enemy Faction still governs enemy air and artillery. |
| **Randomize Hostile Weapons** | *(default changed to No in v1.1.0)* When Yes, each enemy's primary weapon is replaced with a random one from the **loot** pool. Leave it at No to keep vanilla role loadouts — AT soldiers with launchers, machinegunners with MGs. |
| **Down Time** | Time between waves (0 s – 5 min, in 15-second increments) |
| **Hostile Wave: Airborne Assault** | Enable airborne assault special waves (enemies arrive by parachute) |
| **Hostile Wave: Hostage Rescue** | Enable hostage rescue special waves (one player taken captive) |
| **Hostage Timer** | Time limit for hostage rescue (3/5/7 min or off) |
| **Hostile Wave: Bomb Defusal** | Enable bomb defusal special waves (defuse a satchel charge) |
| **Bomb Timer** | Time limit for bomb defusal (3/5/7 min) |
| **ToolKits in Bulwark** | Number of ToolKits placed in the Bulwark box at mission start (0–8). Players collect from the box. Engineer role always receives one on respawn regardless of this setting. Enables bomb defusal and vehicle repair. |

---

## Mission Flow

1. **Spawn** - All players spawn on or near the Bulwark location.
2. **Preparation Phase** - Loot buildings, buy defences, purchase support assets.
3. **Wave Attack** - Hostile AI attacks the Bulwark area. Defend until all enemies are eliminated.
4. **Repeat** - Waves escalate through three enemy tiers.
5. **Game Over** - Ends if the Bulwark is destroyed or all players are out of tickets.

---

## Loot System

Loot spawns automatically in buildings around the Bulwark area.

| Category | Contents |
|----------|----------|
| **Weapons** | All weapons from loaded mods (minus blacklist) |
| **Apparel** | Clothing and vests |
| **Items** | Optics, attachments, misc items |
| **Explosives** | Mines, grenades, charges |
| **Storage** | Backpacks |

**Loot Blacklist:** CSAT UAV designators/backpacks and IR grenades are excluded by default.

**Loot Whitelist Mode** (configurable in `editMe.sqf`):
- `0` = Off (all items spawn)
- `1` = Only whitelisted items spawn
- `2` = Whitelisted items added to existing loot pool

---

## Building Defences

Spend earned points to purchase defensive structures at the build menu.

| Price (pts) | Item | Notes |
|-------------|------|-------|
| 25 | Long Plank (8m) | Basic platform |
| 50 | Junk Barricade | Low cover |
| 100 | Short Sandbag Wall | Cover |
| 150 | Sandbag Barricade (hole) | Firing position |
| 180 | Concrete Shelter | Hard cover |
| 250 | Tall Concrete Wall | Tall hard cover |
| 300 | Long Concrete Wall | Extended barrier |
| 500 | Bunker Block / H Barrier | Fortification / Blast wall |
| 750 | Ladder | Vertical access |
| 800 | Storage Box (small) | Equipment storage |
| 2500 | Static HMG | Heavy weapons emplacement — faction-appropriate model |
| 3000 | Small Bunker | Fortified position |
| 4500 | Pillbox | Heavy fortification |
| 6000 | Guard Tower | High vantage point |
| 9500 | Modular Bunker | Top-tier fortification |

> AI is blocked from walking through purchased objects - channel enemies into kill zones with walls and barricades.

---

## Support Items

| Price (pts) | Item | Effect |
|-------------|------|--------|
| 800 | Recon Flight | Observation aircraft flies over target area and marks enemy contacts for 25 seconds |
| 1680 | Emergency Teleport | Instantly teleports a player to safety |
| 1950 | Paratroopers | Drops allied infantry to assist |
| 2500 | Land Forces | Spawns a friendly infantry squad that advances to the bulwark |
| 3500 | Artillery Barrage | Off-map mortar fires 8 rounds on a clicked target |
| 3850 | Missile CAS | Air strike (missiles) on a target area |
| 4220 | Mine Cluster Shell | Deploys a minefield via artillery |
| 4690 | Rage Stimpack | Combat stimulant for players |
| 5000 | Tank Support | Spawns a faction-appropriate friendly tank that advances to the bulwark |
| 5500 | Bomb Strike | Faction-appropriate bomber drops cluster bombs on a clicked target |
| Free | Skip Wave | Kills all remaining enemies and vehicles, ending the current wave immediately. Announces the triggering player to all. |

---

## Scoring System

| Action | Points |
|--------|--------|
| Kill | `SCORE_KILL` (lobby configurable) |
| Hit (non-lethal) | `SCORE_HIT + (SCORE_DAMAGE_BASE × damage)`, capped at `SCORE_KILL` per hit |
| Damage dealt | Scales with `SCORE_DAMAGE_BASE` but a single hit can never award more than one kill's worth of points |

**Kill point multipliers by enemy type:**

| Enemy | Multiplier |
|-------|------------|
| Wave 1 (Bandits) | 0.75x |
| Wave 2+ (OPFOR) | 1.0x |
| Wave 3+ (Viper) | 1.5x |
| Armed vehicles | 2.0x |
| Armoured vehicles | 4.0x |

---

## Enemy Waves

| Wave | Faction | Notes |
|------|---------|-------|
| 0-4 | Bandits | Light infantry, pistols only early on |
| 5-9 | OPFOR | Regular military infantry |
| 10+ | Viper | Elite special forces |
| Special | Armed cars, armour | High-value kill bonus |
| Special | **Attack helicopters** | FDFk addition - faction-matched air assets |
| Special | Mortars | FDFk fixed - correct faction classnames |
| Special | **Airborne Assault** | All enemies arrive by parachute from transport helicopters (param-enabled) |
| Special | **Hostage Rescue** | One player teleported and captured; others must rescue them (param-enabled) |
| Special | **Bomb Defusal** | A satchel charge is planted inside the bulwark; defuse it before it detonates (param-enabled) |
| Special | **SIGINT Jammer** | Enemy jammer disables support menu; destroy it to restore access — reinforcements called if guards wiped (param-enabled) |
| Special | **VIP Extraction** | Stranded friendly officer must be located, revived (5s proximity), and escorted back alive — +150 pts each on success (param-enabled) |
| Special | **Ammunition Heist** | Enemy supply truck parked 200–400m out with guards; steal it and drive it to the Bulwark for an ammo cache — +100 pts each (param-enabled) |
| Random (10+) | **Enemy Helicopter Attack** | Faction-appropriate EAST Mi-2 attacks the bulwark (~30% chance per wave) |
| Random (10+) | **Enemy Indirect Fire** | 3 rounds fired at the bulwark with scatter (~30% chance per wave). SOG PF: H12 107mm rockets. All others: faction-appropriate mortar. |

Faction classes can be reconfigured in `editMe.sqf` to match your mod loadout.

---

## Side Missions

Side missions are special waves that replace a normal enemy assault. They are selected randomly from the wave pool once wave 10 is reached. Each side mission must be enabled individually in the lobby parameters before it can appear.

All side missions run alongside the main wave — regular enemies still spawn unless otherwise noted.

---

### Airborne Assault
**Lobby param:** Hostile Wave: Airborne Assault | **Unlocks:** Wave 10+

All infantry for the wave arrives by parachute from faction-appropriate transport helicopters instead of marching in from the perimeter. Multiple helicopter passes drop soldiers across the area.

- Vehicles and armour still arrive by ground.
- Paratroopers scatter widely — cover the perimeter or use Recon Flight to spot landings early.
- Set up defences before the wave starts rather than chasing spawns.

---

### Hostage Rescue
**Lobby param:** Hostile Wave: Hostage Rescue | **Unlocks:** Wave 10+

A random player is teleported out of the Bulwark and held captive at a marked location. The remaining team must fight to their position and rescue them.

- Hostage location is marked on the map immediately.
- **Rescue:** stand within **5 m** of the hostage continuously for **5 seconds** — a progress hint counts up.
- Once rescued the hostage runs back toward the Bulwark on their own; keep them alive.
- An optional timer can be set in the lobby — if it expires, a guard executes the hostage.
- Staying within 50 m of the hostage after rescue earns bonus points.

---

### Bomb Defusal
**Lobby param:** Hostile Wave: Bomb Defusal | **Unlocks:** Wave 10+

An enemy satchel charge is planted inside the Bulwark perimeter, guarded by 6–8 soldiers. Players must neutralise the guards and defuse the bomb before it detonates.

- Bomb location is marked on the map with a red **BOMB** marker.
- **Defuse:** any player with a **ToolKit** must stand within **5 m** of the bomb for **10 uninterrupted seconds**.
- Countdown warnings broadcast at 30-second intervals and a final 20-second warning.
- If the timer expires the bomb detonates, dealing heavy blast damage to the Bulwark and nearby players.
- Stock the Bulwark box with ToolKits via the **ToolKits in Bulwark** lobby param, or rely on the **Engineer** role slots which always receive one on respawn.

---

### SIGINT Jammer
**Lobby param:** SIGINT Jammer | **Unlocks:** Wave 10+

An enemy signal jammer is deployed 100–250 m from the Bulwark, protected by a guard detail. While the jammer is active the **entire support menu is locked** — no supports can be purchased or used.

- Jammer location is shown as a red **JAMMER AREA** search ellipse (120 m radius) on the map — players must locate the satellite dish prop within the marked area.
- Destroy the jammer (sustained fire or explosives) to restore the support menu.
- If all guards are killed before the jammer is destroyed, enemy reinforcements arrive every **120 seconds** until it falls.
- Players within **150 m** of the jammer when it is destroyed earn **+75 pts**.

---

### VIP Extraction
**Lobby param:** VIP Extraction | **Unlocks:** Wave 10+

A stranded friendly officer is located 150–350 m from the Bulwark, immobile and unarmed, with an enemy guard detail closing in.

- VIP location is marked on the map. The VIP officer uses a faction-appropriate classname matching the active **Enemy Faction** setting.
- **Revive:** stand within **5 m** of the VIP continuously for **5 seconds** — no ToolKit required.
- Once revived the VIP moves toward the Bulwark under their own power — escort them and keep them alive.
- The VIP counts as WEST side — avoid grenades and area fire near them.
- All players earn **+150 pts** on successful extraction.

---

### Ammunition Heist
**Lobby param:** Ammunition Heist | **Unlocks:** Wave 10+

An enemy supply truck is parked 200–400 m from the Bulwark with a guard detail. Steal the truck and drive it back to win a persistent ammo cache for the rest of the mission.

- Truck and guard positions are marked on the map with an orange **SUPPLY TRUCK** marker.
- Guards are counted as part of the wave — the wave **cannot end** until all guards are dead.
- Once guards are cleared, any player can enter the truck and drive it back — no interaction needed.
- Drive within the **Bulwark Radius** of the Bulwark to complete the heist.
- Success: a filled ammo crate spawns in place of the truck and persists for the remainder of the mission. All players earn **+100 pts**.
- If the truck is destroyed before retrieval the heist fails — no ammo cache.

---

## AI Behaviour (LAMBS)

Enemy squad tactics can be configured via the **LAMBS AI Behaviour** lobby parameter. Each spawned squad is assigned a single tactical behaviour for the duration of the wave.

**Required mods:** [LAMBS Danger FSM](https://steamcommunity.com/sharedfiles/filedetails/?id=1858075458) + [CBA_A3](https://steamcommunity.com/sharedfiles/filedetails/?id=450814997)

> If the mods are not loaded the setting is ignored and vanilla ArmA 3 AI runs as normal.

| Parameter value | Behaviour | Description |
|-----------------|-----------|-------------|
| **Off** | Vanilla | Standard ArmA 3 AI — no LAMBS modification |
| **Random** | Mixed | Each squad rolls randomly: 20% chance of each behaviour including vanilla |
| **CQB** | taskCQB | Building clearing; room-by-room assault toward the Bulwark |
| **Creep** | taskCreep | Stealth approach; holds fire until ~40 m; adjusts stance by terrain |
| **Hunt** | taskHunt | Player-tracking with flares; slower but methodical |
| **Rush** | taskRush | Full-speed aggressive assault on player positions |

---

## Respawn & Revive

- Players respawn after a configurable timer.
- Each player has a set number of respawn tickets.
- A helper can revive a downed teammate by transferring a **Medikit** into the downed player's inventory (uniform, vest, or backpack). The Medikit is consumed on revive.
- Each player spawns with configurable starter medikits.
- **Self-revive:** if you are downed and have a Medikit anywhere in your inventory (uniform, vest, or backpack), you will automatically revive within ~10 seconds and the Medikit is consumed.

---

## Tips & Tactics

**General:**
- Loot buildings before the first wave for weapons and ammo.
- Pool points with teammates for high-value structures (Pillbox, Guard Tower).
- Use walls and barricades to funnel enemies into kill zones.

**LAMBS AI:**
- **taskRush:** Lay down suppression and use explosives in chokepoints.
- **taskCreep:** Hard to spot - use the Recon UAV and watch flanks.
- **taskCQB:** Defend building interiors, deny entry corridors.
- **taskHunt:** Uses flares at night - NVGs and darkness are your friends.

**Air Threats (FDFk):**
- Helicopter waves announced as "ATTACK HELICOPTERS! Incoming air attack!"
- Use Missile CAS or Predator Drone to engage air threats.
- Stay under hard cover during helicopter runs.

**Airborne Assault (FDFk):**
- All infantry arrives by parachute — set up defences before the wave rather than chasing spawns.
- Vehicles and armour still arrive from ground; watch for those while dealing with paratroopers.
- Paratroopers scatter widely — spread out to cover the perimeter or use the Recon UAV to spot landings.

**Hostage Rescue (FDFk):**
- The hostage's location is marked on the map — move fast, especially if a timer is active.
- Guards are watching the hostage but won't immediately charge — flanking and silenced weapons work well.
- If the timer runs out, a guard executes the hostage. Stay within 50 m of the hostage after rescue for bonus points.
- The rescued player respawns normally; a ToolKit is available from the Bulwark box if the host has stocked them.

**Bomb Defusal (FDFk):**
- The bomb is guarded by 6–8 EAST soldiers — clear them before attempting defusal.
- Any player with a **ToolKit** standing within 5 m of the bomb for **10 uninterrupted seconds** defuses it.
- Use the **ToolKits in Bulwark** lobby param to stock the box, or rely on **Engineer** role slots which always get one on respawn.
- If the timer expires, a satchel charge detonates — expect full blast damage to the bulwark and nearby players.
- Countdown warnings broadcast at 30-second intervals and a final 20-second warning.

**Enemy Helicopter Attack & Indirect Fire (wave 10+):**
- Both events are random — no guaranteed trigger each wave (~30% each).
- "ENEMY HELICOPTER!" → take cover in buildings; use Missile CAS or Predator Drone to down the Mi-2.
- "INCOMING ROCKETS!" (SOG PF) or "INCOMING MORTAR FIRE!" (other factions) → move immediately; 3 rounds scatter ±35 m around the bulwark.
- Indirect fire delay is 20–60 s after wave start; helicopter attack delay is 30–90 s.

**SIGINT Jammer (FDFk):**
- Support menu is completely locked until the jammer is destroyed — prioritise it early in the wave.
- The jammer location is shown as a red **JAMMER AREA** search ellipse; search within it to find the satellite dish prop.
- If all guards die without the jammer falling, enemy reinforcements spawn every 120 seconds.
- The jammer is a satellite dish prop — sustained fire or explosives destroy it quickly.
- Players within 150 m of the jammer when it is destroyed earn 75 bonus points.

**VIP Extraction (FDFk):**
- VIP marker appears on map — split the team: some hold the wave while others push to extract.
- Stand within 5m of the VIP continuously for 5 seconds to revive them (no ToolKit needed).
- Once revived, the VIP runs toward the Bulwark — cover their flanks, enemies will engage them.
- VIP counts as WEST side — do not grenade the area near them.

**Ammunition Heist (FDFk):**
- Guard kills count toward the wave — the wave cannot end until they are dead.
- Once guards are clear, anyone can enter the truck and drive it back — no interaction needed.
- Keep the truck moving: it only takes light fire to destroy. Clear a path first.
- The delivered ammo cache persists for the rest of the mission — stock up between waves.

**Artillery Barrage / Bomb Strike supports:**
- Both require clicking a target in the world (not sky) — aimed at sky returns the support item.
- Artillery Barrage fires an off-map mortar; effective against clustered infantry.
- Bomb Strike uses a bomber with cluster munitions; wider area effect but more expensive.

**Economy:**
- Armoured vehicle kills give 4x point multipliers — prioritise them.
- Save for the Guard Tower (6000) or Modular Bunker (9500) for late-game dominance.
