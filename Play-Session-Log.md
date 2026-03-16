# Play Session Log

This page is automatically updated by the integration pipeline after each successful build.

The [GameplayLogger](https://github.com/GiantCroissant-Lunar/vampire-mini-build/issues/175) runs a 60-second headless play session and records all game interactions.

## Latest Transcript

_Awaiting first integration run with PlaySession scene._

See also: [Pinned Issue #174](https://github.com/GiantCroissant-Lunar/vampire-mini-build/issues/174)

## Expected Output Format

```
[  0.0s] === PLAY SESSION START ===
[  0.0s] Player spawned at (0, 0)
[  0.0s] EnemySpawner active — interval: 2.0s, max: 30
[  0.0s] WeaponBase active — damage: 10, cooldown: 1.0s
[  2.1s] ENEMY_SPAWN: Enemy#1 at (423, -201)
[  3.0s] WEAPON_FIRE: Projectile → Enemy#1
[  3.2s] PROJECTILE_HIT: Enemy#1 (HP: 30 → 20)
[  6.1s] ENEMY_KILLED: Enemy#1 — dropped XP gem (+5)
[  6.4s] XP_PICKUP: +5 XP (5/20)
[  8.0s] CONTACT_DAMAGE: Enemy hit player for 10 (HP: 100 → 90)
[ 20.0s] LEVEL_UP: Level 1 → 2
[ 20.0s] UPGRADE_APPLIED: Damage Up (+20%)
[ 30.0s] DIFFICULTY_UP: Level 1
[ 60.0s] === PLAY SESSION END ===
[ 60.0s] SUMMARY:
           Survival: 60s | HP: 80/100 | Level: 3 | Kills: 12
```
