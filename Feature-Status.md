# Feature Status

_Last updated: 2026-03-16 (Shepherd run ~08:00)_

## Core Gameplay

| System | Status | Issues | Agent |
|--------|--------|--------|-------|
| PlayerStats resource | :white_check_mark: Merged | #142 | GLM |
| PlayerController (movement, dash) | :white_check_mark: Merged | #144 | GLM |
| PlayerHealth (HP, iframes, signals) | :white_check_mark: Merged | #145 | Kimi |
| PlayerHud (HP bar, dash cooldown) | :white_check_mark: Merged | #146 | Qwen |
| PlayerLevel (XP, level-up) | :white_check_mark: Merged | #160 | GLM |

## Enemy System

| System | Status | Issues | Agent |
|--------|--------|--------|-------|
| EnemyStats resource | :white_check_mark: Merged | #151 | GLM |
| EnemyBase (chase AI, health, flash) | :white_check_mark: Merged | #152 | Qwen |
| ContactDamage (area damage) | :white_check_mark: Merged | #153 | Kimi |
| EnemySpawner (periodic spawn) | :white_check_mark: Merged | #154 | GLM |
| Enemy group + XP drop | :white_check_mark: Merged | #162 | Qwen |
| Enemy Variants (Bat/Zombie/Skeleton) | :white_check_mark: Merged | #177 | GLM |
| Boss Enemy (charge attack, HP bar) | :white_check_mark: Merged | #179 | — |
| Wave spawner (escalating difficulty) | :white_check_mark: Merged | #197 | Qwen |

## Weapon System

| System | Status | Issues | Agent |
|--------|--------|--------|-------|
| WeaponStats resource | :white_check_mark: Merged | #157 | Kimi |
| Projectile (move, hit, pierce) | :white_check_mark: Merged | #158 | GLM |
| WeaponBase (auto-target, fire) | :white_check_mark: Merged | #159 | Qwen |
| Garlic Aura (passive AOE) | :white_check_mark: Merged | #180 | GLM |
| Holy Water (ground pool) | :construction: PR #2 Open | #181 | Shepherd |
| Whip (melee arc) | :white_check_mark: Merged | #182 | Kimi |
| Lightning Ring (orbiting orbs) | :white_check_mark: Merged | #193 | — |
| Cross Boomerang (returning projectile) | :white_check_mark: Merged | #194 | — |
| Fire Bolt (piercing fireball) | :white_check_mark: Merged | #199 | GLM |
| Magic Missile (homing projectile) | :white_check_mark: Merged | #200 | — |
| Axe (arcing thrown weapon) | :white_check_mark: Merged | #201 | — |
| Bible (orbiting books) | :white_check_mark: Merged | #202 | — |
| Knife (short-range stab) | :white_check_mark: Merged | #208 | GLM |

## Upgrade System

| System | Status | Issues | Agent |
|--------|--------|--------|-------|
| UpgradeData + EffectType enum | :white_check_mark: Merged | #169 | Kimi |
| UpgradePool (random selection) | :white_check_mark: Merged | #170 | GLM |
| UpgradeUI (card selection screen) | :white_check_mark: Merged | #171 | Qwen |
| UpgradeApplier (apply effects) | :white_check_mark: Merged | #172 | Kimi |

## Game Loop

| System | Status | Issues | Agent |
|--------|--------|--------|-------|
| WaveManager + difficulty scaling | :white_check_mark: Merged | #161 | GLM |
| Main scene wiring | :white_check_mark: Merged | #167 | Qwen |
| Game Over screen | :white_check_mark: Merged | #176 | Kimi |
| Title screen | :white_check_mark: Merged | #178 | Qwen |
| Level up (XP threshold → upgrade choice) | :white_check_mark: Merged | #192 | — |
| Integration: all systems wired | :white_check_mark: Merged | #206 | — |

## Passives

| System | Status | Issues | Agent |
|--------|--------|--------|-------|
| Health regeneration | :white_check_mark: Merged | #198 | — |
| Armor (flat damage reduction) | :white_check_mark: Merged | #203 | — |
| Movement speed boost | :white_check_mark: Merged | #209 | Qwen |

## VFX & Polish (Wave 3)

| System | Status | Issues | Agent |
|--------|--------|--------|-------|
| Enemy death explosion | :white_check_mark: Merged | #205 | — |
| Level-up flash | :white_check_mark: Merged | #207 | Kimi |
| Weapon pickup glow | :arrows_counterclockwise: In Queue | #210 | — |

## Map & Camera (Wave 3)

| System | Status | Issues | Agent |
|--------|--------|--------|-------|
| Arena boundaries (invisible walls) | :white_check_mark: Merged | #204 | — |
| Camera smooth zoom (enemy count) | :arrows_counterclockwise: In Queue | #211 | — |

## Testing & Infrastructure

| System | Status | Issues | Agent |
|--------|--------|--------|-------|
| GdUnit4 setup | :white_check_mark: Merged | #148 | GLM |
| Headless scene verification | :white_check_mark: Merged | #163 | Kimi |
| Smoke test scene | :white_check_mark: Merged | #165 | Kimi |
| Gameplay simulation test | :white_check_mark: Merged | #166 | Qwen |
| GameplayLogger / transcript | :white_check_mark: Merged | #175 | GLM |
| PlaySession (60s headless transcript) | :white_check_mark: Merged | #195 | — |

## UI & Effects

| System | Status | Issues | Agent |
|--------|--------|--------|-------|
| Pause menu (ESC toggle) | :white_check_mark: Merged | #183 | Kimi |
| Screen shake on damage | :white_check_mark: Merged | #184 | GLM |
| Damage numbers (floating text) | :white_check_mark: Merged | #185, #196 | — |
| Audio manager (BGM + SFX) | :white_check_mark: Merged | #186 | — |
| Minimap (player + enemy dots) | :white_check_mark: Merged | #191 | — |

## Pickups & Quality of Life

| System | Status | Issues | Agent |
|--------|--------|--------|-------|
| XP gem magnet | :white_check_mark: Merged | #187 | — |
| Survival timer HUD | :white_check_mark: Merged | #188 | — |
| Kill counter + stats tracking | :white_check_mark: Merged | #189 | — |
| High score persistence | :white_check_mark: Merged | #190 | — |

## Addons

| Addon | Status | Issues |
|-------|--------|--------|
| Phantom Camera | :hourglass: Pending | #149 |
| GdUnit4 NuGet packages | :white_check_mark: Merged | #148 |
