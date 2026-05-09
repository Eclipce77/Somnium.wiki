# Configuration
 
Somnium uses Forge's config system with a common (server-side) config file.
 
## Config File
 
Located at `config/somnium-common.toml` after first launch.
 
## Death Penalty
 
```toml
[death_penalty]
# Percentage of composition lost on death (0.0 - 1.0)
lossPercent = 0.05
 
# Maximum composition points lost on death
lossCap = 50.0
```
 
> The gamerule `somniumCompositionLossOnDeath` (default: true) must also be enabled for death loss to apply.
 
## Composition Growth
 
```toml
[composition]
# Base composition gained per ability activation
gainAbilityUse = 0.05
 
# Base composition gained per full stamina recovery cycle
gainStaminaRecovery = 0.5
 
# Base composition gained per overuse stage survived
gainOveruseSurvival = 5.0
 
# Diminishing returns divisor. At this composition value, gains are 50% of base.
diminishingDivisor = 1000.0
 
# Composition needed for +1 max health. 0 = disabled.
healthPerComposition = 1000
```
 
## Overuse Timing
 
```toml
[overuse]
# Duration of the overuse window in ticks (12000 = 10 minutes)
windowTicks = 12000
 
# Regen halt duration during grace period in ticks (100 = 5 seconds)
graceHaltTicks = 100
 
# Drain percentage of max stamina that skips grace (0.15 = 15%)
largeDrainThreshold = 0.15
```
 
## Gamerules
 
| Gamerule | Default | Description |
|----------|---------|-------------|
| `somniumCompositionLossOnDeath` | true | Whether players lose composition on death |
 
Set via: `/gamerule somniumCompositionLossOnDeath false`
 
## Accessing Config Values
 
Addon developers can read Somnium's config values:
 
```java
double deathLoss = SomniumCommonConfig.DEATH_LOSS_PERCENT.get();
int windowTicks = SomniumCommonConfig.OVERUSE_WINDOW_TICKS.get();
```
