# Changelog

This page documents all changes made in the **FDFk fork** of Dynamic Bulwarks on top of the original mission by Omnomios & Hilltop. Changes are listed newest-first.

> For the original mission's history, see [Omnomios/DynamicBulwarks](https://github.com/Omnomios/DynamicBulwarks).

---

## FDFk Changes

### [Mar 7, 2026] Replace drone wave with faction-appropriate attack helicopters; fix mortar faction units
**Commit:** `6e6c47c` | **Authors:** samuliel, claude

#### Air Wave Overhaul
- Replaced the **IDAP UAV drone attack wave** with **faction-appropriate attack helicopters** via a new `hostiles/spawnHelicopterWave.sqf` file.
- **SOG Prairie Fire** maps use PAVN Mi-2 armed variants (`vn_o_air_mi2_04_xx`).
- All other factions use matching attack helicopters (CUP Mi-24, RHS Mi-24, Apex CSAT Pacific, GM East German Mi-2, CSLA Mi-24, etc.).
- Helicopter classnames are verified via `isClass` with `CfgVehicles` scan fallback to avoid errors with missing mods.
- Notification text updated to **"ATTACK HELICOPTERS! Incoming air attack!"**.
- Removed IDAP drone spawning from `spawnSquad.sqf`.

#### Mortar Faction Fixes
- Added per-faction hardcoded mortar fallback in `hostiles/lists.sqf` for all factions, in case the `artilleryAmmo` config scan finds nothing.
- Confirmed working classnames: `Contact I_F_Mortar_01_F`, `CUP CUP_O_2b14_82mm_RU`, `RHS rhs_2b14_82mm_msv`, `SOG PF vn_o_vc_static_mortar_type53`.
- Added faction-specific ammo fallbacks in `specMortar.sqf` (VN, RHS, CUP).

#### Other
- Added `.gitignore` entry to exclude the `.claude/` AI session memory folder.

---

### [Feb 16, 2026] Fix: Re-enable fall damage
**Commit:** `86bf953` | **Author:** spec1alsm1th

- Removed an override that had **accidentally disabled fall damage** for players.
- Fall damage now works as per standard ArmA 3 rules.

---

### [Feb 16, 2026] Expand LAMBS integration with randomized tactical behaviors
**Commit:** `ed5c89a` | **Author:** spec1alsm1th

Replaces the single `taskCreep` implementation with a **randomized LAMBS Danger FSM tactical behavior system**.

#### Five Behavior Types (each ~20% chance per group)

| Behavior | Description |
|----------|-------------|
| **taskCreep** | Stealthy approach; adjusts stance by terrain/distance; holds fire until ~40 m |
| **taskCQB** | Building clearing operations; methodical room-by-room assault |
| **taskHunt** | Deliberate tracking with flare coordination; slower methodical approach |
| **taskRush** | Aggressive rushing attack; full speed assault on player positions |
| **Vanilla** | No LAMBS behavior; uses standard ArmA AI movement and combat |

#### Implementation Details
- Each spawned group is randomly assigned one of the five behaviors.
- All LAMBS tasks configured with parameters based on nkenny's documentation.
- `taskCQB` targets the bulwark position with a 150 m search radius.
- `taskCreep`, `taskHunt`, and `taskRush` use player-tracking with appropriate ranges.
- Gracefully falls back to vanilla behavior if `LAMBS_Danger` mod is not present.

**Requires:** LAMBS_Danger FSM mod and CBA_A3.

---

### [Feb 12, 2026] Add LAMBS taskCreep integration to wave spawning
**Commit:** `0dae4a7` | **Author:** panzerpotato

Initial LAMBS integration — adds `taskCreep` tactical behavior to all spawned AI groups.

- AI groups now use **tactical creeping / stalking behavior**.
- Stance dynamically adjusted based on terrain and distance.
- Holds fire until close range (~40 m) or when discovered.
- Creates **ambush-style tactical gameplay**.
- Gracefully falls back to vanilla behavior if LAMBS mod not loaded.
- Parameters: tracking radius 600 m, update cycle 20 s, only targets players (PvE focused).

**Requires:** LAMBS_Danger FSM mod and CBA_A3.

---

## Inherited Upstream Fixes (from Omnomios/DynamicBulwarks)

The FDFk fork is based on the upstream `master` branch and includes all fixes up to commit `8778abe` (Feb 21, 2021). Notable upstream fixes include:

| Date | Fix |
|------|-----|
| Feb 21, 2021 | Fixed case mismatch of functions references |
| Jul 2, 2019 | Fix: Turning off "Find Support Satellite" stops loot spawning |
| Jun 30, 2019 | Fix: Support Satellites not being cleaned up on dedicated server |
| Jun 30, 2019 | Fix: AI walking through player-built objects |
| Jun 30, 2019 | Added Friendly Fire parameter |
| Jun 30, 2019 | Build item balancing |
| Jun 28, 2019 | Lowered AI aiming speed |
| Jun 28, 2019 | Medikit revive changes |
| Jun 25, 2019 | Support Satellite updates (enabled by default) |
| Jun 25, 2019 | Added vehicle lists to editMe.sqf |
| Jun 24, 2019 | Fixed exploit: multiple loot points by spamming space |
| Jun 24, 2019 | Added remote explosive charges to loot pool |
| Jun 24, 2019 | Added grenades to loot pool |
| Jun 23, 2019 | Fix Predator Drone being destroyed too soon |
