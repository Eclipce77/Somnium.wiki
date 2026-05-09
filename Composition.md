# Composition
 
Composition is a permanent growth stat unique to each player. It directly determines stamina capacity and awards bonus health at high values.
 
## How It Works
 
Composition starts at 0 and increases through gameplay. Every point of composition adds 1 to max stamina:
 
```
Max Stamina = 100 (base) + Composition
```
 
At composition 500, a player has 600 max stamina. At 1000, they have 1100.
 
Additionally, every 1000 composition grants 1 bonus max health (0.5 hearts).
 
## Growth Sources
 
Composition grows through three built-in sources. All gains are multiplied by a diminishing returns multiplier.
 
| Source | Base Gain | When |
|--------|-----------|------|
| Ability Use | 0.05 | Each ability activation |
| Stamina Recovery | 0.5 | Each full 0→max recovery cycle |
| Overuse Survival | 5.0 × stage | When overuse effects expire |
 
### Milestone Grants
 
Addon developers can grant composition for custom milestones:
 
```java
CompositionData comp = data.getComposition();
comp.addGrowth(50.0, CompositionSource.MILESTONE);
```
 
## Diminishing Returns
 
All gains are multiplied by: `1.0 / (1.0 + (composition / 1000.0))`
 
| Composition | Multiplier | Effective Gain per Ability Use |
|-------------|------------|-------------------------------|
| 0           | 1.00       | 0.050                         |
| 500         | 0.67       | 0.033                         |
| 1000        | 0.50       | 0.025                         |
| 2000        | 0.33       | 0.017                         |
| 5000        | 0.17       | 0.008                         |
 
There is no hard cap — composition grows forever, but gains shrink smoothly.
 
## Composition Opt-Out
 
Some abilities shouldn't grant composition (e.g., utility or informational abilities):
 
```java
new Properties()
    .activationType(ActivationType.INSTANT)
    .compositionOptOut()  // This ability won't grant composition on use
```
 
## Death Penalty
 
By default, players lose 5% of composition on death, capped at 50 points. This is controlled by:
 
- **Gamerule:** `somniumCompositionLossOnDeath` (default: true). Set to false to disable loss entirely.
- **Config:** `somnium-common.toml` → `death_penalty.lossPercent` and `death_penalty.lossCap`
## Events
 
```java
@SubscribeEvent
public static void onCompositionGrowth(SomniumCompositionEvent event) {
    double gained = event.getAmountGained();
    CompositionSource source = event.getSource();
    
    if (event.didWholeNumberChange()) {
        // Max stamina just increased by 1
    }
}
```
 
## Accessing Composition
 
```java
CompositionData comp = data.getComposition();
double value = comp.getValue();              // Raw value (double precision)
int intValue = comp.getIntValue();           // Integer part (for stamina)
double multiplier = comp.getGrowthMultiplier(); // Current diminishing multiplier
float maxStamina = comp.getEffectiveMaxStamina(); // 100 + intValue
```
 
## GUI Display
 
Composition is displayed in the top-right of the ability inventory as "Comp: N" in gold text, right-aligned.
 
## Commands
 
```
/somnium composition get [player]              — View composition stats
/somnium composition set <player> <value>       — Set directly
/somnium composition add <player> <amount>      — Add directly (no diminishing)
/somnium composition reset <player>             — Reset to 0
```
