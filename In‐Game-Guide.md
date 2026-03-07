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
| **Starter MediKits** | Number of medikits each player spawns with |
| **Day Time From / To** | Randomised time-of-day range for the mission |
| **Friendly Fire** | Enable or disable friendly fire |
| **Score: Kill / Hit / Damage** | Configure base point values |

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
| 2500 | Static HMG | Heavy weapons emplacement |
| 3000 | Small Bunker | Fortified position |
| 4500 | Pillbox | Heavy fortification |
| 6000 | Guard Tower | High vantage point |
| 9500 | Modular Bunker | Top-tier fortification |

> AI is blocked from walking through purchased objects - channel enemies into kill zones with walls and barricades.

---

## Support Items

| Price (pts) | Item | Effect |
|-------------|------|--------|
| 800 | Recon UAV | Scouts and marks enemy positions |
| 1680 | Emergency Teleport | Instantly teleports a player to safety |
| 1950 | Paratroopers | Drops allied infantry to assist |
| 3850 | Missile CAS | Air strike on a target area |
| 4220 | Mine Cluster Shell | Deploys a minefield via artillery |
| 4690 | Rage Stimpack | Combat stimulant for players |
| 5930 | Mind Control Gas | Turns enemies against each other |
| 6666 | ARMAKART TM | Secret fun support |
| 7500 | Predator Drone | Persistent armed drone vs. hostiles |

---

## Scoring System

| Action | Points |
|--------|--------|
| Kill | `SCORE_KILL` (lobby configurable) |
| Hit (non-lethal) | `SCORE_HIT` (lobby configurable) |
| Damage dealt | Proportional to `SCORE_DAMAGE_BASE` |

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

Faction classes can be reconfigured in `editMe.sqf` to match your mod loadout.

---

## AI Behaviour (LAMBS)

Each spawned enemy group is randomly assigned one of five tactical behaviors:

| Behavior | Chance | Description |
|----------|--------|-------------|
| **taskCreep** | 20% | Stealth approach; holds fire until ~40 m; adjusts stance by terrain |
| **taskCQB** | 20% | Building clearing; room-by-room assault toward the Bulwark |
| **taskHunt** | 20% | Player-tracking with flares; slower but methodical |
| **taskRush** | 20% | Full-speed aggressive assault on player positions |
| **Vanilla** | 20% | Standard ArmA 3 AI - no LAMBS modification |

Falls back to vanilla AI automatically if LAMBS_Danger is not loaded.

**Required mods:** [LAMBS_Danger FSM](https://steamcommunity.com/sharedfiles/filedetails/?id=1858075458) + [CBA_A3](https://steamcommunity.com/sharedfiles/filedetails/?id=450814997)

---

## Respawn & Revive

- Players respawn after a configurable timer.
- Each player has a set number of respawn tickets.
- Players with medikits can revive downed teammates.
- Each player spawns with configurable starter medikits.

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

**Economy:**
- Armoured vehicle kills give 4x point multipliers - prioritise them.
- Save for the Guard Tower (6000) or Modular Bunker (9500) for late-game dominance.
