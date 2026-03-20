# Feature Status

_Last updated: 2026-03-20 (Shepherd run 23)_

## Pipeline Status

Shepherd run 7 (2026-03-17): Issue #295 (Mini-map) stuck with agent-retried label. Root cause: agent created both MiniMap.cs and Minimap.cs (case-sensitive duplicate on Linux = NETSDK1022 error). Added targeted fix comment and re-triggered. Deleted 5 stale branches (closed #296-#300). Created 3 new issues: #301 (Passive: Movement speed boost), #302 (Passive: Cooldown reduction), #303 (Passive: Luck). Pipeline now has 4 open agent issues.

Shepherd run 9 (2026-03-17): Pipeline was starved — 0 open agent issues. Issues #304 (Black Hole), #305 (Glass Cannon), #306 (Ghost) all closed and branches deleted (0 commits ahead of main). Created 3 new issues: #308 (System: Prestige mode), #309 (Weapon: Pendulum Blade), #310 (Passive: Cursed Blood). CI healthy — last integration build: success.

Shepherd run 10 (2026-03-17): Issue #310 (Passive: Cursed Blood) found with agent-retried label — 2 agent failures (GLM). Root cause: agents used GetNode(NodePath) passing the type name instead of GetNode(PlayerPath) (the property name), and signal connections missing Callable.From(). Added exact fix comment and re-triggered by cycling agent label. Deleted 3 stale branches (#307, #308, #309 — all closed). Created 2 new issues: #311 (Passive: Adrenaline Rush), #312 (Weapon: Lightning Whip). Pipeline refilled to 3 open agent issues.

Shepherd run 11 (2026-03-17): Pipeline starved (0 open agent issues). CI healthy. Created 3 new Wave 8 issues: #313 (Local leaderboard), #314 (Character select screen), #315 (Ghost Form passive). Pipeline now has 3 open agent issues.

Shepherd run 12 (2026-03-18): Pipeline was starved (0 open agent issues). Issues #310-#318 all closed (Cursed Blood, Adrenaline Rush, Lightning Whip, Local Leaderboard, Character Select, Ghost Form, New Game+, Wave Clear Bonus, Rebirth). Deleted all 9 stale branches from private repo (issues 310-318). Created 3 new issues: #319 (System: Time warp zones), #320 (Weapon: Crossbow), #321 (UI: Run timer with milestone alerts). CI healthy - last integration build: success. No stuck/agent-retried issues.
Shepherd run 13 (2026-03-18): Pipeline was starved (0 open agent issues). Issues #319 (Time warp zones), #320 (Crossbow), #321 (Run timer) all closed. All 30 original backlog items (Waves 3-5) are now done. Deleted 3 stale branches from private repo. Created 3 new Wave 6 issues: #322 (Passive: Blood Frenzy - stacking damage per consecutive hit), #323 (UI: Floating Damage Total - cumulative run damage HUD corner), #324 (Weapon: Plague Doctor - spreading poison cloud that hops between enemies). CI healthy - last integration build: success. No stuck/agent-retried issues.
Shepherd run 14 (2026-03-18): Pipeline starved (0 open agent issues). All prescribed Waves 3-7 backlog exhausted. 8 stale branches deleted from private repo (issues 326-333, all closed). Created 3 new original issues: #334 (Weapon: Boomerang Axe — thrown axe returns to player, damages through), #335 (System: Shrine of Power — map buff interactable with 3 random buffs and cooldown), #336 (Passive: Formation Shield — 3 orbiting shield orbs block enemy projectiles). CI healthy — integration build passing. No stuck/agent-retried issues.
Shepherd run 17 (2026-03-18): Pipeline starved (0 open agent issues). Issues #337-342 all closed (Toxic Cloud, Curse of Weakness, Spellblade, Void Rift, Overcharge, Altar of Sacrifice). Deleted 6 stale branches from private repo. CI healthy - last integration build: success. Created 3 new Wave 17 issues: #343 (Weapon: Spectral Sword), #344 (Passive: Overclock), #345 (UI: Run Objectives Panel). Pipeline now has 3 open agent issues.
Shepherd run 18 (2026-03-18): Pipeline starved (0 open agent issues). Issues #343-348 all closed (Spectral Sword, Overclock, Run Objectives Panel, Time Warp, Chain Bomb, Floating Kill Text). Deleted 6 stale branches from private repo (issues #343-348). CI healthy - last integration build: success. Created 3 new issues: #349 (Passive: Shadow Clone - mirror attacks at 50% dmg), #350 (System: Difficulty selector - Easy/Normal/Hard), #351 (Passive: Ricochet - projectile bounce to 2nd enemy). Pipeline now has 3 open agent issues.
Shepherd run 19 (2026-03-18): Pipeline starved (0 open agent issues). Issues #349 (Shadow Clone), #350 (Difficulty Selector), #351 (Ricochet) all closed. Deleted 3 stale branches from private repo (issues #349-351). CI healthy - last integration build: success. Created 3 new Wave 18 issues: #352 (Weapon: Sniper Beam - instant-hit penetrating laser), #353 (Passive: Leech - HP restore per hit as percentage of damage dealt), #354 (System: Arena Hazard Zones - periodic electrified floor patches damaging enemies). Wave 18 issues were immediately picked up and closed by agents. Re-refilled pipeline with Wave 19: #355 (Weapon: Pulse Cannon - knockback burst), #356 (Passive: Aftershock - kill triggers shockwave), #357 (System: Enemy Freezing Zone - ice slow patch). Pipeline now has 3 open agent issues.
Shepherd run 20 (2026-03-18): Pipeline starved (0 open agent issues). Issues #355 (Pulse Cannon), #356 (Aftershock), #357 (Enemy Freezing Zone) all closed. Deleted 6 stale agent branches from private repo (issues #352-357, all closed). CI healthy — last integration build: success. Created 3 new Wave 20 issues: #358 (Weapon: Shotgun — 5-pellet spread cone toward nearest enemy), #359 (Passive: Magnet Surge — pull all XP gems on screen on cooldown), #360 (VFX: Spawn Flash — white circle burst at enemy spawn position). No stuck/agent-retried issues.
Shepherd run 21 (2026-03-18): Pipeline starved (0 open agent issues). Issues #358 (Shotgun), #359 (Magnet Surge), #360 (VFX: Spawn Flash) all closed. No stale branches in private repo (only integration/latest and main). CI healthy — last 3 integration builds: success. Created 3 new Wave 21 issues: #361 (System: Off-screen enemy arrows), #362 (Weapon: Summon Skeleton), #363 (Passive: Fortune). Pipeline now has 3 open agent issues.
Shepherd run 22 (2026-03-18): All 3 open issues (#361, #362, #363) had agent-retried label. Root cause: .nuke/parameters.json pointed to complete-app.sln at repo root but actual .sln is at project/hosts/complete-app/complete-app.sln — fixed in private repo. Each issue had 3 agent failures (under 5 threshold), so re-triggered by remove+re-add agent label. Also created 3 genuinely new issues: #367 (Weapon: Whirlwind — ring AoE spin weapon), #368 (Passive: Mirror Image — decoy that mimics player movement), #369 (System: Random mid-run events — positive/negative modifiers every 3 min). Pipeline now has 6 open agent issues.
Shepherd run 23 (2026-03-20): Issue #428 (Passive Evolution Combos) was stuck with agent-retried label — 2 agent failures (qwen produced no changes, glm retry queued). Root cause: issue body too vague, referenced files that may not exist (WeaponCodexPanel.cs). Rewrote issue body with fully concrete PassiveEvolution.cs static registry spec (mirror of WeaponEvolution.cs pattern), 6 explicit recipes, order-independent key logic, and all pitfalls. Re-triggered by cycling agent label. Created 3 new issues: #431 (Weapon: Flamethrower — cone continuous fire), #432 (UI: Weapon Codex screen), #433 (VFX: Evolution notification banner). Pipeline now has 4 open agent issues. CI healthy — last 3 integration builds: success. No stale branches (only integration/latest and main on private repo).

Shepherd run 16 (2026-03-19): Issue #371 (Graviton Star) stuck with agent-retried label — 3 qwen failures, build errors escalating from CS1061 reflection to CS0019 Variant-vs-null comparison. Root cause of latest error: Variant is a value type struct in Godot 4 C# and cannot be compared to null with != operator. Added targeted fix comment; re-triggered by cycling agent label. Deleted 8 stale branches from private repo (issues 361-372, all closed). Created 3 new issues: #373 (Weapon: Holy Water — bottle throw creating damaging puddle), #374 (Passive: Area size boost — scales all area-based weapon radii), #375 (Weapon: Wand — fires projectile at nearest enemy on interval). Pipeline now has 4 open agent issues.

## Active Issues (Pipeline)

| # | Title | Label |
|---|-------|-------|
| #428 | Passive evolution combos — PassiveEvolution registry (re-triggered, refined) | agent |
| #431 | Weapon: Flamethrower — cone-shaped continuous fire damage | agent |
| #432 | UI: Weapon Codex screen — catalog all weapons with stats and evolution paths | agent |
| #433 | VFX: Evolution notification banner — popup when evolution triggers | agent |

## Core Gameplay

| System | Status | Issues |
|--------|--------|--------|
| PlayerStats resource | Done | #142 |
| PlayerController (movement, dash) | Done | #144 |
| PlayerHealth (HP, iframes, signals) | Done | #145 |
| PlayerHud (HP bar, dash cooldown) | Done | #146 |
| PlayerLevel (XP, level-up) | Done | #160 |

## Enemy System

| System | Status | Issues |
|--------|--------|--------|
| EnemyStats resource | Done | #151 |
| EnemyBase (chase AI, health, flash) | Done | #152 |
| ContactDamage (area damage) | Done | #153 |
| EnemySpawner (periodic spawn) | Done | #154 |
| Enemy group + XP drop | Done | #162 |
| Enemy Variants (Bat/Zombie/Skeleton) | Done | #177 |
| Boss Enemy (charge attack, HP bar) | Done | #179 |
| Wave spawner (escalating difficulty) | Done | #197 |
| Elite variants (3x HP, 2x XP, glow) | Done | #215 |
| Ranged enemy (shoots projectiles) | Done | #216 |
| Boss: Necromancer (summons, teleport) | Done | #217 |
| Enemies: Swarm type (10+ tiny fast) | Done | #229 |
| Enemies: Ghost (phasing, flicker) | Done | #306 |

## Weapon System

| System | Status | Issues |
|--------|--------|--------|
| WeaponStats resource | Done | #157 |
| Projectile (move, hit, pierce) | Done | #158 |
| WeaponBase (auto-target, fire) | Done | #159 |
| Garlic Aura (passive AOE) | Done | #180 |
| Holy Water (ground pool) | Done | #181 |
| Whip (melee arc) | Done | #182 |
| Lightning Ring (orbiting orbs) | Done | #193 |
| Cross Boomerang (returning projectile) | Done | #194 |
| Fire Bolt (piercing fireball) | Done | #199 |
| Magic Missile (homing projectile) | Done | #200 |
| Axe (arcing thrown weapon) | Done | #201 |
| Bible (orbiting books) | Done | #202 |
| Knife (short-range stab) | Done | #208 |
| Runetracer (bouncing projectile) | Done | #212 |
| Flamethrower (cone continuous damage) | Done | #227 |
| Chain Lightning (arc between enemies) | Done | #239 |
| Saw Blade (slow spinning, DOT) | Done | #256 |
| Summon Familiar (orbiting spirit companion) | Done | #261 |
| Boomerang Dagger (returns to player) | Done | #264 |
| Orbital Shield (rotating projectile shields) | Done | #268 |
| Graviton Pulse (AOE pull burst) | Done | #272 |
| Shockwave (ground-pound radial burst) | Done | #276 |
| Frost Nova (expanding ice ring) | Done | #278 |
| Chain Whip (multi-segment melee sweep arc) | Done | #281 |
| Lightning Staff (piercing electric beam) | Done | #285 |
| Scythe (sweeping arc melee, all in front) | Done | #298 |
| Meteor Shower (falling projectiles) | Done | #300 |
| Black Hole (gravity well, pulls enemies) | Done | #304 |
| Lightning Whip (chained lightning jumps) | Active | #312 |

## Upgrade System

| System | Status | Issues |
|--------|--------|--------|
| UpgradeData + EffectType enum | Done | #169 |
| UpgradePool (random selection) | Done | #170 |
| UpgradeUI (card selection screen) | Done | #171 |
| UpgradeApplier (apply effects) | Done | #172 |

## Game Loop

| System | Status | Issues |
|--------|--------|--------|
| WaveManager + difficulty scaling | Done | #161 |
| Main scene wiring | Done | #167 |
| Game Over screen | Done | #176 |
| Title screen | Done | #178 |
| Level up (XP threshold to upgrade choice) | Done | #192 |
| Integration: all systems wired | Done | #206 |
| System: Difficulty scaling | Done | #235 |
| System: New Game+ v1 (carry-over passive) | Done | #238 |
| Run summary screen (kills/dmg/XP/time) | Done | #255 |
| Score multiplier (kill combo to score boost) | Done | #263 |
| System: New Game+ v2 (singleton + UI choice) | Done | #269 |
| System: Endless Mode (infinite difficulty scaling) | Done | #274 |

## Passives

| System | Status | Issues |
|--------|--------|--------|
| Health regeneration | Done | #198 |
| Armor (flat damage reduction) | Done | #203 |
| Movement speed boost v1 | Done | #209 |
| Movement speed boost v2 | Done | #301 |
| Cooldown reduction v1 | Done | #213 |
| Cooldown reduction v2 | Done | #302 |
| Luck v1 (gem drop + rare upgrade bias) | Done | #214 |
| Luck v2 | Done | #303 |
| Thorns (reflect contact damage) | Done | #220 |
| Vampirism (heal on kill) | Done | #231 |
| Area of Effect boost | Done | #257 |
| Critical Hit (chance for 2x damage) | Done | #258 |
| Shield (invincibility bubble on hit) | Done | #260 |
| Multishot (extra parallel projectiles) | Done | #262 |
| Gold Magnet (auto-collect score coins) | Done | #265 |
| Berserker (damage scales with missing HP) | Done | #273 |
| Haste (speed burst on kill streak) | Done | #275 |
| Dodge Roll (input-triggered roll + iframes) | Done | #282 |
| Necromancy (slain enemies rise as skeletons) | Done | #284 |
| Momentum (kill streak stacking speed boost) | Done | #286 |
| Magnet Radius (XP gem pickup range) | Done | #289 |
| Explosive Death (AoE explosion on kill) | Done | #291 |
| Poison Touch (DoT on contact) | Done | #292 |
| Reaper (bonus XP scales with kill streak) | Done | #299 |
| Glass Cannon (+50% damage, -30% max HP) | Done | #305 |
| Cursed Blood (damage boost on hit) | Active (re-triggered) | #310 |
| Adrenaline Rush (5 kills = invincibility) | Active | #311 |

## VFX and Polish

| System | Status | Issues |
|--------|--------|--------|
| Enemy death explosion | Done | #205 |
| Level-up flash | Done | #207 |
| Weapon pickup glow | Done | #210 |
| Trail renderer | Done | #232 |
| Hit freeze v1 | Done | #237 |
| IFrame flash (sprite flicker) | Done | #243 |
| Screen shake on boss hit | Done | #259 |
| Hit freeze v2 (singleton, real-time clock) | Done | #271 |
| Screen blood splatter (red vignette on hit) | Done | #288 |
| Level-up flash v2 | Done | #297 |

## Map and Camera

| System | Status | Issues |
|--------|--------|--------|
| Arena boundaries (invisible walls) | Done | #204 |
| Camera smooth zoom (enemy count) | Done | #211 |
| Tilemap background (procedural ground) | Done | #223 |

## UI and Effects

| System | Status | Issues |
|--------|--------|--------|
| Pause menu (ESC toggle) | Done | #183 |
| Screen shake on damage | Done | #184 |
| Damage numbers (floating text) | Done | #185, #196 |
| Audio manager (BGM + SFX) | Done | #186 |
| Minimap (player + enemy dots) | Done | #191 |
| Weapon inventory bar (cooldown HUD) | Done | #221 |
| DPS meter (rolling damage display) | Done | #218 |
| Bestiary (enemy encyclopedia) | Done | #230 |
| Kill feed (scrolling kill log) | Done | #240 |
| Mini boss health bar | Done | #241 |
| Wave announcement banner v1 | Done | #236 |
| Damage type indicators (color-coded) | Done | #266 |
| Enemy health bars (above each enemy) | Done | #267 |
| Wave announcement banner v2 (state machine) | Done | #270 |
| Heatmap overlay (enemy density visualizer) | Done | #277 |
| UI: Upgrade history log | Done | #280 |

## Pickups and Quality of Life

| System | Status | Issues |
|--------|--------|--------|
| XP gem magnet | Done | #187 |
| Survival timer HUD | Done | #188 |
| Kill counter + stats tracking | Done | #189 |
| High score persistence | Done | #190 |
| Treasure chests (random weapon/upgrade) | Done | #219 |
| Magnet item (pull all XP gems) | Done | #242 |
| System: Pause on focus loss | Done | #287 |
| System: Loot table system | Done | #296 |

## Game Feel

| System | Status | Issues |
|--------|--------|--------|
| Combo counter (kill chain XP multiplier) | Done | #222 |
| Audio: Hit sound variations (3-4 impacts) | Done | #224 |
| System: Kill Streak Tracker (counter + multiplier) | Done | #283 |

## Advanced Systems

| System | Status | Issues |
|--------|--------|--------|
| Achievement tracker (milestones) | Done | #225 |
| Map: Destructible props (barrels/crates) | Done | #226 |
| Boss: Giant Slime (splits on death) | Done | #228 |
| Daily challenge seed | Done | #233 |
| Relic system | Done | #234 |
| Spell Echo (chance to cast weapon twice) | Done | #279 |
| Prestige mode (persistent stat boosts) | Done | #308 |
| Pendulum Blade (accelerating swing arc) | Done | #309 |

## Addons

| Addon | Status | Issues |
|-------|--------|--------|
| Phantom Camera | Pending | #149 |
| GdUnit4 NuGet packages | Done | #148 |

---

## Wave Progress Summary

| Wave | Theme | Done | Active | Total |
|------|-------|------|--------|-------|
| Wave 1 | Core systems | 20 | 0 | 20 |
| Wave 2 | Weapons and upgrades | 18 | 0 | 18 |
| Wave 3 | Polish and content | 13 | 0 | 13 |
| Wave 4 | Content and depth | 17 | 0 | 17 |
| Wave 5 | Advanced | 9 | 0 | 9 |
| Wave 6 | Extended passives and weapons | 21 | 0 | 21 |
| Wave 7 | New feature batches (runs 1-8) | 18 | 0 | 18 |
| Wave 8 | Ghost, Black Hole, Glass Cannon | 3 | 0 | 3 |
| Wave 9 | Prestige, Pendulum Blade, Cursed Blood | 2 | 1 | 3 |
| Wave 10 | Cursed Blood fix, Adrenaline Rush, Lightning Whip | 3 | 0 | 3 |
| Wave 11 | Leaderboard, Character Select, Ghost Form | 3 | 0 | 3 |
| Wave 12 | Time Warp, Crossbow, Run Timer | 3 | 0 | 3 |
| Wave 13 | Blood Frenzy, Floating Damage, Plague Doctor | 3 | 0 | 3 |
| Wave 14 | Boomerang Axe, Shrine of Power, Formation Shield | 3 | 0 | 3 |
| Wave 15 | Toxic Cloud, Curse of Weakness, Spellblade | 3 | 0 | 3 |
| Wave 16 | Void Rift, Overcharge, Altar of Sacrifice | 3 | 0 | 3 |
| Wave 17 | Spectral Sword, Overclock, Run Objectives Panel | 3 | 0 | 3 |
| Wave 18 | Sniper Beam, Leech, Arena Hazard Zones | 3 | 0 | 3 |
| Wave 19 | Pulse Cannon, Aftershock, Enemy Freezing Zone | 3 | 0 | 3 |
| Wave 20 | Shotgun, Magnet Surge, Spawn Flash | 3 | 0 | 3 |
| Wave 21 | Off-screen arrows, Summon Skeleton, Fortune | 3 | 0 | 3 |
| Wave 22 | Whirlwind, Mirror Image, Mid-run Events, UI Pause, Spell Echo | 5 | 0 | 5 |
| Wave 23 | Graviton Star, Holy Water, Area Boost, Wand | 0 | 4 | 4 |
