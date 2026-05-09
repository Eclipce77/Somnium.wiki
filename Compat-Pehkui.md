# Pehkui Compatibility
 
Somnium provides optional integration with [Pehkui](https://modrinth.com/mod/pehkui) for entity scaling during transformations and ability effects.
 
## Setup
 
### build.gradle
 
```groovy
repositories {
    maven { url = "https://jitpack.io" }
}
 
dependencies {
    compileOnly fg.deobf("com.github.Virtuoel:Pehkui:3.8.2-1.20.1-forge")
}
```
 
> **Note:** Use `compileOnly` only. Pehkui's mixins can cause crashes in dev environments with Parchment mappings. It works correctly in production (SRG mappings). Test Pehkui integration by building the jar and running it in a standard Minecraft instance.
 
## ScaleConfig
 
`ScaleConfig` is a data class that defines a complete scaling operation:
 
```java
// Uniform scale (all dimensions)
ScaleConfig config = ScaleConfig.uniform(2.0f, 20);  // 2x size, 20 tick transition
 
// Custom per-dimension scaling
ScaleConfig config = ScaleConfig.builder()
    .width(1.5f)
    .height(2.0f)
    .reach(1.5f)
    .motion(0.8f)
    .transitionTicks(40)  // 2 second smooth transition
    .build();
 
// Apply to an entity
config.apply(player);
 
// Revert to normal
config.revert(player);
```
 
## PehkuiHelper
 
Provides direct access to all 11 Pehkui scale types:
 
```java
// Instant scaling
PehkuiHelper.setModelWidth(player, 1.5f);
PehkuiHelper.setModelHeight(player, 2.0f);
 
// Smooth transition
PehkuiHelper.setModelWidth(player, 1.5f, 20);  // 20 tick transition
 
// Reset all scales
PehkuiHelper.resetAllScales(player);
```
 
### Available Scale Types
 
`modelWidth`, `modelHeight`, `width`, `height`, `reach`, `motion`, `stepHeight`, `projectile`, `knockback`, `defense`, `attack`
 
## Usage with Transformations
 
Scale players during transformations:
 
```java
public class GiantFormAbility extends TransformationAbilityType {
    private static final ScaleConfig SCALE = ScaleConfig.uniform(2.5f, 30);
 
    @Override
    public void onTransformComplete(AbilityActivationContext context) {
        if (PehkuiCompat.isLoaded()) {
            SCALE.apply(context.getPlayer());
        }
    }
 
    @Override
    public void onDeTransformStart(AbilityActivationContext context) {
        if (PehkuiCompat.isLoaded()) {
            SCALE.revert(context.getPlayer());
        }
    }
}
```
 
## Detection
 
```java
if (PehkuiCompat.isLoaded()) {
    // Pehkui is available
}
```
