# In-Game Guide

Everything you need to know to play **Dynamic Bulwarks – FDFk Edition**.

---

## Table of Contents

- [Lobby & Parameters](#lobby--parameters)
- [Mission Flow](#mission-flow)
- [Loot System](#loot-system)
- [Building Defences](#building-defences)
- [Support Items](#support-items)
- [Scoring System](#scoring-system)
- [Enemy Waves](#enemy-waves)
- [AI Behaviour (LAMBS)](#ai-behaviour-lambs)
- [Respawn & Revive](#respawn--revive)
- [Tips & Tactics](#tips--tactics)

---

## Lobby & Parameters

Before the mission starts, the host can adjust the following parameters in the **multiplayer lobby**:

| Parameter | Effect |
|-----------|--------|
| **Hostile Multiplier** | Scales the number of enemies per wave |
| **Hostile Team Multiplier** | Adds extra units per connected player |
| **Pistol Hostiles** | Wave number at which enemies stop using pistols only |
| **Bulwark Radius** | Size of the defence zone |
| **Bulwark Min Size** | Minimum floor area for the chosen spawn building |
| **Bulwark Land Ratio** | Land density filter around the spawn |
| **Loot House Density** | Minimum number of buildings required in the area |
| **Loot House Distribution** | Every Nth house spawns loot |
| **Loot Room Distribution** | Every Nth room position within that house spawns loot |
| **Supply Drop Radius** | Radius for supply drop items |
| **Paratroop Count** | Number of paratroopers in the paraDrop support |
| **Respawn Time** | Seconds before a dead player can respawn |
| **Respawn Tickets** | Number of respawn tickets per player |
| **Player Start Weapon** | Toggle starting weapon on/off |
| **Player Start Map** | Toggle starting with a map item |
| **Player Start NVG** | Toggle starting with night-vision goggles |
| **Starter MediKits** | Number of medikits each player spawns with |
| **Day Time From / To** | Randomised time-of-day range for the mission |
| **Friendly Fire** | Enable or disable friendly fire |
| **Score: Kill / Hit / Damage** | Configure base point values |

---

## Mission Flow

1. **Spawn** – All players spawn on or near the Bulwark location (a specific building on the map, configurable).
2. **Preparation Phase** – Use the time between waves to loot buildings, buy defences, and purchase support assets.
3. **Wave Attack** – Hostile AI attacks the Bulwark area. Defend until all enemies are eliminated.
4. **Repeat** – Waves escalate in difficulty. Enemies escalate through three tiers (see [Enemy Waves](#enemy-waves)).
5. **Game Over** – The mission ends if the Bulwark objective is destroyed or all players are out of respawn tickets.

---

## Loot System

Loot spawns automatically in buildings around the Bulwark area at mission start and after each wave.

### Loot Categories

| Category | Contents |
|----------|----------|
| **Weapons** | All weapons from loaded mods (minus blacklist) |
| **Apparel** | Clothing and vests |
| **Items** | Optics, attachments, and general items |
| **Explosives** | Mines, grenades, charges |
| **Storage** | Backpacks |

### Loot Blacklist
Some items are excluded from the loot pool to prevent exploit or gameplay issues:
- CSAT UAV designators and backpacks (would count as hostile units)
- IR grenades (to avoid confusion with hostile markers)

### Loot Whitelist Mode
Server admins can configure `LOOT_WHITELIST_MODE` in `editMe.sqf`:
- `0` = Off (all items can spawn)
- `1` = Only whitelisted items spawn
- `2` = Whitelisted items are added to normal loot (increases chance)

---

## Building Defences

Spend points earned from kills to purchase defensive structures. Access the **build menu** at the Bulwark.

### Available Build Items

| Price (pts) | Item | Notes |
|-------------|------|-------|
| 25 | Long Plank (8m) | Basic platform |
| 50 | Junk Barricade | Low cover |
| 75 | Small Ramp (1m) | Elevation access |
| 85 | Flat Triangle (1m) | Floor panel |
| 100 | Short Sandbag Wall | Cover |
| 150 | Sandbag Barricade (with hole) | Firing position |
| 180 | Concrete Shelter | Hard cover |
| 200 | Concrete Walkway | Platform |
| 250 | Tall Concrete Wall | Tall hard cover |
| 260 | Portable Light | Illumination |
| 300 | Long Concrete Wall | Extended barrier |
| 400 | Large Ramp | Vehicle/player ramp |
| 500 | Bunker Block | Fortification |
| 500 | H Barrier | Blast wall |
| 750 | Ladder | Vertical access |
| 800 | Storage Box (small) | Equipment storage |
| 950 | Stairs | Vertical access |
| 1000 | Halogen Lamp | Illumination |
| 1000 | Double H Barrier | Extended blast wall |
| 1000 | Concrete Platform | Flat fortified area |
| 1200 | Storage Box (large) | Equipment storage |
| 2500 | Static HMG | Heavy weapons emplacement |
| 3000 | Small Bunker | Fortified position |
| 4500 | Pillbox | Heavy fortification |
| 6000 | Guard Tower | High vantage point |
| 9500 | Modular Bunker | Top-tier fortification |

> **Tip:** AI is prevented from walking through purchased objects — use barricades and walls to channel enemy movement into kill zones.

---

## Support Items

Purchase support abilities using earned points. Access the **support menu** at the Bulwark.

| Price (pts) | Support Item | Effect |
|-------------|--------------|--------|
| 800 | Recon UAV | Scouts the area, marking enemy positions |
| 1680 | Emergency Teleport | Instantly teleports a player to safety |
| 1950 | Paratroopers | Drops allied paratroopers to assist with the defence |
| 3850 | Missile CAS | Air strike on a designated target area |
| 4220 | Mine Cluster Shell | Deploys a minefield via artillery shell |
| 4690 | Rage Stimpack | Combat stimulant for players |
| 5930 | Mind Control Gas | Area-effect gas that turns enemies against each other |
| 6666 | ARMAKART TM | Secret fun support |
| 7500 | Predator Drone | Persistent armed drone that engages hostiles |

> **Note:** Paratroopers use `List_NATO` class by default. The Predator Drone has been fixed to not self-destruct too early.

---

## Scoring System

Points are earned during combat and used to buy defences and supports.

### Point Sources

| Action | Points |
|--------|--------|
| Kill | `SCORE_KILL` (configurable in lobby) |
| Hit (non-lethal) | `SCORE_HIT` (configurable) |
| Damage dealt | `SCORE_DAMAGE_BASE` proportional to % damage |
| Random Box spin | Costs 950 pts |

### Kill Point Multipliers

| Enemy Type | Multiplier |
|------------|------------|
| Wave 1 enemies (Bandits) | 0.75x |
| Wave 2+ enemies (OPFOR) | 1.0x |
| Wave 3+ enemies (Viper) | 1.5x |
| Armed vehicles | 2.0x |
| Armoured vehicles | 4.0x |

---

## Enemy Waves

Hostile factions escalate as wave count increases:

| Wave | Hostile Faction | Notes |
|------|-----------------|-------|
| Wave 0–4 | Bandits (`List_Bandits`) | Light infantry, some with pistols early on |
| Wave 5–9 | OPFOR (`List_OPFOR`) | Regular military infantry |
| Wave 10+ | Viper (`List_Viper`) | Elite special forces |
| Special waves | Armed cars, armour | Appear at configurable intervals |
| Special waves | **Attack helicopters** | Faction-appropriate air assault (FDFk addition) |
| Special waves | Mortars | Faction-appropriate mortar crews (FDFk fixed) |

> The exact wave faction classes (`List_Bandits`, `List_OPFOR`, `List_Viper`, etc.) can be reconfigured in `editMe.sqf` to suit mod loadouts.

---

## AI Behaviour (LAMBS)

This FDFk edition integrates the **LAMBS Danger FSM** mod for more realistic and challenging AI tactics.

Each spawned enemy group is randomly assigned **one of five tactical behaviors**:

| Behavior | Chance | Description |
|----------|--------|-------------|
| **taskCreep** | 20% | Stealthy approach; AI crouches/goes prone by distance; holds fire until within ~40 m |
| **taskCQB** | 20% | Room-by-room building clearing; targets the bulwark position at 150 m radius |
| **taskHunt** | 20% | Deliberate player-tracking; uses flares; slower but methodical |
| **taskRush** | 20% | Full-speed aggressive assault directly at player positions |
| **Vanilla** | 20% | Standard ArmA 3 AI — no LAMBS modification |

**If LAMBS_Danger is not installed**, all groups fall back to vanilla ArmA AI automatically — no errors.

> **Requires:** [LAMBS_Danger FSM](https://steamcommunity.com/sharedfiles/filedetails/?id=1858075458) and [CBA_A3](https://steamcommunity.com/sharedfiles/filedetails/?id=450814997) on the Steam Workshop.

---

## Respawn & Revive

- Players respawn after a configurable timer (`RESPAWN_TIME`).
- Each player has a set number of **respawn tickets** (`RESPAWN_TICKETS`).
- The mission uses the **Counter** respawn template with a revive mode.
- Players with medikits can **revive** downed teammates (standard ArmA 3 revive system).
- Each player spawns with a configurable number of starter medikits (`BULWARK_MEDIKITS`).

---

## Tips & Tactics

### General
- **Loot early.** Before the first wave hits, spread out and search nearby buildings for weapons and ammo.
- **Pool points.** Coordinate with teammates to buy high-value structures like the Pillbox or Guard Tower together.
- **Channel the enemy.** Use walls and barricades to funnel AI into tight corridors where they are easy to kill.

### Dealing with LAMBS AI
- **taskRush groups** will sprint directly at you — lay down suppression and use explosives in chokepoints.
- **taskCreep groups** will be nearly invisible until close — watch for flanking movement, use the Recon UAV to spot them.
- **taskCQB groups** will try to enter and clear the Bulwark building — set up interior firing positions and deny entry corridors.
- **taskHunt groups** will use flares to track you at night — switch off lights and use NVGs to your advantage.

### Air Threats
- Attack helicopter waves (FDFk addition) are announced as **"ATTACK HELICOPTERS! Incoming air attack!"**
- Use the **Missile CAS** or **Predator Drone** support to engage air threats quickly.
- Stay under cover — helicopters engage with rockets and cannon fire.

### Economy
- Kill armoured vehicles for **4x point multipliers** — prioritise them for a scoring boost.
- The **Random Box** (950 pts) gives random items; use it between waves if you have spare points.
- Save up for the **Guard Tower (6000 pts)** or **Modular Bunker (9500 pts)** for late-game dominance.
