# Feature Status

_Last updated: 2026-03-17 (Shepherd run)_

## Core Gameplay

| System | Status | Issues | Agent |
|--------|--------|--------|-------|
| PlayerStats resource | ✅ Merged | #142 | GLM |
| PlayerController (movement, dash) | ✅ Merged | #144 | GLM |
| PlayerHealth (HP, iframes, signals) | ✅ Merged | #145 | Kimi |
| PlayerHud (HP bar, dash cooldown) | ✅ Merged | #146 | Qwen |
| PlayerLevel (XP, level-up) | ✅ Merged | #160 | GLM |

## Enemy System

| System | Status | Issues | Agent |
|--------|--------|--------|-------|
| EnemyStats resource | ✅ Merged | #151 | GLM |
| EnemyBase (chase AI, health, flash) | ✅ Merged | #152 | Qwen |
| ContactDamage (area damage) | ✅ Merged | #153 | Kimi |
| EnemySpawner (periodic spawn) | ✅ Merged | #154 | GLM |
| Enemy group + XP drop | ✅ Merged | #162 | Qwen |
| Enemy Variants (Bat/Zombie/Skeleton) | ✅ Merged | #177 | GLM |
| Boss Enemy (charge attack, HP bar) | ✅ Merged | #179 | — |
| Wave spawner (escalating difficulty) | ✅ Merged | #197 | Qwen |
| Elite variants (3x HP, 2x XP, glow) | ✅ Merged | #215 | Qwen |
| Ranged enemy (shoots projectiles) | ✅ Merged | #216 | Kimi |
| Boss: Necromancer (summons, teleport) | ✅ Merged | #217 | GLM |
| Enemies: Swarm type (10+ tiny fast) | ✅ Merged | #229 | — |

## Weapon System

| System | Status | Issues | Agent |
|--------|--------|--------|-------|
| WeaponStats resource | ✅ Merged | #157 | Kimi |
| Projectile (move, hit, pierce) | ✅ Merged | #158 | GLM |
| WeaponBase (auto-target, fire) | ✅ Merged | #159 | Qwen |
| Garlic Aura (passive AOE) | ✅ Merged | #180 | GLM |
| Holy Water (ground pool) | ✅ Merged | #181 | Shepherd |
| Whip (melee arc) | ✅ Merged | #182 | Kimi |
| Lightning Ring (orbiting orbs) | ✅ Merged | #193 | — |
| Cross Boomerang (returning projectile) | ✅ Merged | #194 | — |
| Fire Bolt (piercing fireball) | ✅ Merged | #199 | GLM |
| Magic Missile (homing projectile) | ✅ Merged | #200 | — |
| Axe (arcing thrown weapon) | ✅ Merged | #201 | — |
| Bible (orbiting books) | ✅ Merged | #202 | — |
| Knife (short-range stab) | ✅ Merged | #208 | GLM |
| Runetracer (bouncing projectile) | ✅ Merged | #212 | — |
| Flamethrower (cone continuous damage) | ✅ Merged | #227 | — |
| Chain Lightning (arc between enemies) | ✅ Merged | #239 | — |
| Saw Blade (slow spinning, DOT) | ✅ Merged | #256 | GLM |
| Summon Familiar (orbiting spirit companion) | ✅ Merged | #261 | — |
| Boomerang Dagger (returns to player) | 🆕 Queued | #264 | — |

## Upgrade System

| System | Status | Issues | Agent |
|--------|--------|--------|-------|
| UpgradeData + EffectType enum | ✅ Merged | #169 | Kimi |
| UpgradePool (random selection) | ✅ Merged | #170 | GLM |
| UpgradeUI (card selection screen) | ✅ Merged | #171 | Qwen |
| UpgradeApplier (apply effects) | ✅ Merged | #172 | Kimi |

## Game Loop

| System | Status | Issues | Agent |
|--------|--------|--------|-------|
| WaveManager + difficulty scaling | ✅ Merged | #161 | GLM |
| Main scene wiring | ✅ Merged | #167 | Qwen |
| Game Over screen | ✅ Merged | #176 | Kimi |
| Title screen | ✅ Merged | #178 | Qwen |
| Level up (XP threshold → upgrade choice) | ✅ Merged | #192 | — |
| Integration: all systems wired | ✅ Merged | #206 | — |
| System: Difficulty scaling | ✅ Merged | #235 | — |
| System: New Game+ (carry-over passive) | ✅ Merged | #238 | — |
| Run summary screen (kills/dmg/XP/time) | ✅ Merged | #255 | — |
| Score multiplier (kill combo → score boost) | ✅ Merged | #263 | — |

## Passives

| System | Status | Issues | Agent |
|--------|--------|--------|-------|
| Health regeneration | ✅ Merged | #198 | — |
| Armor (flat damage reduction) | ✅ Merged | #203 | — |
| Movement speed boost | ✅ Merged | #209 | Qwen |
| Cooldown reduction | ✅ Merged | #213 | — |
| Luck (gem drop + rare upgrade bias) | ✅ Merged | #214 | — |
| Thorns (reflect contact damage) | ✅ Merged | #220 | — |
| Vampirism (heal on kill) | ✅ Merged | #231 | — |
| Area of Effect boost | ✅ Merged | #257 | — |
| Critical Hit (chance for 2x damage) | ✅ Merged | #258 | — |
| Shield (invincibility bubble on hit) | ✅ Merged | #260 | — |
| Multishot (extra parallel projectiles) | ✅ Merged | #262 | — |
| Gold Magnet (auto-collect score coins) | 🆕 Queued | #265 | — |

## VFX & Polish (Wave 3+)

| System | Status | Issues | Agent |
|--------|--------|--------|-------|
| Enemy death explosion | ✅ Merged | #205 | — |
| Level-up flash | ✅ Merged | #207 | Kimi |
| Weapon pickup glow | ✅ Merged | #210 | — |
| VFX: Trail renderer | ✅ Merged | #232 | — |
| VFX: Hit freeze (50ms timescale pause) | ✅ Merged | #237 | — |
| VFX: IFrame flash (sprite flicker) | ✅ Merged | #243 | — |
| VFX: Screen shake on boss hit | ✅ Merged | #259 | — |

## Map & Camera (Wave 3+)

| System | Status | Issues | Agent |
|--------|--------|--------|-------|
| Arena boundaries (invisible walls) | ✅ Merged | #204 | — |
| Camera smooth zoom (enemy count) | ✅ Merged | #211 | — |
| Tilemap background (procedural ground) | ✅ Merged | #223 | — |

## Testing & Infrastructure

| System | Status | Issues | Agent |
|--------|--------|--------|-------|
| GdUnit4 setup | ✅ Merged | #148 | GLM |
| Headless scene verification | ✅ Merged | #163 | Kimi |
| Smoke test scene | ✅ Merged | #165 | Kimi |
| Gameplay simulation test | ✅ Merged | #166 | Qwen |
| GameplayLogger / transcript | ✅ Merged | #175 | GLM |
| PlaySession (60s headless transcript) | ✅ Merged | #195 | — |

## UI & Effects

| System | Status | Issues | Agent |
|--------|--------|--------|-------|
| Pause menu (ESC toggle) | ✅ Merged | #183 | Kimi |
| Screen shake on damage | ✅ Merged | #184 | GLM |
| Damage numbers (floating text) | ✅ Merged | #185, #196 | — |
| Audio manager (BGM + SFX) | ✅ Merged | #186 | — |
| Minimap (player + enemy dots) | ✅ Merged | #191 | — |
| Weapon inventory bar (cooldown HUD) | ✅ Merged | #221 | — |
| DPS meter (rolling damage display) | ✅ Merged | #218 | — |
| Bestiary (enemy encyclopedia) | ✅ Merged | #230 | — |
| UI: Kill feed (scrolling kill log) | ✅ Merged | #240 | — |
| UI: Mini boss health bar | ✅ Merged | #241 | — |
| UI: Wave announcement banner | ✅ Merged | #236 | — |
| UI: Damage type indicators (color-coded) | 🆕 Queued | #266 | — |

## Pickups & Quality of Life

| System | Status | Issues | Agent |
|--------|--------|--------|-------|
| XP gem magnet | ✅ Merged | #187 | — |
| Survival timer HUD | ✅ Merged | #188 | — |
| Kill counter + stats tracking | ✅ Merged | #189 | — |
| High score persistence | ✅ Merged | #190 | — |
| Treasure chests (random weapon/upgrade) | ✅ Merged | #219 | — |
| System: Magnet item (pull all XP gems) | ✅ Merged | #242 | — |

## Game Feel (Wave 4+)

| System | Status | Issues | Agent |
|--------|--------|--------|-------|
| Combo counter (kill chain XP multiplier) | ✅ Merged | #222 | — |
| Audio: Hit sound variations (3-4 impacts) | ✅ Merged | #224 | — |

## Advanced Systems (Wave 5+)

| System | Status | Issues | Agent |
|--------|--------|--------|-------|
| Achievement tracker (milestones) | ✅ Merged | #225 | — |
| Map: Destructible props (barrels/crates) | ✅ Merged | #226 | — |
| Boss: Giant Slime (splits on death) | ✅ Merged | #228 | — |
| System: Daily challenge seed | ✅ Merged | #233 | — |
| System: Relic system | ✅ Merged | #234 | — |

## Addons

| Addon | Status | Issues |
|-------|--------|--------|
| Phantom Camera | ⏳ Pending | #149 |
| GdUnit4 NuGet packages | ✅ Merged | #148 |

---

## Wave Progress Summary

| Wave | Theme | Done | Active | Total |
|------|-------|------|--------|-------|
| Wave 1 | Core systems | 20 | 0 | 20 |
| Wave 2 | Weapons & upgrades | 18 | 0 | 18 |
| Wave 3 | Polish & content | 13 | 0 | 13 |
| Wave 4 | Content & depth | 17 | 0 | 17 |
| Wave 5 | Advanced | 9 | 0 | 9 |
| Wave 6 | Extended passives & weapons | 14 | 0 | 14 |
| Wave 7 | Final queued batch | 3 | 0 | 3 |
| Wave 8 | New content | 0 | 3 active | 3 |
