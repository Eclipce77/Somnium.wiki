# Transformations

Transformations are a specialized ability type for shape-shifting, form changes, and powered states. They extend `TransformationAbilityType` and carry visual data that addon developers can use for custom rendering.

## Creating a Transformation

```java
public class DragonFormAbility extends TransformationAbilityType {

    public DragonFormAbility() {
        super(createProps());
    }

    private static TransformationProperties createProps() {
        TransformationProperties props = new TransformationProperties();
        props.activationType(ActivationType.TOGGLE);
        props.staminaCost(10f);
        props.cooldown(100);
        props.visualData(TransformationData.builder()
            .transformedTexture(new ResourceLocation("yourmod",
                "textures/entity/dragon_form.png"))
            .modelScale(1.5f)
            .build());
        return props;
    }

    @Override
    public void onTransformComplete(AbilityActivationContext context) {
        ServerPlayer player = context.getPlayer();
        player.addEffect(new MobEffectInstance(MobEffects.DAMAGE_RESISTANCE, -1, 1));
        player.addEffect(new MobEffectInstance(MobEffects.MOVEMENT_SPEED, -1, 1));
    }

    @Override
    public void onDeTransformStart(AbilityActivationContext context) {
        ServerPlayer player = context.getPlayer();
        player.removeEffect(MobEffects.DAMAGE_RESISTANCE);
        player.removeEffect(MobEffects.MOVEMENT_SPEED);
    }
}
```

> **Note:** `TransformationProperties` is used instead of `Properties` because the parent builder methods return `Properties`, which doesn't have the `.visualData()` method. The static factory pattern (`createProps()`) preserves the correct type.

## TransformationData

Visual data attached to a transformation. Addon developers read this data to implement their own rendering:

```java
TransformationData.builder()
    .transformedTexture(new ResourceLocation("yourmod", "textures/entity/form.png"))
    .modelScale(1.2f)     // Scale multiplier
    .build()
```

## Transformation Phases

Transformations go through phases: `IDLE` → `TRANSFORMING` → `TRANSFORMED` → `DETRANSFORMING` → `IDLE`. Override phase callbacks to run logic at each step:

```java
@Override
public void onTransformStart(AbilityActivationContext context) { /* Begin transforming */ }

@Override
public void onTransformComplete(AbilityActivationContext context) { /* Fully transformed */ }

@Override
public void onDeTransformStart(AbilityActivationContext context) { /* Begin reverting */ }

@Override
public void onDeTransformComplete(AbilityActivationContext context) { /* Fully reverted */ }
```

## Transformation Triggers

Automatic triggers can be attached to transformations:

```java
// Auto-transform when health drops below 20%
new HealthThresholdTrigger(0.2f)

// Auto-transform after a time delay
new TimeTrigger(100)  // 5 seconds

// Combine triggers
new CompositeTrigger(trigger1, trigger2)
```

## Custom Rendering

Somnium provides the `TransformationData` infrastructure (texture, scale, visual properties) but does **not** include a built-in render layer. Addon developers implement their own rendering by reading from `ClientAbilityData`:

```java
SomniumPlayerData data = ClientAbilityData.getLocalData();
if (data != null && data.hasActiveTransformation()) {
    ResourceLocation key = data.getActiveTransformation();
    AbilityType type = SomniumRegistries.getAbilityValue(key);
    if (type instanceof TransformationAbilityType transType) {
        TransformationData visual = transType.getVisualData();
        // Use visual.getTransformedTexture(), visual.getModelScale(), etc.
    }
}
```

## Transformation Bar

Transformations have their own 6-slot bar in the HUD, toggled via a dedicated keybind. Players can assign transformations from the inventory and activate them with slot keys.

## Only One Active Transformation

Only one transformation can be active at a time. Activating a new transformation while one is active will deactivate the current one first.