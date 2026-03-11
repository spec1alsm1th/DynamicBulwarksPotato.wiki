# Testing Guide

This page explains how to set up a local test session, force-trigger each side mission and support option, and collect the debug logs needed when reporting a bug.

---

## Table of Contents

1. [Test Session Setup](#test-session-setup)
2. [Collecting Debug Logs (RPT)](#collecting-debug-logs-rpt)
3. [Side Missions](#side-missions)
   - [Bomb Defusal](#bomb-defusal)
   - [Hostage Rescue](#hostage-rescue)
   - [SIGINT Jammer](#sigint-jammer)
   - [VIP Extraction](#vip-extraction)
   - [Ammo Heist](#ammo-heist)
   - [Airborne Assault](#airborne-assault)
   - [Attack Helicopters](#attack-helicopters)
   - [Special Mortar](#special-mortar)
   - [Suicide Bombers](#suicide-bombers)
   - [Civilian Evacuation](#civilian-evacuation)
   - [Switcharoo (Overrun)](#switcharoo-overrun)
   - [NATO Defectors](#nato-defectors)
   - [Night Wave](#night-wave)
   - [Fog Wave](#fog-wave)
4. [Support Options](#support-options)
   - [Recon Flight](#recon-flight)
   - [Emergency Teleport](#emergency-teleport)
   - [Paratroopers](#paratroopers)
   - [Land Forces](#land-forces)
   - [Artillery Barrage](#artillery-barrage)
   - [Missile CAS](#missile-cas)
   - [Mine Cluster Shell](#mine-cluster-shell)
   - [Rage Stimpack](#rage-stimpack)
   - [Tank Support](#tank-support)
   - [Bomb Strike](#bomb-strike)
   - [Mind Control Gas](#mind-control-gas)
   - [ARMAKART TM](#armakart-tm)
   - [Predator Drone](#predator-drone)

---

## Test Session Setup

### Minimum requirements

- ArmA 3 with your target mod set loaded (e.g. SOG Prairie Fire, CUP, RHS).
- The mission hosted as a **LAN multiplayer session** (File → Host → LAN). This gives you host privileges and enables Zeus.
- One real player is enough; AI characters can fill slots for side missions that require multiple players (Hostage Rescue requires 3+).

### Recommended lobby parameters

| Parameter | Recommended test value | Reason |
|-----------|------------------------|--------|
| Hostile Multiplier | 1 | Fewer enemies, faster wave clear |
| Respawn Tickets | 999 | Prevents accidentally running out |
| Engineer Toolkit | On | Required for Bomb Defusal testing |
| Starter Weapon | On | So you can fight back immediately |
| Starter Map | On | Helps navigate to objectives |
| BOMB_WAVE | On | Enables Bomb Defusal in the pool |
| HOSTAGE_WAVE | On | Enables Hostage Rescue in the pool |
| JAMMER_WAVE | On | Enables SIGINT Jammer in the pool |
| VIP_WAVE | On | Enables VIP Extraction in the pool |
| AMMO_HEIST_WAVE | On | Enables Ammo Heist in the pool |
| AIRBORNE_WAVE | On | Enables Airborne Assault in the pool |

### Getting Zeus access

The `mainZeus` object is created automatically for the host. You should be assigned Zeus automatically. If not, open the Zeus interface with **Y** (default keybind) and confirm you have a curator viewport.

### Force-triggering side missions via debug console

The fastest way to trigger a specific side mission is the **in-game debug console** (Escape → Config → Debug Console, available when the mission is hosted locally with a development build or when `enableDebugConsole = 1` is set in description.ext).

> **Note:** All mission scripts expect `bulwarkBox`, `waveUnits`, and related wave globals to be initialised. Run these commands only **after a wave has started** (i.e. not during the build phase).

To trigger a side mission immediately from the debug console, use **Remote Exec (Server)** mode and enter:

```sqf
// Bomb Defusal
[] execVM "hostiles\bombWave.sqf";

// Hostage Rescue
[] execVM "hostiles\hostageWave.sqf";

// SIGINT Jammer
[] execVM "hostiles\jammerWave.sqf";

// VIP Extraction
[] execVM "hostiles\vipWave.sqf";

// Ammo Heist
[] execVM "hostiles\ammoHeistWave.sqf";

// Airborne Assault
[] execVM "hostiles\airborneWave.sqf";

// Attack Helicopter Wave
[] execVM "hostiles\spawnHelicopterWave.sqf";
```

If the debug console is not available, enable it by adding `enableDebugConsole = 1;` to `description.ext` (development only — remove before shipping).

### Side mission trigger odds in normal play

If you want side missions to appear naturally, survive to the required wave threshold and ensure the relevant lobby parameter is enabled. Approximate chances per wave:

| Wave range | Special wave chance | Min waves between specials |
|------------|--------------------|-----------------------------|
| 5 – 9 | 25 % | 4 |
| 10 – 14 | 33 % | 3 |
| 15 + | 50 % | 2 |

> Waves 5–9 can only roll: Civilians, Fog, Switcharoo.
> Waves 10+ can roll all side missions that have their lobby parameter enabled.

---

## Collecting Debug Logs (RPT)

### Where to find the log

The ArmA 3 log file (RPT) is written to:

```
C:\Users\<YourName>\AppData\Local\Arma 3\
```

The filename format is `Arma3_x64_YYYY_MM_DD_HH_MM_SS.rpt`. The newest file (by date) is your current session. If ArmA 3 is still running, the file is being written to in real time — you can open it in a text editor that auto-reloads (e.g. VS Code, Notepad++).

### Finding mission-specific entries

All DynamicBulwarksFDFK log lines are prefixed with `DynBulwarks:`. To isolate them:

- **Windows PowerShell:**
  ```powershell
  Select-String "DynBulwarks" "$env:LOCALAPPDATA\Arma 3\Arma3_x64_*.rpt" | Select-Object -Last 200
  ```

- **Git Bash / WSL / Linux:**
  ```bash
  grep "DynBulwarks" "$LOCALAPPDATA/Arma 3/Arma3_x64_"*.rpt | tail -200
  ```

- **VS Code:** Open the file, press **Ctrl+F**, search for `DynBulwarks`.

### Key log entries to check first

| Symptom | Search term |
|---------|------------|
| Wrong faction units spawning | `DynBulwarks: HOSTILE_FACTION parameter =` |
| Empty enemy lists, missing units | `DynBulwarks: List_Bandits=` |
| Wrong helicopter classnames | `DynBulwarks: airborneWave —` or `helicopterWave using classes:` |
| Wrong airstrike helicopter | `DynBulwarks: enemyAirstrike —` |
| Rocket artillery not firing | `DynBulwarks: enemyRocketStrike —` |
| Faction detection failing | `not found in CfgGroups` or `CfgGroups not found` |
| Bulwark spawned on water | `Picked bulwark position was on water` |

### What to include in a bug report

1. **RPT excerpt** – the last 100–200 lines of the log, or the full `DynBulwarks:` section.
2. **Lobby parameters** – screenshot of the lobby parameter screen, or list the key params (faction, wave settings, HOSTILE_MULTIPLIER, etc.).
3. **Mod list** – the full list of loaded mods (visible in the launcher or via the pause menu).
4. **Wave number** – which attack wave the issue occurred on.
5. **Steps to reproduce** – what you did just before the bug happened.

---

## Side Missions

> **Common to all side missions:**
> - A notification appears in the top-right corner of the screen when the mission triggers.
> - A map marker is created to show the objective location.
> - The side mission is cleaned up automatically if the wave ends before completion.

---

### Bomb Defusal

**Requires:** Wave 10+, `BOMB_WAVE` lobby parameter enabled, `Engineer Toolkit` lobby parameter enabled (or a Toolkit found as loot).

**What triggers it:** The script `hostiles/bombWave.sqf` runs. A bomb prop (`Box_East_Ordnance_F`) is placed inside the bulwark perimeter with 6–8 EAST guards in a ring around it.

**How to test:**
1. Start a wave (attack phase).
2. Force-trigger via debug console: `[] execVM "hostiles\bombWave.sqf";`
3. Look for the notification: *"BOMB PLANTED in the Bulwark! Defuse within X minutes — use ToolKit!"*
4. A red `X` map marker labelled **BOMB** should appear.

**Defusing:**
1. Make sure you have a **Toolkit** in your inventory (uniform, vest, or backpack).
2. Move within **5 metres** of the bomb prop.
3. You should receive the hint *"Defusing... 1/10s — stay still!"* and a count every second.
4. Stay within 5 m for the full 10 seconds without moving away.
5. On success: notification *"BOMB DEFUSED! The threat has been neutralised!"* and +200 points.

**Failure path:**
- Let the timer expire without defusing. The bomb detonates (explosion at bomb position) and the notification *"BOMB DETONATED — the Bulwark has taken heavy damage!"* appears.

**Things to verify:**
- [ ] Notification appears on trigger.
- [ ] Map marker created and visible.
- [ ] Guards are hostile and shoot at players.
- [ ] Defuse progress hint appears when near bomb with Toolkit.
- [ ] Defuse fails / restarts if you move away mid-progress.
- [ ] Defuse awards +200 points and shows success notification.
- [ ] Detonation produces explosion and failure notification.
- [ ] Bomb and marker are cleaned up after the wave build phase starts.

---

### Hostage Rescue

**Requires:** Wave 10+, `HOSTAGE_WAVE` lobby parameter enabled, **3 or more players connected** (the mission is skipped if ≤2 players are present).

**What triggers it:** A random player is teleported 200–600 m from the bulwark, disarmed, and surrounded by 6–8 guards. The teleported player receives a hint telling them to stay still.

**How to test (minimum 3 players or AI slots):**
1. Start a wave.
2. Force-trigger: `[] execVM "hostiles\hostageWave.sqf";`
3. The notification *"[PlayerName] HAS BEEN TAKEN HOSTAGE! Find and rescue them!"* should appear.
4. A red map marker labelled **HOSTAGE** should appear at the hostage position.
5. The hostage player (or their slot) will be teleported and disarmed.

**Rescuing:**
1. Kill all 6–8 guards around the hostage.
2. Once all guards are dead and the hostage is alive, the rescue completes automatically.
3. Notification *"RESCUED!"* appears; the hostage's loadout is restored; nearby WEST players within 50 m receive +50 points each.

**Failure path (if HOSTAGE_TIMER > 0):**
- Let the timer run out. The hostage is killed and the notification *"[PlayerName] was EXECUTED — time ran out!"* appears.

**Things to verify:**
- [ ] Hostage player is teleported and disarmed.
- [ ] Hostage player hint is shown.
- [ ] Guards are hostile.
- [ ] Marker is created and points to the correct location.
- [ ] Rescue triggers correctly after all guards are killed.
- [ ] Loadout is restored to the hostage player.
- [ ] Points are awarded to nearby players.
- [ ] Mission skips gracefully with fewer than 3 players (no error, no hostage spawned).

---

### SIGINT Jammer

**Requires:** Wave 10+, `JAMMER_WAVE` lobby parameter enabled.

**What triggers it:** Script `hostiles/jammerWave.sqf`. A prop box (`Box_East_Ordnance_F`) is placed 100–250 m from the bulwark as the jammer, surrounded by 6–8 guards.

**How to test:**
1. Start a wave.
2. Force-trigger: `[] execVM "hostiles\jammerWave.sqf";`
3. Notification: *"SIGNAL JAMMER DETECTED! Destroy it to restore supports!"*
4. A red triangle marker labelled **JAMMER** should appear on the map.

**While jammer is active:**
1. Open the supports menu (communication menu). Attempting to call any support should show: *"JAMMER ACTIVE — destroy the enemy SIGINT jammer to restore supports!"*
2. Open the build menu. Attempting to purchase any building should show: *"JAMMER ACTIVE — build menu jammed!"*

**Destroying the jammer:**
1. Kill or bypass the guards.
2. Destroy the `Box_East_Ordnance_F` prop (shoot it until it explodes).
3. On success: notification *"JAMMER DESTROYED! Support menu restored! +75 pts nearby."* Players within 150 m of the jammer get +75 points.
4. Both support and build menus should work again immediately.

**Reinforcement test:**
1. Kill all initial guards but leave the jammer intact.
2. Wait 120 seconds — 3 reinforcement guards should spawn 50–150 m from the jammer and start moving toward it.

**Things to verify:**
- [ ] Support menu is blocked while jammer is active.
- [ ] Build menu is blocked while jammer is active.
- [ ] Map marker created.
- [ ] Guards spawn and are hostile.
- [ ] Reinforcements spawn after 120 s once original guards are all dead.
- [ ] Jammer box can be destroyed.
- [ ] Both menus re-enable on destruction.
- [ ] Points awarded to nearby players.
- [ ] Marker removed on destruction.

---

### VIP Extraction

**Requires:** Wave 10+, `VIP_WAVE` lobby parameter enabled.

**What triggers it:** Script `hostiles/vipWave.sqf`. A faction-appropriate officer unit spawns 150–350 m from the bulwark with 5–7 EAST guards 30–60 m away.

**How to test:**
1. Start a wave.
2. Force-trigger: `[] execVM "hostiles\vipWave.sqf";`
3. Notification: *"STRANDED OFFICER! Locate and extract the friendly VIP!"*
4. A green cross marker labelled **VIP** should appear.

**Phase 1 — Rescue the VIP:**
1. Clear the guards around the VIP (optional but recommended).
2. Move within **5 metres** of the VIP.
3. After staying close for **5 continuous seconds**, you should see the hint *"Reviving officer... X/5s — stay close!"* counting up.
4. On completion: notification *"OFFICER REVIVED! Escort them back to the Bulwark!"* The VIP stands up and begins moving toward the bulwark.

**Phase 2 — Escort to bulwark:**
1. Follow the VIP. They move autonomously toward the bulwark (waypoint updated every 3 seconds).
2. Once the VIP reaches the bulwark perimeter, they are removed and all WEST players receive +150 points each.
3. Notification: *"VIP EXTRACTED! Officer secured — +150 pts each!"*

**Failure path:**
- Kill the VIP (accidentally or intentionally). Notification: *"VIP KIA — the officer didn't make it."*

**Things to verify:**
- [ ] VIP spawns at correct distance and is NOT hostile before revival.
- [ ] Guards are hostile and positioned around the VIP.
- [ ] Proximity hint counts up when within 5 m.
- [ ] Revival is interrupted if you move away mid-progress.
- [ ] VIP stands up and moves to bulwark after revival.
- [ ] VIP reaches bulwark and points are awarded.
- [ ] Death of VIP shows failure notification.
- [ ] Correct faction classname used for the officer (check faction parameter).

---

### Ammo Heist

**Requires:** Wave 10+, `AMMO_HEIST_WAVE` lobby parameter enabled.

**What triggers it:** Script `hostiles/ammoHeistWave.sqf`. A faction-appropriate supply truck spawns without crew 200–400 m from the bulwark, with 5–7 EAST guards in a ring.

**How to test:**
1. Start a wave.
2. Force-trigger: `[] execVM "hostiles\ammoHeistWave.sqf";`
3. Notification: *"SUPPLY TRUCK SPOTTED! Capture it and drive it back to the Bulwark!"*
4. An orange flag marker labelled **SUPPLY TRUCK** should appear.

**Capturing the truck:**
1. Kill the guards.
2. Get in the truck as driver.
3. Drive back to within `BULWARK_RADIUS` of the bulwark box.
4. On success: an ammo crate spawns at the truck's position, the truck is deleted, notification *"AMMO SECURED! Supply cache at the Bulwark — +100 pts each!"* and all players receive +100 points.

**Crate contents to verify:**
The spawned cache should contain: 30-round magazines, 20-round magazines, 200-round ammo boxes, grenades, smoke grenades, and Medikits.

**Failure path:**
- Destroy the truck. Notification: *"Supply truck destroyed — no ammo cache this wave!"*

**Things to verify:**
- [ ] Truck spawns with no crew (can be driven immediately).
- [ ] Guards are hostile.
- [ ] Marker created and visible.
- [ ] Driving truck to bulwark triggers success.
- [ ] Ammo crate spawns at correct position.
- [ ] Points awarded to all players.
- [ ] Truck destruction triggers failure message.

---

### Airborne Assault

**Requires:** Wave 10+, `AIRBORNE_WAVE` lobby parameter enabled.

**What triggers it:** Script `hostiles/airborneWave.sqf`. Multiple transport helicopters approach from varying directions, land near the bulwark, disembark troops, and depart.

**How to test:**
1. Start a wave.
2. Force-trigger: `[] execVM "hostiles\airborneWave.sqf";`
3. Notification: *"AIRBORNE ASSAULT! Enemy forces inbound by air!"*

**What to observe:**
- Helicopters spawn 700–1400 m away and fly toward the bulwark at 80 m altitude.
- Each helicopter lands 20–100 m from the bulwark.
- After landing, troops exit (`TR UNLOAD` waypoint) and engage players.
- The helicopter departs and is deleted ~60 seconds after unloading.
- Number of passes scales with the wave number: `(2 + floor(attkWave / 3))` capped at 8.
- Units per pass scales with player count: `max(playerCount, 4)`.

**Log entry to check:**
```
DynBulwarks: airborneWave — transports: [...], passes: X, units/pass: Y
```
This confirms which classnames were selected and how many passes were planned.

**Things to verify:**
- [ ] Correct faction helicopter used (check `DynBulwarks: airborneWave` log entry).
- [ ] Helicopter actually lands (does not hover or crash).
- [ ] Troops disembark from helicopter.
- [ ] Troops are hostile and attack the bulwark.
- [ ] Helicopter departs after disembarkation.
- [ ] Multiple passes occur with the expected count.

---

### Attack Helicopters

**Requires:** Wave 10+ (included in random pool automatically — no separate lobby parameter).

**What triggers it:** Script `hostiles/spawnHelicopterWave.sqf`. Four attack helicopters spawn 200–500 m away and fly toward the bulwark on a SAD (Seek and Destroy) waypoint.

**How to test:**
1. Start a wave.
2. Force-trigger: `[] execVM "hostiles\spawnHelicopterWave.sqf";`
3. Notification: *"ATTACK HELICOPTERS! Incoming air attack!"*

**Log entry to check:**
```
DynBulwarks: helicopterWave using classes: [...]
```

**Things to verify:**
- [ ] Correct faction attack helicopter appears.
- [ ] Helicopters fly at ~80 m altitude toward the bulwark.
- [ ] Helicopters fire on players and bulwark area.
- [ ] Kill points for helicopter crew are higher than infantry (4× multiplier).
- [ ] Helicopters eventually despawn or are destroyed.

---

### Special Mortar

**Requires:** Wave 10+.

**What triggers it:** Script `hostiles/specMortar.sqf`. A faction-appropriate mortar spawns just outside the bulwark radius with a gunner AI.

**How to test:**
1. Start a wave.
2. Force-trigger: `[] execVM "hostiles\specMortar.sqf";`
3. Notification: *"MORTAR! FIND IT BEFORE IT DESTROYS THE BULWARK!"*

**What to observe:**
- Mortar spawns just outside the bulwark edge (BULWARK_RADIUS − 5 to − 15 m).
- Every 30 seconds the gunner fires one round toward the bulwark with ±45 m scatter.
- The gunner is revealed to all players after 3 seconds (visible on radar).
- The mortar event ends when the gunner is killed.

**Things to verify:**
- [ ] Mortar and gunner spawn at expected position.
- [ ] Gunner is visible on radar after 3 seconds.
- [ ] Mortar fires rounds at the bulwark area every ~30 seconds.
- [ ] Killing the gunner ends the mortar threat.
- [ ] Faction-appropriate mortar classname used.

---

### Suicide Bombers

**Requires:** Wave 10+.

**What triggers it:** Internally via `hostiles/suicideWave.sqf`. All subsequently spawned EAST AI have a proximity trigger: when they come within ~10 m of a player they detonate.

**How to test:**
1. Let the game naturally trigger or survive to wave 10+ and wait.
2. Notification: *"SUICIDE BOMBERS! Don't Let Them Get Close!"*

**What to observe:**
- Regular infantry wave spawns.
- Any enemy that closes within ~10 m of you should detonate with an explosion and die instantly.
- The explosion deals damage to nearby players.

**Things to verify:**
- [ ] Notification appears.
- [ ] Enemies explode when near players, not before.
- [ ] Explosion damages nearby players.
- [ ] Normal enemies from the regular wave do NOT detonate.

---

### Civilian Evacuation

**Requires:** Wave 5+.

**What triggers it:** Internally via wave selection. 20 civilian units spawn in building rooms throughout the bulwark area and attempt to flee.

**What to observe:**
1. Notification: *"CIVILIANS Are Fleeing! Don't Shoot Them!"*
2. Civilian models appear in and around buildings.
3. Civilians move toward the edge of the bulwark perimeter while EAST units are alive.
4. Once all EAST units are dead, civilians seek the nearest building to shelter in.

**Things to verify:**
- [ ] Civilians spawn and are visible.
- [ ] Civilians are NOT hostile (they should not fire).
- [ ] Killing a civilian penalises the shooter (check kill point deduction).
- [ ] Civilians move to buildings once wave is clear.
- [ ] Civilians are cleaned up when the next wave starts.

---

### Switcharoo (Overrun)

**Requires:** Wave 5+.

**What triggers it:** Internally via wave selection. All players are teleported away from the bulwark; low-skill EAST units spawn around it.

**What to observe:**
1. Notification: *"You were overrun! Take back the bulwark!! Quickly!"*
2. All players are moved ~30+ m away from the bulwark simultaneously.
3. Low-skill EAST soldiers spawn around the bulwark structure.
4. Players must fight their way back in.

**Things to verify:**
- [ ] All players are teleported (no one remains at bulwark spawn).
- [ ] Teleport position is not inside a mine field.
- [ ] New EAST units spawn around the bulwark.
- [ ] EAST units have noticeably low aim (very easy to kill — this is intentional).
- [ ] Normal wave enemies are still present and hostile.

---

### NATO Defectors

**Requires:** Wave 10+.

**What triggers it:** Internally via wave selection (`defectorWave` flag set in `fn_startWave.sqf`). Standard infantry wave spawns using `List_NATO` (friendly-faction units) as the enemy class.

**What to observe:**
1. Notification: *"NATO Defectors Are Attacking Us!"*
2. The wave spawns using NATO/friendly-faction unit models.

**Things to verify:**
- [ ] Units use friendly-faction models but are EAST side (hostile, red on radar).
- [ ] Units fire on players.
- [ ] Kill points awarded for killing them.
- [ ] No units spawning on the same side as players (no blue-on-blue AI).

> **Known issue (#9):** In some tests, defector units have appeared non-hostile. If you observe this, note the wave number, faction parameter, and include the `DynBulwarks: List_Bandits=` log line in your report.

---

### Night Wave

**Requires:** Wave 5+.

**What triggers it:** Internally via wave selection. The game time is skipped to night (time of day jumps to ~midnight).

**What to observe:**
1. Notification: *"They mostly come at night. Mostly..."*
2. The sky darkens immediately.
3. Night-vision gear becomes valuable.

**Things to verify:**
- [ ] Time of day jumps to night.
- [ ] Time restores to approximate daytime at the start of the next wave.

---

### Fog Wave

**Requires:** Wave 5+.

**What triggers it:** Internally via wave selection. Fog density jumps to maximum (1.0).

**What to observe:**
1. Notification: *"A dense fog is rolling in!"*
2. Visibility drops to near zero.

**Things to verify:**
- [ ] Fog appears and heavily limits visibility.
- [ ] Fog clears at the start of the next wave.

---

## Support Options

Support items are purchased from the **Communications Menu** (default key **0-0** or via the Action menu). Each item costs kill points. While the SIGINT jammer is active, no support can be purchased.

> **Tip for testing:** Set `HOSTILE_MULTIPLIER = 1` and `SCORE_KILL` high (via `editMe.sqf`) to accumulate points quickly in a test session, or use the debug console to add points directly:
> ```sqf
> [player, 99999] call killPoints_fnc_add;
> ```

---

### Recon Flight

**Cost:** 800 points
**How to use:** Purchase → click a target area on the map when the map cursor prompt appears.

**What to observe:**
1. Notification: *"RECON FLIGHT — Observation aircraft inbound — stand by for contact report."*
2. A small aircraft (faction-appropriate) approaches the target from ~1200 m away at 120 m altitude.
3. Once within 400 m of the target, all EAST units in a 300 m radius get **red dot map markers** that persist for 25 seconds.
4. Notification: *"RECON REPORT — X enemy contact(s) spotted — marked for 25 seconds."*
5. Aircraft departs and is deleted after ~40 seconds.

**Things to verify:**
- [ ] Aircraft spawns and flies over the target area.
- [ ] EAST units within range get red markers on the map.
- [ ] Markers disappear after 25 seconds.
- [ ] If no enemies in range, notification says *"No contacts in the area."*
- [ ] Aiming at the sky (no ground target) refunds points.

---

### Emergency Teleport

**Cost:** 1680 points
**How to use:** Purchase — activates immediately, no target needed.

**What to observe:**
1. Player is teleported instantly to a safe position inside the bulwark.
2. An explosion (`DemoCharge_Remote_Ammo_Scripted`) detonates at the player's previous position.
3. A teleport sound plays.

**Things to verify:**
- [ ] Player arrives inside bulwark perimeter (not outside it).
- [ ] Explosion appears at the previous location.
- [ ] No rubber-banding or duplicate player position.

---

### Paratroopers

**Cost:** 1950 points
**How to use:** Purchase → click a target drop zone on the map.

**What to observe:**
1. A VTOL aircraft spawns ~1000 m away and flies toward the target at 200–300 m altitude.
2. The aircraft door opens.
3. Paratroopers spawn one-by-one at the aircraft position, parachutes deploy, and they float down.
4. After landing they move toward the target position and engage enemies.
5. Aircraft is deleted after ~20 seconds.

**Things to verify:**
- [ ] Aircraft uses correct faction transport model.
- [ ] Paratroopers visibly parachute down.
- [ ] Paratroopers land, survive, and engage EAST forces.
- [ ] Number of paratroopers matches `PARATROOP_COUNT` lobby parameter.
- [ ] Aircraft departs after drop.

---

### Land Forces

**Cost:** 2500 points
**How to use:** Purchase — activates immediately.

**What to observe:**
1. Notification: *"REINFORCEMENTS! — Friendly squad is moving to your position."*
2. A 5-man squad spawns 300–550 m from the bulwark and moves toward it.
3. On arrival, they adopt a SAD (Search and Destroy) posture and defend.

**Things to verify:**
- [ ] Squad spawns and moves toward bulwark.
- [ ] Squad is BLUFOR (friendly, no friendly-fire by default).
- [ ] Squad engages EAST units on sight.
- [ ] Squad does not flee.

---

### Artillery Barrage

**Cost:** 3500 points
**How to use:** Purchase → click a target area.

**What to observe:**
1. Notification: *"FIRE FOR EFFECT! — Artillery barrage inbound on target."*
2. Red smoke appears at the target to mark impact (pre-fire indicator).
3. A mortar spawns off-map (~400–700 m away) and fires 8 rounds on the target.
4. Mortar and crew are deleted after ~90 seconds.

**Things to verify:**
- [ ] Red smoke appears at target.
- [ ] 8 rounds land in the target area.
- [ ] Rounds kill or suppress enemies in the area.
- [ ] Aiming at sky refunds points and no barrage fires.

---

### Missile CAS

**Cost:** 3850 points
**How to use:** Purchase → click a target area.

**What to observe:**
1. Red smoke appears at target.
2. A CAS aircraft appears and fires missiles at the target position.

**Things to verify:**
- [ ] CAS aircraft spawns and attacks the target.
- [ ] Missiles land near the marked target.
- [ ] Aircraft departs after the attack run.
- [ ] Aiming at sky refunds points.

> **Known issue (#7):** CAS may use a transport aircraft rather than an armed one depending on the `SUPPORT_AIRCRAFT` parameter. If no explosion or attack run occurs, include the `DynBulwarks: SUPPORT_AIRCRAFT=` log line in your report.

---

### Mine Cluster Shell

**Cost:** 4220 points
**How to use:** Purchase → click a target area.

**What to observe:**
1. Green smoke appears at the target.
2. After ~4 seconds, a mine projectile falls from 200 m altitude and detonates on impact, scattering mines across the area.

**Things to verify:**
- [ ] Green smoke appears at target.
- [ ] Explosion detonates approximately where marked.
- [ ] Mines are laid in the impact area (enemies walking through them should trigger detonations).

---

### Rage Stimpack

**Cost:** 4690 points
**How to use:** Purchase — activates immediately on the purchasing player (runs locally).

**What to observe:**
1. Visual effects: strong colour inversion and chromatic aberration for ~24 seconds.
2. Player becomes invincible for the duration.
3. Infinite ammo while the effect is active (firing any weapon refills ammo to 999).
4. Movement animation speed is doubled.

**After the effect ends (at 29 seconds):**
1. Screen fades to black briefly.
2. Player takes 40 % damage (health drops to 0.6).
3. Movement returns to normal speed.
4. Ammo drops to 0 (so reload before the effect expires).

**Things to verify:**
- [ ] Visual effects activate.
- [ ] Player cannot be killed during the effect.
- [ ] Ammo counter stays at 999 when firing.
- [ ] After 29 seconds, player takes damage (not lethal under normal circumstances).
- [ ] Effects clean up (no permanent speed boost or invincibility).

---

### Tank Support

**Cost:** 5000 points
**How to use:** Purchase — activates immediately.

**What to observe:**
1. Notification: *"ARMOUR! — Friendly tank is moving to your position."*
2. A faction-appropriate tank spawns 300–600 m away and drives toward the bulwark.
3. On arrival it adopts a SAD posture and engages EAST armour/infantry.

**Things to verify:**
- [ ] Correct faction tank model (M48/M41 for SOG PF, M60/M1A1 for CUP, etc.).
- [ ] Tank moves to bulwark without getting stuck.
- [ ] Tank is BLUFOR (not marked as enemy).
- [ ] Tank engages EAST vehicles and infantry.
- [ ] Crew does not flee.

---

### Bomb Strike

**Cost:** 5500 points
**How to use:** Purchase → click a target area.

**What to observe:**
1. Red smoke appears at target.
2. A faction-appropriate bomber (F-4 Phantom / F-100 for SOG PF; vanilla CAS jet for others) appears and drops cluster bombs on the target.

**Things to verify:**
- [ ] Red smoke appears.
- [ ] Aircraft is faction-appropriate (SOG PF should use Vietnam-era jets).
- [ ] Bomb cluster lands on or near the target.
- [ ] Aiming at sky refunds points.

---

### Mind Control Gas

**Cost:** 5930 points
**How to use:** Purchase → click a target area (or leave the cursor on sky — the grenade will land 30 m in front of you).

**What to observe:**
1. Player performs a throw animation.
2. Purple smoke appears at the target.
3. EAST infantry units within the gas radius join your BLUFOR group and become friendly.
4. Controlled units are added to the global `MIND_CONTROLLED_AI` list.

**Things to verify:**
- [ ] Throw animation plays.
- [ ] Purple smoke visible at target.
- [ ] Nearby EAST infantry switch to BLUFOR (green on radar).
- [ ] Controlled units stop attacking players.
- [ ] Units fight remaining EAST enemies.

---

### ARMAKART TM

**Cost:** 6666 points
**How to use:** Purchase — activates immediately.

**What to observe:**
1. A go-kart with an attached HMG spawns near the player.
2. The player is moved into the driver seat automatically every second for 60 seconds.
3. The ARMAKART music track plays.
4. Both the kart and its HMG are invincible during this period.
5. The player is invincible for the 60-second duration.
6. After 60 seconds, both vehicles are deleted and the player's invincibility ends.

**Things to verify:**
- [ ] Kart and HMG spawn near player.
- [ ] Player is placed in the kart.
- [ ] Kart and HMG cannot be destroyed by enemy fire.
- [ ] Player cannot be killed during the 60-second ride.
- [ ] Music plays.
- [ ] After 60 seconds, kart and HMG are removed and invincibility ends.

---

### Predator Drone

**Cost:** 7500 points
**How to use:** Purchase — activates immediately.

**What to observe:**
1. A UAV (drone) spawns ~1500 m away at 500 m altitude.
2. A **UAV terminal** item is added to the player's inventory.
3. The player is connected to the UAV as the operator.
4. Open the UAV terminal (use the item from your inventory) to take control of the camera.
5. The UAV loiters in a 600 m radius circle over the bulwark.
6. Use laser-guided missiles from the UAV to engage targets.

**Ending the session:**
- The UAV is automatically destroyed ~10 seconds after its laser-guided ammo is depleted.

**Things to verify:**
- [ ] UAV spawns at altitude and begins loitering.
- [ ] UAV terminal is added to player inventory.
- [ ] Player can open the terminal and control the UAV camera.
- [ ] Missiles fire and track laser-designated targets.
- [ ] UAV is destroyed after ammo is depleted.
- [ ] UAV terminal remains in inventory after UAV is gone (harmless, but worth noting).

---

*Page maintained by the FDFk fork team. For bugs found during testing, open an issue at [spec1alsm1th/DynamicBulwarksPotato](https://github.com/spec1alsm1th/DynamicBulwarksPotato/issues) and include the information from the [Collecting Debug Logs](#collecting-debug-logs-rpt) section.*
