# Curios API Compatibility
 
Somnium provides optional integration with [Curios API](https://modrinth.com/mod/curios). When Curios is present, you can create equippable items that interact with Somnium's power, tag, stamina, and meter systems.
 
## Setup
 
### build.gradle
 
```groovy
repositories {
    maven { url = "https://maven.theillusivec4.top/" }
}
 
dependencies {
    compileOnly fg.deobf("top.theillusivec4.curios:curios-forge:5.14.1+1.20.1:api")
    runtimeOnly fg.deobf("top.theillusivec4.curios:curios-forge:5.14.1+1.20.1")
}
```
 
## Base Classes
 
Somnium provides several base classes in `net.eclipce.somnium.compat.curios`:
 
### SomniumCurioItem
 
Base class for all Somnium-aware curio items. Override these callbacks:
 
```java
public class PowerRing extends SomniumCurioItem {
    @Override
    public void onSomniumEquip(ItemStack stack, ServerPlayer player,
                                SomniumPlayerData data, String slotId, int slotIndex) {
        // Called when equipped in any Curios slot
    }
 
    @Override
    public void onSomniumUnequip(ItemStack stack, ServerPlayer player,
                                  SomniumPlayerData data, String slotId, int slotIndex) {
        // Called when removed from any Curios slot
    }
 
    @Override
    public void onSomniumTick(ItemStack stack, ServerPlayer player,
                               SomniumPlayerData data, String slotId, int slotIndex) {
        // Called every tick while equipped
    }
}
```
 
### Specialized Curio Items
 
| Class | Purpose |
|-------|---------|
| `PowerCurioItem` | Grants/revokes a power on equip/unequip |
| `TagCurioItem` | Grants/revokes a tag on equip/unequip |
| `StaminaCurioItem` | Modifies drain modifier, max, or regen while equipped |
| `MeterCurioItem` | Regenerates a custom meter while equipped |
| `TransformationCurioItem` | Activates/deactivates a transformation on equip/unequip |
 
### Example: Tag-Granting Charm
 
```java
public class GlowCharm extends SomniumCurioItem {
    public static final ResourceLocation GLOW_TAG =
        new ResourceLocation("yourmod", "glow_charm");
 
    @Override
    public void onSomniumEquip(ItemStack stack, ServerPlayer player,
                                SomniumPlayerData data, String slotId, int slotIndex) {
        TagHandler.addTag(player, GLOW_TAG);
    }
 
    @Override
    public void onSomniumUnequip(ItemStack stack, ServerPlayer player,
                                  SomniumPlayerData data, String slotId, int slotIndex) {
        TagHandler.removeTag(player, GLOW_TAG);
    }
}
```
 
Pair this with a `HasTagPrerequisite` on a passive ability to create items that unlock abilities when equipped.
 
## Slot Registration
 
Register Curios slots via `InterModComms` during `InterModEnqueueEvent`:
 
```java
@SubscribeEvent
public static void onIMC(InterModEnqueueEvent event) {
    InterModComms.sendTo(CuriosApi.MODID, SlotTypeMessage.REGISTER_TYPE,
        () -> new SlotTypeMessage.Builder("charm").size(1).build());
}
```
 
## CuriosHelper
 
Utility class for querying equipped curios:
 
```java
boolean hasCharm = CuriosHelper.isItemEquipped(player, ModItems.GLOW_CHARM.get());
```
 
## CurioEquippedPrerequisite
 
A prerequisite that requires a specific curio to be equipped:
 
```java
.ability(() -> GLOW.get(),
    new CurioEquippedPrerequisite(ModItems.GLOW_CHARM.get()))
```
