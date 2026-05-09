# Standard Abilities

Standard abilities use one of the four non-passive activation types: Instant, Toggle, Hold, or Charged.

## Instant

Fires once immediately on key press. The simplest activation type.

```java
public class HealAbility extends AbilityType {
    public HealAbility() {
        super(new Properties()
            .activationType(ActivationType.INSTANT)
            .cooldown(200)       // 10 seconds
            .staminaCost(25f)
        );
    }

    @Override
    public void onActivate(AbilityActivationContext context) {
        ServerPlayer player = context.getPlayer();
        player.heal(10.0f);  // Heal 5 hearts
    }
}
```

## Toggle

Switches between active and inactive states on key press.

```java
public class ShieldAbility extends AbilityType {
    public ShieldAbility() {
        super(new Properties()
            .activationType(ActivationType.TOGGLE)
            .staminaCost(5f)   // Drains 5 stamina per activation
        );
    }

    @Override
    public void onActivate(AbilityActivationContext context) {
        // Called when toggled ON
        context.getPlayer().addEffect(
            new MobEffectInstance(MobEffects.DAMAGE_RESISTANCE, -1, 1, true, false));
    }

    @Override
    public void onDeactivate(AbilityActivationContext context) {
        // Called when toggled OFF
        context.getPlayer().removeEffect(MobEffects.DAMAGE_RESISTANCE);
    }
}
```

## Hold

Active while the key is held down. Fires `onHoldTick()` every server tick.

```java
public class FlamethrowerAbility extends AbilityType {
    public FlamethrowerAbility() {
        super(new Properties()
            .activationType(ActivationType.HOLD)
            .staminaCost(0.5f)  // Drains per tick while held
        );
    }

    @Override
    public void onActivate(AbilityActivationContext context) {
        // Called once on initial press
    }

    @Override
    public void onHoldTick(AbilityActivationContext context) {
        // Called every tick while key is held
        ServerPlayer player = context.getPlayer();
        // Spawn flame particles, damage entities in front, etc.
    }

    @Override
    public void onRelease(AbilityActivationContext context) {
        // Called when key is released
    }
}
```

## Charged

Charges while the key is held, then fires on release. Use `context.getChargeTicks()` to read charge duration.

```java
public class ChargedBlastAbility extends AbilityType {
    private static final int MAX_CHARGE = 60; // 3 seconds

    public ChargedBlastAbility() {
        super(new Properties()
            .activationType(ActivationType.CHARGED)
            .staminaCost(20f)
        );
    }

    @Override
    public void onChargeTick(AbilityActivationContext context) {
        // Called every tick while charging
        // Optional: play charging sounds or particles
    }

    @Override
    public void onRelease(AbilityActivationContext context) {
        int chargeTicks = context.getChargeTicks();
        float power = Math.min(1.0f, (float) chargeTicks / MAX_CHARGE);
        // Scale damage/effect by charge amount
        float damage = 5.0f + (15.0f * power); // 5-20 damage based on charge
    }
}
```

## Ability Bar

Players assign abilities to a 6-slot bar via the ability inventory (default key: P). Abilities are activated using keybinds (default: Z, X, C, V, B, N). The bar supports paging for players with many abilities.

## See Also

- [Transformations](Abilities-Transformations) — Shape-shifting abilities
- [Passives](Abilities-Passives) — Always-on effects
- [Properties Reference](Abilities-Properties) — Full property list