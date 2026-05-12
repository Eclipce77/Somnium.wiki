# GeckoLib Compatibility
 
Somnium provides optional integration with [GeckoLib 4](https://modrinth.com/mod/geckolib) for animated entities, armor, projectiles, and ability cast animations.

## Implementation

https://github.com/bernie-g/geckolib/wiki/Installation-(Geckolib4)
 
## Base Classes
 
Somnium provides GeckoLib-ready base classes in `net.eclipce.somnium.compat.geckolib.base`:
 
| Class | Extends | Purpose |
|-------|---------|---------|
| `SomniumGeoEntity` | GeoEntity | Animated entity base |
| `SomniumGeoArmorItem` | GeoArmorItem | Animated armor base |
| `SomniumGeoBlockEntity` | GeoBlockEntity | Animated block entity base |
| `SomniumGeoProjectile` | GeoEntity | Animated projectile base |
 
These provide standardized model/texture/animation paths and integrate with Somnium's ability activation system.
 
## Cast Animations
 
Abilities can trigger GeckoLib animations on the player when activated:
 
```java
new Properties()
    .activationType(ActivationType.INSTANT)
    .castAnimation("animation.yourmod.cast_fire")
```
 
When the ability is activated, `SomniumAnimHelper` triggers the animation on the player's GeckoLib animatable.
 
## Animation Helper
 
`SomniumAnimHelper` provides static utilities for triggering animations:
 
```java
// Trigger an animation on a GeoEntity
SomniumAnimHelper.triggerAnimation(entity, "controller_name", "animation_name");
```
 
## Player Transformation Rendering
 
For player model replacement during transformations, the GeckoLib compat provides:
 
- `TransformedPlayerAnimatable` — GeoAnimatable wrapper per player UUID
- `TransformedPlayerModel` — Dynamic GeoModel from TransformationData
- `TransformedPlayerRenderer` — GeoObjectRenderer for transformed players
- `TransformationRenderHandler` — RenderPlayerEvent handler
These are optional tools. Addon developers can use them as-is or implement their own rendering.
 
## Detection
 
Check if GeckoLib is available at runtime:
 
```java
if (GeckoLibCompat.isLoaded()) {
    // GeckoLib is available
}
```
