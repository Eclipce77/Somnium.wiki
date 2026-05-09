# Passive Abilities
 
Passive abilities run continuously while enabled. They tick every server tick and can be toggled by the player unless forced.
 
## Basic Passive
 
```java
public class NightVisionPassive extends AbilityType {
    public NightVisionPassive() {
        super(new Properties()
            .activationType(ActivationType.PASSIVE)
            .icon(new ResourceLocation("yourmod", "textures/ability/night_vision.png"))
        );
    }
 
    @Override
    public void onPassiveTick(AbilityActivationContext context) {
        context.getPlayer().addEffect(
            new MobEffectInstance(MobEffects.NIGHT_VISION, 400, 0, true, false, true));
    }
 
    @Override
    public void onDisabled(AbilityActivationContext context) {
        context.getPlayer().removeEffect(MobEffects.NIGHT_VISION);
    }
}
```
 
## Passive Modes
 
### Default (Manual Toggle)
The player must manually enable the passive in the Passives tab of the ability inventory:
```java
new Properties().activationType(ActivationType.PASSIVE)
```
 
### Enabled On Grant
Automatically enabled when the player receives the power. The player can still toggle it off:
```java
new Properties().activationType(ActivationType.PASSIVE).enabledOnGrant()
```
 
### Forced
Always active while the player has the power. Cannot be toggled off:
```java
new Properties().activationType(ActivationType.PASSIVE).forced()
```
> Note: `.forced()` implies `.enabledOnGrant()`.
 
## Callbacks
 
| Method | When It Fires |
|--------|---------------|
| `onPassiveTick()` | Every server tick while enabled |
| `onEnabled()` | Once when the passive is toggled on |
| `onDisabled()` | Once when the passive is toggled off |
 
## Passives in the GUI
 
Passives appear in the Passives tab (third right-side tab, book icon) of the ability inventory. Players toggle them with a checkbox. Forced passives show as permanently checked.
 
## Stamina and Passives
 
Passives can have stamina costs that drain continuously:
```java
new Properties()
    .activationType(ActivationType.PASSIVE)
    .staminaCost(0.1f)  // Drains 0.1 stamina per tick while active
```
 
If the player runs out of stamina, passive abilities with stamina costs are automatically disabled.
 
