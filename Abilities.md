# Abilities
 
Abilities are the core actions players perform. Every ability extends `AbilityType` and is configured through `AbilityType.Properties`.
 
## Activation Types
 
| Type | Behavior | Key Override Methods |
|------|----------|---------------------|
| `INSTANT` | Fires once on key press | `onActivate()` |
| `TOGGLE` | Switches on/off on key press | `onActivate()`, `onDeactivate()` |
| `HOLD` | Active while key is held | `onActivate()`, `onHoldTick()`, `onRelease()` |
| `CHARGED` | Charges while held, fires on release | `onActivate()`, `onChargeTick()`, `onRelease()` |
| `PASSIVE` | Runs continuously when enabled | `onPassiveTick()`, `onEnabled()`, `onDisabled()` |
 
See detailed guides: [Standard Abilities](Abilities-Standard) · [Transformations](Abilities-Transformations) · [Passives](Abilities-Passives)
 
## Creating an Ability
 
Every ability is a class that extends `AbilityType`:
 
```java
public class FireballAbility extends AbilityType {
    public FireballAbility() {
        super(new Properties()
            .activationType(ActivationType.INSTANT)
            .cooldown(40)        // 2 seconds
            .staminaCost(15f)
            .icon(new ResourceLocation("yourmod", "textures/ability/fireball.png"))
        );
    }
 
    @Override
    public void onActivate(AbilityActivationContext context) {
        ServerPlayer player = context.getPlayer();
        // Your ability logic here
    }
}
```
 
## Registration
 
Abilities are registered via `DeferredRegister`, then added to a Power:
 
```java
public static final DeferredRegister<AbilityType> ABILITIES =
    DeferredRegister.create(SomniumRegistries.ABILITY_TYPE_KEY, "yourmod");
 
public static final RegistryObject<AbilityType> FIREBALL =
    ABILITIES.register("fireball", FireballAbility::new);
```
 
## AbilityActivationContext
 
Every callback receives an `AbilityActivationContext` with:
 
```java
context.getPlayer()       // ServerPlayer who activated
context.getAbilityType()  // The AbilityType instance
context.getAbilityKey()   // ResourceLocation registry key
context.getData()         // SomniumPlayerData for the player
```
 
## Full Properties Reference
 
See [Abilities — Properties Reference](Abilities-Properties) for all available properties.
