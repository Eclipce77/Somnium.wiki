# Tags & Prerequisites
 
## Tags
 
Tags are lightweight labels attached to players. They have no inherent behavior — their power comes from being used as conditions for abilities, prerequisites, and custom logic.
 
### Adding and Removing Tags
 
```java
// Via TagHandler (fires events, syncs automatically)
TagHandler.addTag(player, new ResourceLocation("yourmod", "fire_mastery"));
TagHandler.removeTag(player, new ResourceLocation("yourmod", "fire_mastery"));
 
// Check
boolean has = data.hasTag(new ResourceLocation("yourmod", "fire_mastery"));
```
 
### Common Tag Sources
 
Tags can come from anywhere — items, events, commands, curios, achievements, or custom logic:
 
```java
// From an item's use method
TagHandler.addTag(player, new ResourceLocation("yourmod", "awakened"));
 
// From a Curios item
public void onSomniumEquip(...) {
    TagHandler.addTag(player, MY_TAG);
}
 
// From a command
// /somnium tag add @s yourmod:fire_mastery
```
 
## Prerequisites
 
Prerequisites gate ability **visibility**. An ability with an unmet prerequisite is hidden from the player entirely.
 
### HasTagPrerequisite
 
Shows an ability only when the player has a specific tag:
 
```java
.ability(() -> HIDDEN_BLADE.get(),
    new HasTagPrerequisite(new ResourceLocation("yourmod", "assassin")))
```
 
### HasPowerPrerequisite
 
Shows an ability only when the player has another power:
 
```java
.ability(() -> FUSION_ATTACK.get(),
    new HasPowerPrerequisite(() -> OTHER_POWER.get()))
```
 
### PowerLevelCondition
 
Shows an ability only when the player reaches a power level:
 
```java
.ability(() -> METEOR.get(),
    new PowerLevelCondition(10))
```
 
### Custom Prerequisites
 
Implement the `Prerequisite` interface:
 
```java
public class MyCustomPrerequisite implements Prerequisite {
    @Override
    public boolean isMet(SomniumPlayerData data) {
        return /* your condition */;
    }
 
    @Override
    public Component getDescription() {
        return Component.literal("Requires something custom");
    }
}
```
 
## Unlock Conditions
 
Unlock conditions gate ability **progression**. Unlike prerequisites, the ability is visible but locked until the condition is met.
 
### AbilityUsageCondition
 
Unlocks after using another ability N times:
 
```java
.ability(() -> FIRE_WALL.get(),
    new AbilityUsageCondition(() -> FIREBALL.get(), 10))
```
 
### KillCondition
 
Unlocks after killing N entities:
 
```java
.ability(() -> SOUL_HARVEST.get(),
    new KillCondition(EntityType.ZOMBIE, 50))
```
 
### CompositeCondition
 
Combines multiple conditions (all must be met):
 
```java
.ability(() -> ULTIMATE.get(),
    new CompositeCondition(
        new AbilityUsageCondition(() -> FIREBALL.get(), 20),
        new KillCondition(EntityType.BLAZE, 10)
    ))
```
 
### Custom Unlock Conditions
 
Implement `UnlockCondition`:
 
```java
public class MyCondition implements UnlockCondition {
    @Override
    public boolean checkAndUpdate(SomniumPlayerData data, CompoundTag progress,
                                   LivingDeathEvent event) {
        // Update progress, return true when condition is met
    }
 
    @Override
    public Component getProgressText(CompoundTag progress) {
        return Component.literal("Progress: " + progress.getInt("count") + "/10");
    }
}
```
