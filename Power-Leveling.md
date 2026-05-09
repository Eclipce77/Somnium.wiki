# Power Leveling
 
Power Leveling is an optional per-power progression system. When enabled, abilities within a power grant XP on use, and individual abilities can require minimum power levels to unlock.
 
## Enabling Power Leveling
 
Add `.powerLevelEnabled()` to your Power builder:
 
```java
public static final RegistryObject<Power> FIRE = POWERS.register("fire",
    () -> Power.builder()
        .displayName(Component.literal("Fire"))
        .powerLevelEnabled()  // Enables XP/leveling for this power
        .ability(() -> FIREBALL.get())
        .ability(() -> FIRE_WALL.get())
        .ability(() -> METEOR.get())
        .build());
```
 
When enabled, the player's power level and XP bar are displayed in the ability inventory GUI when this power's tab is selected.
 
## XP and Levels
 
Each ability activation grants power XP to the parent power. The default is 1 XP per activation, configurable via `.powerXP(int)` on the ability:
 
```java
public class FireballAbility extends AbilityType {
    public FireballAbility() {
        super(new Properties()
            .activationType(ActivationType.INSTANT)
            .staminaCost(10f)
            .powerXP(2)  // Grants 2 XP to the parent power per use
        );
    }
}
```
 
### XP Curve
 
The XP required to reach each level follows the formula: `BASE_XP × level^1.5`
 
| Level | Total XP Required |
|-------|-------------------|
| 1     | 100               |
| 3     | 520               |
| 5     | 1,118             |
| 10    | 3,162             |
| 20    | 8,944             |
 
## Level Requirements on Abilities
 
Abilities can require a minimum power level to unlock:
 
```java
public class MeteorAbility extends AbilityType {
    public MeteorAbility() {
        super(new Properties()
            .activationType(ActivationType.INSTANT)
            .staminaCost(30f)
            .levelRequirement(10)  // Requires power level 10
            .powerXP(5)            // Grants 5 XP (more for powerful abilities)
        );
    }
}
```
 
You can also use `PowerLevelCondition` as a prerequisite in the Power builder:
 
```java
.ability(() -> METEOR.get(), new PowerLevelCondition(10))
```
 
## Querying Power Level
 
```java
SomniumPlayerData data = SomniumCapability.get(player);
PowerProgress progress = data.getPowerProgress();
 
ResourceLocation powerKey = new ResourceLocation("yourmod", "fire");
int level = progress.getLevel(powerKey);
double xp = progress.getXP(powerKey);
double progressFraction = progress.getLevelProgress(powerKey); // 0.0 to 1.0
```
 
## Events
 
`SomniumPowerLevelEvent` fires on the Forge event bus when a power levels up:
 
```java
@SubscribeEvent
public static void onPowerLevelUp(SomniumPowerLevelEvent event) {
    ServerPlayer player = event.getPlayer();
    int newLevel = event.getNewLevel();
    ResourceLocation power = event.getPowerKey();
    // Play a sound, send a message, unlock content, etc.
}
```
 
## Commands
 
```
/somnium powerlevel get <player> <power>        — View current level and XP
/somnium powerlevel setlevel <player> <power> <level>  — Set level directly
/somnium powerlevel addxp <player> <power> <amount>    — Add XP
```
 
