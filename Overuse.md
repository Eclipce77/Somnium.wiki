# Overuse
 
Overuse is Somnium's penalty system for exhausting stamina. It creates a meaningful risk-reward dynamic — players can push their limits, but going too far has consequences.
 
## The Overuse Cycle
 
Overuse operates on a **rolling 10-minute window**. Each time stamina goes negative, the window resets.
 
### 1. Grace Period (First Depletion)
 
The first time stamina goes negative in a cycle, the player enters a grace period. Stamina goes negative but no Overuse effect is applied. Regen is halted for 5 seconds. This is a warning — the player pushed too far but isn't punished yet.
 
**Exception:** If the ability that caused depletion uses ≥15% of max stamina in a single drain, the grace period is skipped entirely and the player goes straight to Stage 1.
 
### 2. Overuse Stages (Subsequent Depletions)
 
If stamina goes negative again within the 10-minute window, the player enters Overuse:
 
| Stage | Speed | Attack | Exhaustion | Wither |
|-------|-------|--------|------------|--------|
| **Overuse I** | -25% | -20% | 0.05/tick | — |
| **Overuse II** | -40% | -40% | 0.10/tick | — |
| **Overuse III** | -50% | -50% | 0.15/tick | 1 dmg / 2 sec |
 
Each subsequent depletion within the window advances the stage.
 
### 3. Recovery
 
When the Overuse effect is active, **stamina does not regenerate at all**. The player must wait for the effect to expire. After expiration, a regen halt timer applies (stage × 1 minute), then normal regen resumes.
 
### 4. Window Expiry
 
If 10 minutes pass without going negative, the entire cycle resets. The next depletion starts fresh with a grace period.
 
## The Overuse Effect
 
Overuse uses a custom `MobEffect` called "Overuse" that displays as a single effect (Overuse I, II, or III) in the HUD. It applies speed and attack penalties via attribute modifiers, and exhaustion/wither via tick effects.
 
**Not removable by milk.** The Overuse effect can only be removed via `/effect clear` or by waiting for the timer to expire. This prevents trivial counterplay.
 
## Overuse-Exempt Abilities
 
Some abilities (healing, utility, defensive) shouldn't trigger overuse. Mark them exempt:
 
```java
new Properties()
    .activationType(ActivationType.INSTANT)
    .staminaCostExempt(10f)  // Drains 10 stamina but never triggers overuse
```
 
Or use `drainWithoutOveruse()` directly:
 
```java
data.getStaminaData().drainWithoutOveruse(10f);
```
 
## Events
 
Three Forge events fire during the overuse cycle:
 
```java
@SubscribeEvent
public static void onGrace(SomniumOveruseEvent.Grace event) {
    // Player entered grace period — first depletion warning
}
 
@SubscribeEvent
public static void onOveruseEnter(SomniumOveruseEvent.Enter event) {
    int stage = event.getStage();        // 1, 2, or 3
    int duration = event.getEffectDurationTicks();
}
 
@SubscribeEvent
public static void onOveruseLeave(SomniumOveruseEvent.Leave event) {
    int previousStage = event.getPreviousStage();
    // Overuse effects expired — player is recovering
}
```
 
## Configuration
 
Overuse timing is configurable in `somnium-common.toml`:
 
```toml
[overuse]
windowTicks = 12000          # 10 minutes
graceHaltTicks = 100         # 5 seconds
largeDrainThreshold = 0.15   # 15% of max stamina skips grace
```
