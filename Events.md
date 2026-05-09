# Events
 
Somnium fires several Forge events on `MinecraftForge.EVENT_BUS` that addon developers can subscribe to.
 
## Overuse Events
 
### SomniumOveruseEvent.Grace
Fired when a player enters the grace period (first stamina depletion in a cycle).
 
```java
@SubscribeEvent
public static void onGrace(SomniumOveruseEvent.Grace event) {
    ServerPlayer player = event.getPlayer();
    // Play a warning sound, show a message, etc.
}
```
 
### SomniumOveruseEvent.Enter
Fired when a player enters a new overuse stage.
 
```java
@SubscribeEvent
public static void onOveruseEnter(SomniumOveruseEvent.Enter event) {
    ServerPlayer player = event.getPlayer();
    int stage = event.getStage();                  // 1, 2, or 3
    int durationTicks = event.getEffectDurationTicks();
}
```
 
### SomniumOveruseEvent.Leave
Fired when overuse effects expire.
 
```java
@SubscribeEvent
public static void onOveruseLeave(SomniumOveruseEvent.Leave event) {
    ServerPlayer player = event.getPlayer();
    int previousStage = event.getPreviousStage();
}
```
 
## Composition Events
 
### SomniumCompositionEvent
Fired whenever a player's composition changes.
 
```java
@SubscribeEvent
public static void onComposition(SomniumCompositionEvent event) {
    ServerPlayer player = event.getPlayer();
    double oldValue = event.getOldValue();
    double newValue = event.getNewValue();
    double gained = event.getAmountGained();
    CompositionSource source = event.getSource();   // ABILITY_USE, STAMINA_RECOVERY, etc.
    boolean maxStaminaChanged = event.didWholeNumberChange();
}
```
 
## Power Level Events
 
### SomniumPowerLevelEvent
Fired when a power's level increases.
 
```java
@SubscribeEvent
public static void onPowerLevelUp(SomniumPowerLevelEvent event) {
    ServerPlayer player = event.getPlayer();
    ResourceLocation powerKey = event.getPowerKey();
    int oldLevel = event.getOldLevel();
    int newLevel = event.getNewLevel();
}
```
 
## Ability Bar Events
 
### AbilityEquippedEvent
Fired when a player places an ability in a bar slot.
 
### AbilityUnequippedEvent
Fired when a player removes an ability from a bar slot.
 
## Vanilla Forge Events Used
 
Somnium also listens to standard Forge events internally. Addon developers can subscribe to these for additional integration:
 
- `PlayerEvent.Clone` — data persistence on death/dimension change
- `LivingDeathEvent` — composition death penalty, kill-based progression
- `TickEvent.PlayerTickEvent` — stamina regen, meter ticking, composition scaling
- `AttachCapabilitiesEvent<Entity>` — player data attachment
