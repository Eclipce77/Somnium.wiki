# Abilities — Properties Reference
 
All properties available on `AbilityType.Properties`:
 
| Property | Default | Description |
|----------|---------|-------------|
| `.activationType(ActivationType)` | **Required** | INSTANT, TOGGLE, HOLD, CHARGED, or PASSIVE |
| `.cooldown(int)` | 0 | Cooldown in ticks after activation |
| `.staminaCost(float)` | 0 | Stamina drained on activation |
| `.staminaCostExempt(float)` | 0 | Stamina drained without triggering overuse |
| `.meterCost(ResourceLocation, float)` | — | Drains a custom meter on activation |
| `.icon(ResourceLocation)` | null | 16×16 ability icon texture |
| `.category(AbilityCategory)` | null | Assigns to a custom category bar |
| `.compositionOptOut()` | false | Prevents composition gain from this ability |
| `.enabledOnGrant()` | false | Auto-enables passive when power is granted |
| `.forced()` | false | Forces passive permanently on (implies enabledOnGrant) |
| `.powerXP(int)` | 1 | XP granted to parent power per activation |
| `.levelRequirement(int)` | 0 | Power level required to unlock (0 = none) |
| `.castAnimation(String)` | null | GeckoLib animation name on activation |
| `.persistOnDeath(boolean)` | true | Whether unlock state survives death |
 
## Stamina Cost Variants
 
```java
// Normal drain — triggers overuse if it pushes stamina negative
.staminaCost(15f)
 
// Exempt drain — drains stamina but never triggers overuse
.staminaCostExempt(10f)
 
// Custom meter cost
.meterCost(new ResourceLocation("yourmod", "mana"), 20f)
```
 
## MeterCost Operations
 
For advanced meter manipulation:
 
```java
// Drain (default)
MeterCost.drain(10f)
MeterCost.drain(10f, 5f)  // drain 10, require at least 5
 
// Add
MeterCost.add(5f)
 
// Multiply/Divide
MeterCost.multiply(0.5f)  // halve the meter
MeterCost.divide(2f)      // also halves
 
// Exempt (won't trigger overuse on stamina)
MeterCost.drainExempt(10f)
```
 
## Override Methods
 
| Method | Activation Type | Purpose |
|--------|-----------------|---------|
| `onActivate(ctx)` | INSTANT, TOGGLE, HOLD, CHARGED | Called on activation |
| `onDeactivate(ctx)` | TOGGLE | Called on deactivation |
| `onHoldTick(ctx)` | HOLD | Called every tick while held |
| `onChargeTick(ctx)` | CHARGED | Called every tick while charging |
| `onRelease(ctx)` | HOLD, CHARGED | Called when key is released |
| `onPassiveTick(ctx)` | PASSIVE | Called every tick while enabled |
| `onEnabled(ctx)` | PASSIVE | Called once when toggled on |
| `onDisabled(ctx)` | PASSIVE | Called once when toggled off |
| `applyMeterCosts(data)` | All | Override for custom cost logic |
| `canAffordMeterCosts(data)` | All | Override for custom affordability checks |
 
