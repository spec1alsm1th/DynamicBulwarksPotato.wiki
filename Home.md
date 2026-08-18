# Dynamic Bulwarks – FDFk Edition

> **Based on [DynamicBulwarks](https://github.com/Omnomios/DynamicBulwarks) by [Omnomios](https://github.com/Omnomios) & Hilltop. All credit for the original mission goes to them.**

This is the **FDFk** community fork of the classic ArmA 3 cooperative wave-defense mission **Dynamic Bulwarks**. The fork is maintained by the spec1alsm1th / samuliel / tvkamara group and builds on top of the original with targeted improvements — primarily better AI behaviour via LAMBS Danger FSM integration, faction-appropriate air assets, and various gameplay fixes.

---

## Table of Contents

| Page | Description |
|------|-------------|
| [[Home]] | This page – overview and quick-start |
| [[Changelog]] | Full summary of all changes made in the FDFk fork |
| [[In-Game Guide]] | How to play, use support items, build, and score points |
| [[Testing Guide]] | How to test side missions and supports, and gather debug logs for bug reports |

---

## What is Dynamic Bulwarks?

Dynamic Bulwarks is a **multiplayer co-op survival / wave-defense** mission for ArmA 3. Players spawn at a dynamically selected location on the map and must defend a central **Bulwark** structure against escalating waves of hostile AI. Between waves players can scavenge loot, purchase defensive structures, call in support assets, and upgrade their loadouts.

---

## FDFk Fork – Key Highlights

- **LAMBS Danger FSM integration** – Spawned AI groups now use randomised tactical behaviour (stealth, CQB clearing, hunting, rushing, or vanilla) instead of default ArmA pathfinding.
- **Full faction system** – `HOSTILE_FACTION` selects the enemy faction: Vanilla, CUP, RHS, Apex, Contact, Western Sahara, Global Mobilization, S.O.G. Prairie Fire, CSLA Iron Curtain.
- **Separate loot and enemy gear pools** *(v1.1.0)* – `LOOT_FACTION` (**Lootable Weapons & Gear**) now controls only what players can find in the world, while the new `ENEMY_GEAR_FACTION` (**Enemy Weapons, Gear & Vehicles**) sets where enemy infantry and vehicles come from — with per-faction options for CUP (Takistani/Russian/ChDKZ) and RHS (AFRF/USAF/GREF/SAF). The two are independent, so Finnish world loot alongside RHS Russian enemies is a single lobby choice.
- **Enemies keep their default loadouts** *(v1.1.0)* – Enemies are no longer re-armed from the loot pool, so an AT soldier keeps his launcher and a machinegunner his MG. Set **Randomize Hostile Weapons** to Yes for the old mixed-weapons behaviour.
- **Independent friendly faction** – A separate `FRIENDLY_FACTION` param picks the faction used for paratroop and land support reinforcements, so friendlies no longer have to match the enemy's mod. Selecting **Northern Fronts Cold War** fields Finnish Defence Forces (summer, 1980 + 1988) alongside the players — for example FDF defending against RHS Russians. Defectors deliberately stay tied to the enemy faction.
- **Faction-appropriate air waves** – The original IDAP UAV drone wave has been replaced with attack helicopters that match the active enemy faction (e.g. PAVN Mi-2 for SOG Prairie Fire, Mi-24 for other factions). Supply drops and paratroopers also use faction-matched transport aircraft.
- **Admin bulwark position picker** – Before the mission starts, the server host can click anywhere on the map to choose where the Bulwark spawns.
- **Faction-consistent mortar units** – Per-faction hardcoded mortar fallbacks ensure correct unit classnames across all supported mod factions.
- **Special wave missions** – Three optional side missions selectable as lobby parameters: **Hostage Rescue** (one player captured, others must free them), **Airborne Assault** (all enemies arrive by parachute from transport helicopters), and **Bomb Defusal** (defuse a satchel charge before it detonates).
- **Enemy optics** – Enemy infantry have a scaling chance (25–75%) of spawning with rifle optics from wave 10 onward.
- **ToolKits in Bulwark param** – Lobby parameter (0–8) that places ToolKits in the Bulwark box at mission start for players to collect (required for bomb defusal and vehicle repair). Engineer role slots always receive one on respawn automatically.
- **Fall damage re-enabled** – Removed an earlier override that accidentally disabled fall damage.
- **Various upstream fixes** – Inherited bugfixes from the original Omnomios/DynamicBulwarks repository.

---

## Required Mods

| Mod | Required / Optional | Notes |
|-----|--------------------|---------|
| CBA_A3 | **Required** | Community Base Addons |
| LAMBS_Danger FSM | **Required** for AI behaviours | Falls back to vanilla AI if absent |
| SOG Prairie Fire (CDLC) | Optional | Enables PAVN faction air assets |
| CUP Units / Vehicles | Optional | Enables CUP faction air & mortar assets |
| RHS (AFRF / USAF) | Optional | Enables RHS faction assets |
| Northern Fronts Cold War | Optional | Enables the Finnish Defence Forces **Friendly Faction** option |
| Military Aviation | Optional | C-160 Transall for FDF supply drops and paratroops; falls back to an Mi-8 if absent |

---

## Quick Start

1. Subscribe to **CBA_A3** and **LAMBS_Danger** on the Steam Workshop.
2. Load the mission from the **Multiplayer Mission Browser** – search for *"Dynamic Bulwarks – FDFk Edition"*.
3. Adjust mission parameters in the lobby (difficulty, respawn tickets, starting gear, etc.).
4. Survive as many waves as possible. See [[In-Game Guide]] for gameplay tips.

---

## Credits

| Role | Person / Group |
|------|----------------|
| Original mission design | Omnomios & Hilltop |
| Original repository | [Omnomios/DynamicBulwarks](https://github.com/Omnomios/DynamicBulwarks) |
| LAMBS taskCreep integration | panzerpotato |
| FDFk fork maintenance | spec1alsm1th, samuliel |
