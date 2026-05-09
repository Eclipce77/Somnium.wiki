# Custom Meters
 
Custom meters are flexible value containers for addon-defined resources like mana, rage, focus, or energy. They function independently from stamina and each other.
 
## Creating a Meter
 
Define a meter using `MeterDefinition`:
 
```java
public static final ResourceLocation MANA_ID = new ResourceLocation("yourmod", "mana");
 
// During mod setup
MeterDefinition.register(MeterDefinition.builder(MANA_ID)
    .displayName(Component.literal("Mana"))
    .maxValue(200f)
    .regenRate(0.05f)     // Per tick
    .regenDelay(40)       // Ticks before regen starts after drain
    .color(0x4488FF)      // Blue tint
    .build());
```
 
## Using Meters with Abilities
 
```java
new Properties()
    .activationType(ActivationType.INSTANT)
    .meterCost(MANA_ID, 25f)  // Drains 25 mana on activation
```
 
## Accessing Meter Data
 
```java
SomniumPlayerData data = SomniumCapability.get(player);
 
// Get or create a meter instance
MeterInstance meter = data.getMeter(MANA_ID);
if (meter != null) {
    float value = meter.getValue();
    float max = meter.getMaxValue();
    float fraction = meter.getFraction();  // 0.0 to 1.0
}
 
// Manipulate
data.drainMeter(MANA_ID, 25f);
data.addMeter(MANA_ID, 10f);
```
 
## Meter UI
 
Somnium's built-in HUD only renders the stamina bar. Custom meters are a **value system** — addon developers create their own HUD overlays by reading meter data from `ClientAbilityData.getLocalData()`.
 
```java
// In your custom IGuiOverlay:
SomniumPlayerData data = ClientAbilityData.getLocalData();
MeterInstance mana = data.getMeter(MANA_ID);
float fraction = mana.getFraction();
// Render your custom bar using the fraction
```
 
## MeterCost Operations
 
Meters support multiple operations beyond simple drain:
 
```java
MeterCost.drain(25f)         // Subtract
MeterCost.drain(25f, 10f)    // Subtract 25, require at least 10
MeterCost.add(10f)           // Add
MeterCost.multiply(0.5f)     // Multiply current value
MeterCost.divide(2f)         // Divide current value
MeterCost.drainExempt(10f)   // Drain without triggering overuse (stamina only)
```
 
## Scaling with Composition
 
Addon developers can scale meter maximums with player composition:
 
```java
@SubscribeEvent
public static void onCompositionGrowth(SomniumCompositionEvent event) {
    double comp = event.getNewValue();
    MeterInstance mana = event.getPlayer().getCapability(...)...getMeter(MANA_ID);
    if (mana != null) {
        mana.setMaxValue(200f + (float)(comp * 0.3));  // Mana grows with composition
    }
}
```
