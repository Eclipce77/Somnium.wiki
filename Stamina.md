# Stamina
 
Stamina is the universal resource that powers all abilities. It drains when abilities are used and regenerates over time.
 
## How It Works
 
Every player starts with a base of 100 stamina. As [Composition](Composition) grows, max stamina increases (1 composition = 1 extra stamina).
 
Stamina regenerates automatically after a short delay when not being used. The default regen rate fills from 0 to max in approximately 3 minutes.
 
## Using Stamina in Abilities
 
```java
// Simple stamina cost
new Properties()
    .activationType(ActivationType.INSTANT)
    .staminaCost(15f)  // Drains 15 stamina on use
 
// Exempt cost — drains but won't trigger overuse
new Properties()
    .activationType(ActivationType.INSTANT)
    .staminaCostExempt(10f)  // For utility/defensive abilities
```
 
## Stamina Can Go Negative
 
Unlike traditional resource systems, Somnium allows abilities to be used even when the player doesn't have enough stamina to cover the full cost. If a player has 5 stamina and uses a 15-cost ability, their stamina goes to -10. This pushes them into the [Overuse](Overuse) system.
 
The only condition that blocks ability use is being **already negative** (already in grace or overuse).
 
## Drain Modifier
 
Transformations and curio items can modify the drain rate:
 
```java
StaminaData stamina = data.getStaminaData();
stamina.setDrainModifier(0.5f);  // All drains cost 50% less
stamina.setDrainModifier(1.5f);  // All drains cost 50% more
stamina.setDrainModifier(1.0f);  // Normal (default)
```
 
## HUD Display
 
The stamina bar renders next to the ability bar on the HUD. It uses three visual states:
 
- **White fill** — Normal, positive stamina
- **Red fill** — Negative stamina (fills proportionally to how negative)
- **Overuse overlay** — Timer bar counting down during overuse
## Accessing Stamina Data
 
```java
SomniumPlayerData data = SomniumCapability.get(player);
StaminaData stamina = data.getStaminaData();
 
float current = stamina.getValue();       // Can be negative
float max = stamina.getMaxValue();        // Base + composition
float fraction = stamina.getFraction();   // 0.0 to 1.0, clamped
boolean empty = stamina.isEmpty();        // value <= 0
```
 
## Commands
 
```
/somnium meter stamina get <player>           — View stamina values
/somnium meter stamina set <player> <value>   — Set stamina directly
/somnium meter stamina add <player> <amount>  — Add stamina
/somnium meter stamina max <player> <max>     — Set max stamina
```
 
## See Also
 
- [Overuse](Overuse) — What happens when stamina goes negative
- [Composition](Composition) — How max stamina grows over time
