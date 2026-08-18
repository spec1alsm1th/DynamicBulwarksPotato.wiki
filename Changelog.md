# Changelog

This page documents all changes made in the **FDFk fork** of Dynamic Bulwarks on top of the original mission by Omnomios & Hilltop. Changes are listed newest-first.

> For the original mission's history, see [Omnomios/DynamicBulwarks](https://github.com/Omnomios/DynamicBulwarks).

---

## FDFk Changes

### [Aug 18, 2026] v1.1.1 — empty loot pools and unverified faction classnames
**Commit:** 86131b6 | **Tag:** `v1.1.1` | **Authors:** samuliel, claude

Found by auditing the server RPT logs rather than by play test.

#### Loot weapon and apparel pools could end up empty
`loot/lists.sqf` already fell back to an unfiltered scan when a loot faction produced no **backpacks** or no **explosives**, but weapons and apparel were missed. Choosing a loot faction whose mod is not installed left those pools empty, and `selectRandom` on an empty array returns `nil`, so every loot spawn in every building threw. The 2026-08-14 log carried **444** `Undefined variable: _weapon` plus **217** `_clothes` errors from `loot/spawnLoot.sqf`.

- `loot/lists.sqf`: if `List_Primaries + List_Secondaries + List_Launchers` is empty after filtering, rescan `CfgWeapons` unfiltered. Same for hats/uniforms/vests/glasses. Both log the fallback and resulting counts.

#### Faction lookups used classnames that do not exist
Verified by extracting the installed mod PBOs and converting their configs — not guessed:

- **CUP has no `CUP_O_TK` faction at all.** `cup_creatures_people_military_taki.pbo` ships no `CfgGroups`, so the Takistani *army* has no group entries. The old test failed silently and every CUP game fell through to the CfgVehicles prefix scan. Now tries `CUP_O_TK` → `CUP_O_TK_MILITIA` → `CUP_O_TK_INS`.
- **The CUP US faction is `CUP_B_US_Army`**, not `CUP_B_US`, so `List_NATO` was also empty on CUP games.
- **RHS SAF east faction is `rhssaf_faction_army_opfor`**; `rhssaf_faction_army` is Independent, and `rhssaf_faction_airforce` does not exist.
- `ENEMY_GEAR_FACTION` now falls back to the same `_scanInfantryBySide` prefix scan `HOSTILE_FACTION` uses, so a wrong or changed faction name degrades to a working unit list instead of the parameter silently doing nothing.

> **Still unverifiable:** S.O.G. Prairie Fire is a Creator DLC shipping encrypted `.ebo` files that no extractor or CfgConvert can read, so its `CfgGroups` names remain unknown. `"DynBulwarks: SOG Prairie Fire CfgGroups not found"` will keep appearing in the RPT on every start — harmless, since the `vn_o_` prefix scan behind it has been producing correct PAVN/VC units all along. Global Mobilization and CSLA are in the same position.

---

### [Aug 18, 2026] v1.1.0 — loot and enemy gear pools split
**Commit:** 775bc56 | **Tags:** `v1.1.0`, `bulwark-fdk-2026.08.18` | **Authors:** samuliel, claude

Requested by Keimo. The old **Weapon, Gear & Vehicle Faction** parameter did three jobs at once: it filtered world loot, filtered enemy vehicles, *and* re-armed enemies from the loot pool. Splitting it apart makes each choice independent.

#### `LOOT_FACTION` → "Lootable Weapons & Gear"
Retitled and narrowed to a single job: what players can find in the world. Values unchanged, default still 7 ("Match enemy faction"). The `(enemies keep own weapons)` suffix on option 8 is gone because that is now true of every option.

#### New `ENEMY_GEAR_FACTION` — "Enemy Weapons, Gear & Vehicles"
Sets which faction enemy infantry and vehicles come from, independently of the loot pool. 16 options: Match enemy faction (default), All loaded content, Vanilla + official DLC, CUP (all / Takistani / Russian / ChDKZ), RHS (all / AFRF / USAF / GREF / SAF), Global Mobilization, S.O.G. Prairie Fire, CSLA Iron Curtain, Northern Fronts CW.

- **Units** come from the chosen faction's `CfgGroups` entry, so every unit keeps its own config loadout — this is what preserves role kit.
- **Vehicles** are filtered by classname prefix at mod level. Per-faction options match the config `faction` property instead, because CUP encodes faction as a classname *suffix* on vehicles (`CUP_O_T55_TKA`) where a prefix test would fail. A per-faction filter matching nothing falls back to the mod-level prefix filter.
- Left at the default, behaviour is identical to before.

> **Overlap to be aware of:** with a specific enemy gear faction selected, `HOSTILE_FACTION` no longer decides which infantry spawn. It continues to drive enemy air and artillery assets.

#### Enemies keep their default loadouts
The loot-driven re-arm is **removed entirely** from `spawnInfantry.sqf`, `spawnSquad.sqf`, `airborneWave.sqf` and `specSwticharooWave.sqf`, and the `LOOT_REARM_ENEMIES` global is gone. An AT soldier keeps his launcher, a machinegunner his MG.

`RANDOM_WEAPONS` now defaults to **No** for the same reason — it randomised primaries independently and would otherwise defeat the point. Set it to Yes for the old mixed-weapons behaviour; note it draws from the **loot** pool, not the enemy gear pool.

#### `FRIENDLY_FACTION` kept
Keimo asked for it to be removed, but it is not a loot parameter — it is what makes friendly paratroops Finnish and puts the C-160 Transall overhead. Left untouched.

#### New defaults

| Setting | Was | Now |
|---|---|---|
| Point hitmarkers on HUD | Yes | No |
| Loot distribution | Every second building | Every third building |
| Loot density | Every second location | Every third location |
| Points for finding satellite dish | 1000 | 0 |
| Points for the Collect Points pickup | 2000 | 500 |
| Points per kill | 100 | 50 |
| Points per hit | 20 | 0 |
| Damage bonus points | 20 | 0 |
| Randomize hostile weapons | Yes | No |

> **Economy note:** these defaults cut point income to roughly a quarter while support prices are unchanged, so supports take noticeably longer to afford. Raise the scoring parameters in the lobby if it proves too tight.

#### Versioning and server layout
- A `VERSION` file was added to the repo; the server names each mission folder after it (`DynamicBulwarksFDFK_v1_1_1_20260818.<terrain>`), and the version shows in the lobby as `dynamicBulwarks v1.1.1`.
- The nightly deploy script now reads `terrains.txt` and **auto-clones a mission for any terrain that has no folder yet**. The server hosts **26 terrains**: the original five plus Livonia (Enoch), Ruha, and 19 CUP terrains.
- CUP (Terrains Core, Terrains Maps, Maps 2.0, Weapons, Units, Vehicles) and the Ruha terrain were added to the server mod set. **Clients need these mods for the CUP/Ruha maps and the CUP faction options.**

---

### [Aug 13, 2026] C-160 supply drops, and fixes from the first NFCW play test
**Commits:** aed8695, f00f3a1 | **Authors:** samuliel, claude

#### Empty explosive loot pool spamming errors (`aed8695`)
The first play test (Malden, `LOOT_FACTION = 8`) produced **54 errors per mission**:
```
Error Undefined variable in expression: _explosive
File ...\loot\spawnLoot.sqf, line 118
```
`loot/lists.sqf` detects explosives by **English keywords** — `"mine"`/`"grenade"` in the displayName, `"remote"` in the classname. NFCW names its gear in Finnish, so its only mine (`NFCW_TM_65_77_Mag`, displayed as `[FIN] TM 65 77`) matched nothing. `List_Mines`, `List_Grenades` and `List_Charges` all came back empty, so `LOOT_EXPLOSIVE_POOL` was empty and `selectRandom` returned `nil`.

- `loot/lists.sqf`: if all three lists are empty after filtering, rescan `CfgMagazines` unfiltered so explosives still spawn. Logs the fallback and resulting counts.
- `loot/spawnLoot.sqf`: both `selectRandom` explosive sites now guarded with `isNil`, so an empty pool skips quietly instead of erroring once per loot position.

#### FDF supply drops and paratroops now arrive in a C-160 (`f00f3a1`)
`SUPPORT_AIRCRAFT` follows **`HOSTILE_FACTION`**, not `FRIENDLY_FACTION` — so with RHS enemies the supply box and paratroops arrived in a random RHS transport (`RHS_AN2_B` on the play test). NFCW has no transport of its own; its only aircraft are the Military Aviation compat jets, neither of which carries cargo or troops.

- `hostiles/lists.sqf`: when `FRIENDLY_FACTION = 1`, `SUPPORT_AIRCRAFT` is overridden with the first available of `sab_c160_b` (**C-160 Transall**, requires Military Aviation), then `rhsgref_cdf_b_reg_Mi8amt` / `_Mi17Sh` as fallbacks. Guarded with `isClass`; falls through to the existing random pick if none are present.
- `fn_supplyDrop.sqf`, `fn_paraTroop.sqf`: both hardcoded `animateDoor ['Door_1_source', 1]`, which the C-160 does not define — its sources are `lower_ramp` / `upper_ramp` — so cargo would have dropped through a visibly closed tail. Both now iterate the common source names. `animateDoor` on an undefined source is a silent no-op, so this is safe for every aircraft.

Neither drop function uses `moveInCargo` or cargo seats — the crate and the paratroopers are created at the aircraft's position — so `transportSoldier` capacity does not constrain the choice of aircraft.

> Not yet play tested.

### [Aug 13, 2026] Friendly faction parameter — Northern Fronts Cold War (FDF) support
**Commit:** 835b511 | **Authors:** samuliel, claude

#### New `FRIENDLY_FACTION` lobby parameter
- `description.ext`: new **Friendly Faction** param (`0` = match enemy faction, `1` = Northern Fronts Cold War). Default `0`, so existing behaviour is unchanged unless selected.
- Previously the friendly unit pool (`List_NATO`) was set inside each `HOSTILE_FACTION` case, so picking RHS enemies forced RHS US Army friendlies. The two are now independent — you can run **RHS Russians as the enemy with Finnish Defence Forces as friendlies**.

#### Northern Fronts Cold War unit pool
- `hostiles/lists.sqf`: NFCW pool draws **summer groups only**, mixing both eras:
  - `Indep >> NFCW_80 >> Infantry`, `InfantryBord`, `InfantryLocal`
  - `Indep >> NFCW_88 >> Infantry` (the urban groups live in this category)
- Winter (`_W`) is an `isClass` fallback per era. Since `_W` mirrors both eras exactly it should never fire; if it does, it is logged.
- NFCW units are **side 2 (Independent)**, but the friendly spawners (`fn_paraTroop.sqf`, `fn_landForces.sqf`) already use `createGroup [WEST, true]`, and `createUnit` inherits the group's side. So FDF units fight for the players with no side plumbing, keeping their own models and loadouts.

#### Defectors split off from the friendly pool
- `hostiles/lists.sqf`: new `List_Defectors` global, captured **before** the friendly override.
- `editMe.sqf`: `DEFECTOR_CLASS` now reads `List_Defectors` instead of `List_NATO`, so turncoats always follow **Enemy Faction** and read as defectors from the enemy's own war.
- This also preserves the assumption behind the armour/car suppression in `createWave.sqf:56`, which exists because genuine EAST vehicle crews would engage WEST-classname defectors.

#### Verifying in the RPT
```
DynBulwarks: FRIENDLY_FACTION 1 -> N friendly units
DynBulwarks: List_Bandits=… List_OPFOR=… List_Viper=… List_INDEP=… List_NATO=… List_Defectors=…
```
`List_NATO` and `List_Defectors` should differ once **Friendly Faction** is set to NFCW. If the first line reports `produced no units`, NFCW is not loading and the previous `List_NATO` is kept.

> Not yet play tested.

---

### [Aug 13, 2026] Loot faction 8 refined — Northern Fronts CW only, enemies keep their own weapons
**Commit:** 325eae0 | **Authors:** samuliel, claude

Refines the option added in `f6ed729` (entry below). World loot is now purely Finnish, and RHS enemies keep their native loadouts.

- `loot/lists.sqf`: `case 8` narrowed to a single `nfcw` token match — the RHS branch is gone, so buildings, boxes and supply drops yield only FDF gear.
- `loot/lists.sqf`: new **`LOOT_REARM_ENEMIES`** global, `false` for case 8. Enemies are normally re-armed from the loot pool whenever loot is filtered, which under the previous mixed pool put RK-62s in Russian hands.
- `spawnInfantry.sqf`, `spawnSquad.sqf`, `airborneWave.sqf`, `specSwticharooWave.sqf`: all four re-arm sites respect the new global, each guarded with `isNil` so a wave firing before `loot/lists.sqf` finishes behaves as it did before. The **RANDOM_WEAPONS** parameter still overrides where it always did.
- `hostiles/lists.sqf`: vehicle filter stays RHS-only — NFCW ships no armour, so armoured spawns remain Russian.
- `description.ext`: option renamed to **"Northern Fronts CW (enemies keep own weapons)"**.

#### Pool size warning
NFCW has **970** `scope = 2` `CfgWeapons` entries, but they are overwhelmingly clothing — 710 uniforms, 187 vests, 37 headgear. Actual firearms number roughly **20**:

| Type | Weapons |
|---|---|
| Rifles / SMG | RK-62, KK-62, KP-31 (+SJR), KP-44, KP-STEN, PK-26, PK-27 |
| Bolt / sniper | TKIV-85, KIV-39, TKIV-39, KIV-91-30 |
| Shotguns | 5 Remington variants |
| Pistols | PIST-80, PIST-80/91, PIST-35, VPIST-43 |
| Launchers | S-55, KES-75, KES-88, APILAS |

Pistols and launchers are both present so no loot list ends up empty, but expect far less weapon variety than an RHS or vanilla pool, alongside enormous clothing variety.

Uniforms, vests and headgear **are** included — those come from the same `CfgWeapons` scan, so all worn kit is Finnish.

#### Backpack fallback (`e20418e`)
NFCW's wearable Sipuli backpacks are all **`scope = 1`**, so none passed the filter. `List_Backpacks` — and with it `LOOT_STORAGE_POOL` in `editMe.sqf` — would have been empty, leaving players unable to find any backpack.

- `loot/lists.sqf`: if the filtered backpack scan yields nothing, rescan `CfgVehicles` without the faction filter. Generic rather than case-8 specific, so any faction lacking backpacks benefits.
- Logs `no backpacks passed the loot filter, falling back to unfiltered backpacks` followed by the resulting count.

> Not yet play tested.

---

### [Aug 13, 2026] "Northern Fronts CW + RHS" loot faction option
**Commit:** f6ed729 | **Authors:** samuliel, claude

> **Superseded by `325eae0` above** — case 8 no longer includes RHS gear, and enemies are no longer re-armed from the loot pool.

#### New `LOOT_FACTION` value 8
- `description.ext`: **Weapon, Gear & Vehicle Faction** gains "Northern Fronts CW + RHS". Default unchanged at 7 ("Match enemy faction").
- Without it, running RHS enemies meant the loot filter accepted only `rhs`-prefixed classnames, so **no FDF gear appeared in buildings or supply drops** — players could only loot it off friendly casualties. The only alternative was "All loaded content", which also drags in SOG Vietnam weapons and every other loaded mod.
- `loot/lists.sqf`: new `case 8` accepting classnames that **contain** `nfcw` or **start with** `rhs`.
- `hostiles/lists.sqf`: matching `case 8` in the vehicle filter, RHS only — NFCW ships no armour (its sole vehicle is the `NFCW_FIN_SA150` car).

#### Why a token match instead of a prefix match
Every other loot case tests a leading prefix (`rhs`, `vn_`, `csla_`, …). NFCW gear has **no common leading prefix** — uniforms are `U_NFCW_*`, vests `V_NFCW_*`, headgear `H_NFCW_*`, gloves `G_NFCW_*`, weapons `NFCW_762_RK_62`. All 967 of its `scope = 2` `CfgWeapons` entries contain the token `NFCW`, so `case 8` uses `find` rather than `select [0,n]`.

#### Known behaviour
Enemy infantry are re-armed from the loot pool whenever `LOOT_FACTION` is non-zero (`spawnInfantry.sqf`, `spawnSquad.sqf`, `airborneWave.sqf`, `specSwticharooWave.sqf`). With the mixed pool, **RHS Russians will sometimes spawn carrying RK-62s**. This is accepted as intended — captured weapons are plausible.

#### Recommended lobby combination
| Parameter | Setting |
|---|---|
| Enemy Faction | RHS (MSV/VDV/AFRF) |
| Friendly Faction | Northern Fronts Cold War (FDF, summer) |
| Weapon, Gear & Vehicle Faction | Northern Fronts CW + RHS |

Verify with `DynBulwarks: Loot faction filter = 8 (filterActive = true)` in the RPT.

> Not yet play tested.

---

### [Mar 13, 2026] Fix wave-end stall, supply drop drift, build rotation, jammer marker, toolkit in box
**Commit:** 4134b4c | **Authors:** samuliel, claude | **Issues:** #39, #31, #29, #21, #18

#### Wave does not end — enemy helicopter crew ejected as orphans (#39)
- `hostiles/enemyAirstrike.sqf`: 120 s auto-despawn now kills crew via `setDamage 1` *before* `deleteVehicle`. ArmA 3 ejects crew alive on vehicle deletion; they could become orphaned EAST units outside the group reference, keeping `EAST countSide allUnits > 0` indefinitely. Mirrors the pattern already used in `enemyRocketStrike.sqf`.

#### Supply drop drifts outside bulwark due to wind (#31)
- `supports/functions/fn_supplyDrop.sqf`: halved fly/drop altitude from 100 m to 50 m (`flyInHeight` and waypoint Z). Shorter fall time cuts wind drift by roughly half.

#### Build objects rotate randomly while carried (#29)
- `build/functions/fn_pickup.sqf`: removed `"Pelvis"` bone from `attachTo`. The Pelvis bone inherits walking animation rotations, causing held objects to tilt and spin sporadically. Root attachment is stable.

#### SIGINT jammer marker shows search area, not exact position (#21)
- `hostiles/jammerWave.sqf`: replaced exact red triangle point marker with a 120 m search ellipse (centre randomly offset 0–40 m from actual jammer) labelled **JAMMER AREA**. Players must search within the area.

#### Toolkit lobby param redesigned — count in box, not on spawn (#18)
- `description.ext`: param renamed **"ToolKits in Bulwark"**, values changed from Yes/No to 0–8 (matching the Medikit param).
- `editMe.sqf`: `ENGINEER_TOOLKIT` is now a number (0–8), not a boolean.
- `bulwark/createBase.sqf`: places that many ToolKits in the bulwark box at mission start.
- `initPlayerLocal.sqf`: removed automatic toolkit-on-first-join.
- `onPlayerRespawn.sqf`: removed `ENGINEER_TOOLKIT ||` guard; only the **Engineer** role still gets a ToolKit on respawn automatically.

---

### [Mar 12, 2026] Defector fix, Restart Wave, remove 3 supports, Skip Wave, wave-end and medikit fixes
**Commits:** b992f84, 097273f, e733bae, 4025f83, 841c8d9 | **Authors:** samuliel, claude | **Issues:** #26, #32, #39

#### Fix defector wave survivors at wave end (b992f84, #26)
- `bulwark/functions/fn_endWave.sqf`: explicitly kill all remaining `waveUnits` at wave end. Defector wave uses WEST-classname units in EAST groups — these may not count toward `EAST countSide allUnits`, so the mission loop could exit while units are still alive.

#### Add Restart Wave free support (b992f84)
- `supports/functions/fn_restartLoop.sqf` (new): kills all remaining enemies, decrements `attkWave` by 1, and relaunches `missionLoop.sqf` to replay the current wave. Useful when a wave is stuck. Added to `CommunicationMenu.h`, `fn_support.sqf` dispatch, and `Functions.hpp`.

#### Fix jammer spawn position (b992f84)
- `hostiles/jammerWave.sqf`: jammer and guards now spawn **inside** the bulwark zone (15 m–80% of `BULWARK_RADIUS`) instead of 100–250 m outside it.

#### Code review fixes (b992f84)
- `missionLoop.sqf`: preserve `attkWave` on Zeus-console restart; fix `_X` (undefined) → `_x` in opening forEach.
- `hostiles/ammoHeistWave.sqf`: define missing `_factionParam` before switch.
- `hostiles/spawnSquad.sqf`: remove dead duplicate `hosSkill` override.
- `build/functions/fn_drop.sqf`, `fn_place.sqf`: fix trailing comma → semicolon after `setVehiclePosition`.
- `onPlayerRespawn.sqf`: fix `waituntil` → `waitUntil`.

#### Remove Predator Drone, ARMAKART TM, Mind Control Gas; add Engineer slots (097273f)
- Removed all three support items from `editMe.sqf`, `CommunicationMenu.h`, `fn_support.sqf`, and `Functions.hpp`.
- `mission.sqm`: first 3 player slots changed from Survivor to **Engineer**. Engineer role always receives a ToolKit on respawn.

#### Add free Skip Wave support option (e733bae)
- `supports/functions/fn_skipWave.sqf` (new): kills all remaining EAST infantry and vehicles, ending the wave immediately. Free (0 pts), available to all players via communications menu during active waves.
- `missionLoop.sqf`: staleness failsafe raised from 90 s to 600 s (10 minutes).

#### Fix wave not ending — stuck/underground EAST units (4025f83, #39)
- `hostiles/airborneWave.sqf`: kill heli crew before `deleteVehicle`.
- `hostiles/enemyRocketStrike.sqf`: kill H12/mortar crew before `deleteVehicle`.
- `hostiles/spawnHelicopterWave.sqf`: added missing 180 s auto-despawn with crew kill.
- `missionLoop.sqf`: added staleness failsafe (90 s, later raised to 600 s) with `diag_log`.

#### Fix RevByMedikit flag not cleared after self-revive (841c8d9, #32)
- `revivePlayers.sqf`: clear `RevByMedikit` flag after Medikit self-revive completes. A player who self-revived, got downed again, and still had a Medikit would not trigger the countdown a second time.

---

### [Mar 11–12, 2026] Toolkit, jammer prop, publicVariable, and include path fixes
**Commits:** 6ffb055, 4c5d361, 1f9ad46, d11ccc9, a6d260a | **Authors:** samuliel, claude | **Issues:** #18

#### Broadcast ENGINEER_TOOLKIT and BULWARK_RADIUS to clients (6ffb055)
- `initServer.sqf`: added `publicVariable` for both. Previously set server-side only, causing undefined variable errors in `onPlayerRespawn.sqf` and `loot/functions/fn_get.sqf`.

#### Add toolkit to bulwark box when ENGINEER_TOOLKIT enabled (4c5d361)
- `bulwark/createBase.sqf`: one ToolKit added to bulwark box cargo when parameter is on.

#### Use satellite dish prop for SIGINT jammer (1f9ad46)
- `hostiles/jammerWave.sqf`: switched jammer prop to `Land_SatelliteAntenna_01_F` — visually appropriate and confirmed spawnable (already used in `spawnLoot.sqf`).

#### Fix jammer and bomb prop — Box_East_Ordnance_F fails in SOG PF (d11ccc9)
- `Box_East_Ordnance_F` returns a dead object in SOG PF ("Cannot create non-ai vehicle"), causing monitoring loops to resolve the side mission instantly. Replaced with `Box_NATO_AmmoVeh_F` in both `bombWave.sqf` and `jammerWave.sqf`.

#### Fix description.ext include paths for Windows (a6d260a)
- All 12 `#include` paths changed from forward slashes to backslashes. The ArmA 3 preprocessor on Windows with `-debug` failed silently on forward-slash paths, aborting the entire `CfgFunctions` block — lobby parameters appeared blank for all clients.

---

### [Mar 11, 2026] Fix defector wave units, Missile CAS aircraft, and toolkit on first spawn
**Commit:** b9cb795 | **Authors:** samuliel, claude | **Issues:** #1, #7, #9

#### Toolkit missing on first spawn (#1)
- `initPlayerLocal.sqf`: added `ENGINEER_TOOLKIT` check so the ToolKit is given on initial connection, not only after the first death and respawn. The check in `onPlayerRespawn.sqf` was the only one, making first-life players miss their toolkit entirely.

#### Missile CAS used wrong aircraft (#7)
- `supports/functions/fn_airStrike.sqf`: replaced `SUPPORT_AIRCRAFT` (the unarmed transport VTOL) with faction-selected armed CAS jets using the same classname-validation pattern already in `fn_bombStrike.sqf`. Faction jets: SOG PF → F-4/F-100, CUP → A-10/AV-8B, RHS → A-10/F-16, fallback → `B_Plane_CAS_01_DynamicLoadout_F`.

#### Defector wave spawned normal EAST units (#9)
- `hostiles/createWave.sqf`: `defectorWave` flag now routes all infantry spawns through `DEFECTOR_CLASS` (`List_NATO`). Units are still created in EAST groups (hostile to players) but use BLUFOR/NATO models, giving the intended turncoat appearance. Previously the flag set the wave notification but spawned identical units to any normal wave.

---

### [Mar 11, 2026] Fix white ramp, jammer build block, and self-revive delay
**Commit:** 698ea3b | **Authors:** samuliel, claude | **Issues:** #2, #4, #16

#### White VR ramp removed from build menu (#2)
- `editMe.sqf`: removed `Land_VR_Slope_01_F` ("Large Ramp") from `BULWARK_BUILDITEMS`. The white VR-style ramp was visually jarring and out of place with the rest of the mission's aesthetic.

#### Jammer now blocks build menu purchases (#4)
- `bulwark/purchase.sqf`: added a `jammerActive` guard matching the one already present in `fn_support.sqf` for the support communications menu. While a SIGINT jammer wave is active, attempts to purchase build objects are now rejected with an on-screen message, fulfilling the full intended scope of the jammer disruption mechanic.

#### 15-second delay before Medikit self-revive (#16)
- `revivePlayers.sqf`: when the server detects an incapacitated player carrying a Medikit, it now spawns a 15-second countdown before triggering the self-revive, and notifies the downed player with a screen notification. If the player bleeds out or is revived by a teammate during those 15 seconds, the pending self-revive is cancelled cleanly and the flag reset.

---

### [Mar 11, 2026] Fix fall damage on initial spawn and ammo drop position
**Commit:** 36ff8aa | **Authors:** samuliel, claude | **Issues:** #3, #15

#### Fall damage on initial spawn (#3)
- `initPlayerLocal.sqf`: removed `(_this select 4) == ""` from the `HandleDamage` EH set on initial connection. The same broken condition was present in both `onPlayerRespawn.sqf` (fixed earlier) and `initPlayerLocal.sqf`, meaning new players who had never died were also immune to fall damage. Now both paths are consistent.

#### Ammo supply drop position (#15)
- `loot/spawnLoot.sqf`: replaced `bulwarkCity` with `getPos bulwarkBox` as the target for the ammo supply drop. `bulwarkCity` is the geographic centre of the search area and could be hundreds of metres away from the actual bulwark building; `getPos bulwarkBox` is the live position of the box players are defending.

---

### [Mar 11, 2026] Fix typo, stairs rotation, fall damage, and enemy helicopter crash
**Commit:** 243692e | **Authors:** samuliel, claude | **Issues:** #3, #6, #12, #14

#### Friendly Fire typo (#14)
- `description.ext`: corrected `"Freindly Fire"` → `"Friendly Fire"` in the lobby parameter title.

#### Stairs placement rotation (#12)
- `editMe.sqf`: changed `Land_GH_Stairs_F` placement rotation from `180` to `0` so the preview faces the correct direction while being held, making positioning practical.

#### Fall damage post-respawn (#3)
- `onPlayerRespawn.sqf`: removed `(_this select 4) == ""` from the `HandleDamage` EH condition. This check blocked all damage arriving without a projectile (fall damage, drowning, scripted damage) after every respawn, while players who hadn't yet died took fall damage normally — causing the reported inconsistency. Fall damage now flows through to `bis_fnc_reviveEhHandleDamage` as intended.

#### Enemy helicopter crash after one salvo (#6)
- `hostiles/enemyAirstrike.sqf`: fixed `flyInHeight` being called on the crew leader unit instead of the vehicle (`_heli flyInHeight 80`). Added `_wp setWaypointFlyInHeight 80` on the SAD waypoint to prevent the AI from diving to ground level during the attack run, which caused the helicopter to crash into terrain after firing.

---

### [Mar 11, 2026] Fix points overflow, revive vest check, VIP class, and HMG faction
**Commit:** 532b241 | **Authors:** samuliel, claude | **Issues:** #5, #8, #10, #11

#### Point system cap (#8)
- `score/functions/fn_hit.sqf`: per-hit score is now capped at `SCORE_KILL` via `(SCORE_HIT + (SCORE_DAMAGE_BASE × dmg)) min SCORE_KILL`. A single HE round or splash hit can no longer award thousands of points regardless of damage dealt.

#### Revive vest detection (#11)
- `revivePlayers.sqf`: team-revive medikit detection now includes `vestItems _x`, so a Medikit stored in a downed player's vest pocket correctly triggers the revive (previously only uniform and backpack were checked).

#### Faction-appropriate VIP officer (#5)
- `hostiles/vipWave.sqf`: the stranded VIP officer now spawns with a faction-appropriate classname based on the `HOSTILE_FACTION` parameter:
  - SOG PF (7): `vn_b_men_sf_officer_01`
  - Global Mobilization (6): `gm_ge_army_rifleman_officer`
  - CUP (1): `CUP_B_US_Soldier_Officer_Woodland`
  - RHS (2): `rhsusf_army_rifleman_officer`
  - Default: `B_officer_F`
  - Double `isClass` fallback ensures graceful degradation if the mod is not loaded.

#### Faction-appropriate static HMG (#10)
- `editMe.sqf`: the Static HMG build item now uses `_hmgClass`, computed from the `HOSTILE_FACTION` parameter at load time:
  - SOG PF (7): `vn_b_static_m2_01` (M2 Browning, Vietnam era)
  - Global Mobilization (6): `gm_ge_army_static_mg3_high` (MG3)
  - CUP (1): `CUP_B_M2StaticMG_US`
  - RHS (2): `rhsusf_m2_tripod_gun_D`
  - Default: `B_HMG_01_high_F`
  - `isClass` fallback to vanilla HMG if the faction mod is not loaded.

---

### [Mar 8, 2026] SOG PF: H12 rocket artillery replaces mortar; 3-round scatter for all factions
**Commits:** 4139165, cc1144d | **Authors:** samuliel, claude

- SOG PF (faction 7): enemy indirect fire now uses a randomly selected H12 107mm MRL (`vn_o_vc_static_h12`, `vn_o_nva_static_h12`, `vn_o_nva_65_static_h12`) instead of a mortar. Fires `vn_h12_v_12_he_mag`. Players notified with "INCOMING ROCKETS! Take cover!"
- All factions: reduced from 6 to 3 rounds per strike.
- Added ±35m scatter offset to the target position for all factions.

---

### [Mar 8, 2026] Fix vanilla guards, missing bomb, and script errors found in testing
**Commits:** 3dbb669, 9242986 | **Authors:** samuliel, claude

#### Vanilla enemy guards in special waves (`bombWave`, `jammerWave`, `ammoHeistWave`)
- All three special waves used hardcoded SOG PF classnames (`vn_o_nva_inf_rifleman_01`, `vn_o_vc_inf_guerrilla_01`) that do not exist; the `isClass` fallback silently spawned vanilla `O_Soldier_F` units instead.
- Fixed by replacing per-faction switches with `selectRandom List_OPFOR`, which `lists.sqf` already builds and validates for every faction.

#### Bomb not appearing in Bomb Defusal wave (`bombWave.sqf`)
- `BIS_fnc_findSafePos` returns `[]` on steep terrain (Cam Lao Nam is hilly); `vectorAdd` on empty array produced position `[0,0,0]` (world origin, underwater), causing `createVehicle` to fail silently — no bomb spawned.
- Fixed: added empty-result check with fallback to `getPos bulwarkBox`; relaxed gradient angle to 60° for hilly terrain. Same fallback applied to `jammerWave` and `ammoHeistWave` spawn positions.

#### `areaEnforcement.sqf` — `getPos [dist, dir]` on position array
- `bulwarkCity getPos [(BULWARK_RADIUS * 1.1)-8, _dir]` — binary `getPos` requires an object; `bulwarkCity` is a position array. Broke area enforcement entirely (players could leave freely).
- Fixed with manual `sin/cos` position calculation.

#### `vipWave.sqf` — `removeAllWeapons` wrong syntax (1,771 errors per session)
- `_vip removeAllWeapons` is invalid; `removeAllWeapons` is unary: correct form is `removeAllWeapons _vip`. Same for `removeAllItems` and `removeAllAssignedItems`.

---

### [Mar 8, 2026] Add Bulwark placement instructions for host and waiting players
**Commit:** 3b17f22 | **Authors:** samuliel, claude

- `pickBulwarkPos.sqf`: show `titleText` overlay before map opens with placement guidance; formatted hint inside the map with tips; friendly confirmation message replaces raw coordinate dump.
- `initPlayerLocal.sqf`: non-admin players now see "Waiting for host to choose the Bulwark location..." hint while blocking on `waitUntil`; hint cleared once bulwark is placed.

---

### [Mar 8, 2026] Rename Recon UAV → Recon Flight
**Commit:** 432ab09 | **Authors:** samuliel, claude

- Replaced the loitering UAV with a period-appropriate observation aircraft fly-over pass.
- Faction-matched aircraft: O-1 Bird Dog (SOG Prairie Fire), DO-27 (Global Mobilization), Hummingbird (fallback).
- Aircraft spawns 1200m from target, overflies at 120m altitude, marks all EAST contacts within 300m for 25s, then exits and despawns.
- Sky-click refunds the support item as before.
- New function: `supports/functions/fn_reconFlight.sqf`.

---

### [Mar 8, 2026] Add three new side missions: SIGINT Jammer, VIP Extraction, Ammunition Heist
**Commit:** 48db0fe | **Authors:** samuliel, claude

Three new optional special wave missions, each enabled by a separate lobby param (all disabled by default, wave 10+).

#### SIGINT Jammer (`JAMMER_WAVE`)
- `hostiles/jammerWave.sqf`: enemy comms relay (`Box_East_Ordnance_F`) spawns 100–250m out with 6–8 guards.
- All support menu calls blocked while jammer is alive (`jammerActive` public variable checked in `fn_support.sqf`).
- Reinforcements (3 units) spawn every 120s if original guards are wiped before jammer falls.
- On destruction: supports restored, 75 pts awarded to players within 150m.

#### VIP Extraction (`VIP_WAVE`)
- `hostiles/vipWave.sqf`: friendly officer (`B_officer_F`) spawns 150–350m out, immobile and unarmed, with 5–7 EAST guards approaching.
- Phase 1 — rescue: player stands within 5m continuously for 5 seconds; progress hint shown.
- Phase 2 — escort: VIP moves toward Bulwark; players must keep them alive. 150 pts each on extraction.

#### Ammunition Heist (`AMMO_HEIST_WAVE`)
- `hostiles/ammoHeistWave.sqf`: faction-appropriate supply truck spawns 200–400m out with 5–7 guards (added to `waveUnits` — wave cannot end until they are dead).
- Drive truck within `BULWARK_RADIUS` of bulwark to complete: ammo cache (`Box_NATO_AmmoVeh_F`) spawns in its place, filled with a broad magazine/item selection. 100 pts each.
- Truck destroyed: "no ammo cache" notification. Wave ends without retrieval: silent cleanup.

**Other changes:**
- `description.ext`: three new params (`JAMMER_WAVE`, `VIP_WAVE`, `AMMO_HEIST_WAVE`).
- `bulwark/functions/fn_startWave.sqf`: wave pool entries, global init, `execVM` calls, notifications.
- `score/functions/fn_support.sqf`: `jammerActive` guard added at top of dispatch function.
- Wiki: params table, enemy waves table, and Tips & Tactics section updated.

---

### [Mar 8, 2026] Add LAMBS AI as selectable lobby parameter
**Commit:** `fcddf41` | **Authors:** samuliel, claude

- `description.ext`: added `LAMBS_AI` lobby param with six options: Off (Vanilla AI) / Random (20% each incl. vanilla) / CQB / Creep / Hunt / Rush.
- `editMe.sqf`: reads `LAMBS_AI` param via `BIS_fnc_getParamValue`.
- `hostiles/spawnSquad.sqf`: moved `createGroup` outside the unit loop so all units in a spawn call share one group — required for LAMBS to apply meaningful squad-level tactics. Added LAMBS task block after the loop: detects `lambs_wp` via `isClass` at runtime and applies the selected task. Gracefully skips when LAMBS Danger FSM is not loaded.
- Wiki: updated parameters table and AI Behaviour section to document the new param.

**Requires (optional):** [LAMBS Danger FSM](https://steamcommunity.com/sharedfiles/filedetails/?id=1858075458) + CBA_A3. Falls back to vanilla AI if absent.

---

### [Mar 7, 2026] Fix self-revive: detect Medikit in backpack and re-enable loop
**Commit:** cfb1030 | **Authors:** samuliel, claude

- `revivePlayers.sqf`: fixed `items _x` → `items _x + backpackItems _x` so a Medikit stored in the backpack is correctly detected (previously only uniform/vest were checked).
- `revivePlayers.sqf`: added `sleep 1` to the `while {true}` loop to prevent server CPU spin.
- `initServer.sqf`: re-enabled `revivePlayers.sqf` (was commented out, causing the self-revive feature to be completely non-functional despite being described in the briefing).

---

### [Mar 7, 2026] Replace enemy airstrike jets with Mi-2 helicopter attack
**Commit:** e1c21e1 | **Authors:** samuliel, claude

- `hostiles/enemyAirstrike.sqf`: replaced all faction jet classnames with Mi-2 helicopter variants.
- SOG PF: `vn_o_air_mi2_armed` / `vn_o_air_mi2`; CUP: Mi-2 / Mi-24; RHS: Mi-2 / Mi-24V; CSLA: Mi-2 / Mi-24D; vanilla fallback: `O_Heli_Attack_02_F`.
- Spawn altitude lowered from 500 m to 150 m; `flyInHeight` reduced from 300 m to 100 m.
- Spawn distance reduced to 1000–2000 m (from 1500–2500 m).
- Despawn timer increased from 90 s to 120 s.
- Notification updated to **"ENEMY HELICOPTER! Incoming Mi-2 attack on the bulwark!"**

---

### [Mar 7, 2026] Weather & time params, new player supports, enemy counterattacks
**Commit:** 9bc2255 | **Authors:** samuliel, claude

#### Weather & Time of Day Lobby Params

**`TIME_OF_DAY` param (replaces `DAY_TIME_FROM`/`DAY_TIME_TO`)**
- Six options: Morning (7 am), Day (12 pm), Afternoon (3 pm), Evening (7 pm), Night (2 am), Random.
- Replaces the old two-param "earliest/latest hour" range with a single explicit selection.

**`WEATHER` param (new)**
- Six options: Clear, Overcast, Rainy, Foggy, Storm, Random.
- Sets `setOvercast`, `setRain`, `setFog`, and `setWind` at mission start.
- Weather fog level is preserved between waves (replaces unconditional `setFog 0` that ran every wave).
- fogWave special wave still overrides fog to 1.0 as before.

#### Player Supports (four new options)

| Support | Cost | Description |
|---------|------|-------------|
| **Land Forces** | 2 500 pts | Spawns a 5-man friendly infantry squad that advances to and defends the bulwark. |
| **Artillery Barrage** | 3 500 pts | Click a target — off-map WEST mortar fires 8 rounds. Red smoke marks the target. Refunded if aimed at sky. |
| **Tank Support** | 5 000 pts | Spawns a faction-appropriate friendly tank (SOG PF: M48 Patton / M41 Walker Bulldog; vanilla: Slammer) that advances to the bulwark. |
| **Bomb Strike** | 5 500 pts | Click a target — faction-appropriate bomber drops cluster bombs (SOG PF: F-4 Phantom / F-100 Super Sabre; vanilla: A-164). Refunded if aimed at sky. |

#### Player Spawn: Map now includes Compass

- `PLAYER_STARTMAP` param renamed "Start with map and compass".
- When enabled, players now spawn with both a **map** and a **compass** (was map only).

#### Enemy Counterattacks (wave 10+)

Two new random events trigger during wave 10+ with ~30% probability each, after a 20–90 second delay:

**Enemy Helicopter Attack** *(originally "Enemy Airstrike" — updated to Mi-2)*
- Faction-appropriate EAST Mi-2 helicopter spawns off-map and attacks the bulwark.
- SOG Prairie Fire: `vn_o_air_mi2_armed` / `vn_o_air_mi2`; CUP: Mi-2 / Mi-24; RHS: Mi-2 / Mi-24V; others: vanilla CSAT attack heli.
- Validated via `isClass` with fallback to vanilla; despawns after 120 s.

**Enemy Mortar Strike**
- EAST mortar spawns off-map and fires 6 rounds at the bulwark.
- SOG PF: VC Type 53 mortar; CUP: 2B14; RHS: 2B14 MSV; others: vanilla CSAT mortar.
- Uses weapon's own loaded magazines (auto-fallback to vanilla 82 mm rounds); despawns after 90 s.

---

### [Mar 7, 2026] Add airborne/hostage/bomb side missions, enemy optics, engineer toolkit, and bug fixes
**Commit:** `c9e4b17` | **Authors:** samuliel, claude

#### New Special Wave Missions (all disabled by default, enabled per param)

**Hostage Rescue** (`HOSTAGE_WAVE`)
- One random player is teleported away from the bulwark, disarmed, and surrounded by 6–8 guards in a ring.
- The remaining players must locate them (map marker provided) and kill all guards to rescue them.
- On rescue: the hostage's full loadout is restored and nearby rescuers earn 50 bonus points each.
- Configurable execution timer (`HOSTAGE_TIMER`: 3/5/7 min or off — default 5 min). A 60-second warning is broadcast when time is running out. If the timer expires, a guard executes the hostage.

**Airborne Assault** (`AIRBORNE_WAVE`)
- All enemy infantry arrives by parachute from faction-appropriate transport helicopters instead of on foot.
- Ground infantry spawning is suppressed for the wave; vehicles and armour still spawn normally.
- Number of helicopter passes scales with wave number (up to 8 passes); each drops 4+ troops.
- Helicopters approach from random directions, fly over the bulwark, release troops at altitude, then exit.
- Paratroopers remove their chutes on landing and immediately engage.

**Bomb Defusal** (`BOMB_WAVE`)
- A bomb prop is planted inside the bulwark perimeter, guarded by 6–8 EAST soldiers.
- A countdown timer (`BOMB_TIMER`: 3/5/7 min — default 5 min) is shown with 30-second interval warnings and a final 20-second warning.
- Any player with a **ToolKit** who stands within 5 m of the bomb for 10 uninterrupted seconds defuses it (200 bonus points to the defuser).
- If the timer expires, a satchel charge detonates at the bomb position — full blast radius damage to the bulwark and nearby players.

#### Enemy Optics
- Enemy infantry now have a chance of spawning with a random optic on their primary weapon.
- Probability scales from ~25% at wave 10 to 75% at wave 30+.
- Skipped entirely during pistol-only waves. Applies to both ground infantry and airborne paratroopers.

#### Engineer Toolkit (`ENGINEER_TOOLKIT`)
- New lobby param: if enabled, every player spawns with a **ToolKit** (allows mine defusal and vehicle repair).
- Default: disabled.

#### DOWN_TIME Granularity
- Between-wave timer expanded from 9 coarse options to **21 options in 15-second increments** (0 s – 5 min).

#### Bug Fixes
- **`onPlayerKilled.sqf`**: `bulwarkBox` is now nil-guarded. If a player dies before the bulwark spawns the script no longer errors — it safely defaults to build-phase behaviour.
- **`initPlayerLocal.sqf`**: `waitUntil` now checks both `bulwarkCity` **and** `bulwarkBox` before reading `buildPhase`, closing a race condition that caused errors on fast first-spawns.
- **`onPlayerRespawn.sqf`**: `waitUntil { !isNil "PLAYER_STARTMAP" }` guard added before start-item assignments (map, weapon, NVG) so they are never read before `editMe.sqf` has finished initialising.

---

### [Mar 7, 2026] Fix SOG Prairie Fire helicopter classnames (verified against OSAT reference mission)
**Commit:** `0acb1ce` | **Authors:** samuliel, claude

- `spawnHelicopterWave.sqf`: replaced two non-existent Mi-2 classnames (`vn_o_air_mi2_04_03`, `vn_o_air_mi2_05_04`) with the three confirmed attack variants from the OSAT reference mission: `vn_o_air_mi2_04_01`, `vn_o_air_mi2_04_02`, `vn_o_air_mi2_04_04`.
- `airborneWave.sqf`: added the third verified transport Mi-2 variant `vn_o_air_mi2_01_03` to the SOG PF transport pool.

---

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

#### Faction System

**`HOSTILE_FACTION` lobby param (new)**
- 9-option param selecting the enemy faction: Vanilla CSAT/AAF/Viper, CUP Takistani/Russian/ChDKZ, RHS MSV/VDV/AFRF, Apex CSAT Pacific, Contact LDF, Western Sahara Tura/Sefrawi/ION, Global Mobilization East German, S.O.G. Prairie Fire PAVN/VC, CSLA Iron Curtain.
- Drives all faction-dependent unit classnames (mortars, helicopters, etc.).

**`LOOT_FACTION` lobby param (new)**
- 8-option param filtering spawned weapons and gear to a specific faction: All loaded content, Vanilla+official DLC only, CUP, RHS, Global Mobilization, S.O.G. Prairie Fire, CSLA Iron Curtain, or **Match enemy faction** (auto-syncs to `HOSTILE_FACTION`).
- When active, enemy infantry (regular waves and switcharoo wave) also have their weapons replaced with faction-appropriate weapons drawn from `List_Primaries`.

**Faction-appropriate support aircraft**
- `SUPPORT_AIRCRAFT` global is auto-selected at mission start by scanning `CfgVehicles` for a BLUFOR transport aircraft matching the active `HOSTILE_FACTION` prefix.
- Supply drops and paratrooper support use this faction-matched aircraft instead of the hardcoded vanilla VTOL (`B_T_VTOL_01_vehicle_F`).
- Falls back to vanilla VTOL if no matching aircraft is found.

#### Admin Bulwark Position Picker
- New `pickBulwarkPos.sqf`: when `BULWARK_LOCATIONS = List_SpecificPoint` (now the default), the server host/admin is shown a map prompt and can click to place the Bulwark anywhere on the map.
- Server waits up to 5 minutes for the host to pick; a global marker (`specBulwarkLoc`) shows the chosen position to all players.
- If the chosen position is on water the mission falls back to a random valid location.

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
