# Architecture

## Game Flow

```
TitleScreen.tscn → [Start] → Main.tscn → [Player Dies] → GameOverUI → [Restart] → Main.tscn
                   [Quit]  → Exit        [Level Up]     → UpgradeUI  → [Choose]  → Resume
```

## Scene Tree

```
Main (Node2D)
├── Player (CharacterBody2D)
│   ├── PlayerController — WASD movement, dash with cooldown
│   ├── PlayerHealth — HP, TakeDamage(), invincibility frames, flash
│   ├── PlayerLevel — XP tracking, level-up threshold, signals
│   ├── WeaponBase — auto-targets nearest enemy, fires on timer
│   │   └── (spawns Projectile scenes into scene root)
│   ├── CollisionShape2D
│   └── Sprite2D
├── EnemySpawner (Node2D)
│   └── SpawnTimer — periodic spawn at random position around player
│       └── (spawns EnemyBase scenes into scene root)
├── WaveManager (Node)
│   └── Tracks elapsed time, bumps difficulty every 30s
├── UpgradePool (Node)
│   └── Holds all UpgradeData resources, picks random on level-up
├── UpgradeApplier (Node)
│   └── Applies chosen upgrade effects to player stats
├── UI (CanvasLayer)
│   ├── PlayerHud — HP bar + dash cooldown
│   ├── GameTimer — MM:SS survival time
│   ├── UpgradeUI — 3 upgrade cards on level-up (pauses game)
│   └── GameOverUI — death screen with stats + restart (pauses game)
└── Camera2D — follows player
```

## Enemy Lifecycle

```
EnemySpawner.timeout
  → Instantiate EnemyBase at random position around player
  → EnemyBase._Ready(): AddToGroup("enemy"), init HP from EnemyStats
  → EnemyBase._PhysicsProcess(): chase player (direction × speed)
  → ContactDamage: Area2D overlap → player.TakeDamage()
  → Projectile hits → EnemyBase.TakeDamage() → flash red
  → HP <= 0 → emit Died signal → drop XpGem → QueueFree()
```

## Projectile Lifecycle

```
WeaponBase.AttackTimer.timeout
  → Find nearest enemy in group "enemy" within range
  → Instantiate Projectile, set Direction + Speed + Damage
  → Add to scene root (not player child)
  → Projectile._PhysicsProcess(): move in Direction
  → BodyEntered (enemy group) → enemy.TakeDamage() → decrement pierce
  → Pierce < 0 or lifetime exceeded → QueueFree()
```

## XP & Level-Up Flow

```
Enemy dies → drops XpGem at death position
  → XpGem._PhysicsProcess(): if player within MagnetRadius, move toward player
  → XpGem.BodyEntered (player) → player.Call("AddXp", value) → QueueFree()
  → PlayerLevel.AddXp() → emit XpChanged
  → If XP >= threshold → emit LevelUp → reset XP → increase threshold
  → Main.cs receives LevelUp → UpgradePool.GetRandomUpgrades(3) → UpgradeUI.Show()
  → Player picks upgrade → UpgradeApplier.ApplyUpgrade() → modify stats
```

## Difficulty Scaling

```
WaveManager._Process()
  → Track elapsed time
  → Every 30s: DifficultyLevel++, emit DifficultyIncreased
  → Spawn rate × 0.9 (faster), Enemy HP × 1.1, Enemy speed × 1.05
```

## Enemy Variants

| Variant | HP | Speed | Damage | XP | Style |
|---------|-----|-------|--------|-----|-------|
| Bat | 15 | 130 | 5 | 3 | Fast glass cannon |
| Zombie | 50 | 50 | 15 | 8 | Slow tank |
| Skeleton | 30 | 80 | 10 | 5 | Balanced |

## Upgrade Effects

| Effect | Target | Action |
|--------|--------|--------|
| DamageUp | WeaponStats.Damage | × 1.2 |
| SpeedUp | PlayerController.MoveSpeed | × 1.15 |
| CooldownDown | WeaponStats.Cooldown | × 0.85 |
| ExtraProjectile | WeaponStats.ProjectileCount | + 1 |
| HealthRestore | PlayerHealth | Heal 20 HP |
| PickupRadius | MagnetRadius | × 1.25 |
| MaxHealthUp | PlayerHealth.MaxHealth | + 10 |
| Pierce | WeaponStats.Pierce | + 1 |
