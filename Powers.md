# Powers
 
A **Power** is a named collection of abilities that functions as a single unit. When a player is granted a power, all of its abilities become available to them. When a power is revoked, its abilities are removed. Everything in Somnium flows through this relationship — the GUI groups abilities by power, power XP routes to the correct power automatically, and progression is tracked per-power.
 
## Creating a Power
 
Powers and abilities are registered separately via `DeferredRegister`, then linked together in the power's builder. Abilities use `Supplier<AbilityType>` (the `() ->` syntax) because the registry hasn't populated yet during mod construction:
 
```java
public static final DeferredRegister<AbilityType> ABILITIES =
    DeferredRegister.create(SomniumRegistries.ABILITY_TYPE_KEY, "yourmod");
 
public static final DeferredRegister<Power> POWERS =
    DeferredRegister.create(SomniumRegistries.POWER_KEY, "yourmod");
 
// Register abilities first — standalone, no power reference yet
public static final RegistryObject<AbilityType> FIREBALL =
    ABILITIES.register("fireball", FireballAbility::new);
public static final RegistryObject<AbilityType> FIRE_WALL =
    ABILITIES.register("fire_wall", FireWallAbility::new);
public static final RegistryObject<AbilityType> METEOR =
    ABILITIES.register("meteor", MeteorAbility::new);
 
// Register the power and link abilities to it
public static final RegistryObject<Power> FIRE = POWERS.register("fire",
    () -> Power.builder()
        .displayName(Component.literal("Fire"))
        .icon(new ResourceLocation("yourmod", "textures/power/fire.png"))
        .ability(() -> FIREBALL.get())
        .ability(() -> FIRE_WALL.get())
        .ability(() -> METEOR.get())
        .build());
```
 
Each ability should belong to exactly one power. If you need the same behavior across powers, create separate ability classes rather than registering one ability under multiple powers.
 
## What the Link Controls
 
Once an ability is linked to a power, that relationship drives several systems automatically:
 
The **ability inventory** groups abilities by power — selecting the Fire tab shows only Fire's abilities. **Power XP** routes automatically — when Fireball is activated, Somnium finds its parent power (Fire) and grants XP there without any explicit wiring. **Unlock progression** is tracked per-power, so granting a power initializes all of its unlock conditions. And **grant/revoke** operates at the power level — granting Fire makes all three abilities available, revoking it removes them all.
 
## Gating Abilities
 
Not every ability needs to be available immediately. The `.ability()` method accepts optional conditions that control when an ability appears or unlocks:
 
```java
Power.builder()
    // Always visible, always unlocked
    .ability(() -> FIREBALL.get())
 
    // Visible but locked — unlocks after using Fireball 5 times
    .ability(() -> FIRE_WALL.get(),
        new AbilityUsageCondition(() -> FIREBALL.get(), 5))
 
    // Hidden entirely until the player has a specific tag
    .ability(() -> METEOR.get(),
        new HasTagPrerequisite(new ResourceLocation("yourmod", "fire_mastery")))
 
    // Hidden until the player also has the Arcane power
    .ability(() -> ARCANE_FLAME.get(),
        new HasPowerPrerequisite(() -> ARCANE.get()))
 
    // Hidden until power level 10 (requires powerLevelEnabled)
    .ability(() -> INFERNO.get(),
        new PowerLevelCondition(10))
 
    .build();
```
 
**Prerequisites** hide the ability entirely until met — the player doesn't know it exists. **Unlock conditions** show the ability as locked with visible progress. See [Tags & Prerequisites](Tags-and-Prerequisites) for the full list of available conditions.
 
## Power Builder Properties
 
| Method | Default | Description |
|--------|---------|-------------|
| `.displayName(Component)` | Path name | Name shown on the power tab |
| `.icon(ResourceLocation)` | null | 16×16 icon texture for the tab |
| `.persistOnDeath(boolean)` | true | Whether the power survives death |
| `.progressionEnabled(boolean)` | true | Whether unlock conditions are active |
| `.powerLevelEnabled()` | false | Enables the [power leveling](Powers-Leveling) system |
| `.ability(Supplier, ...)` | — | Links an ability to this power |
| `.autoGrantTag(ResourceLocation)` | null | Auto-grants the power when this tag is added |
| `.requiredTag(ResourceLocation)` | null | Requires a tag to use this power's abilities |
 
## Granting and Revoking
 
Powers are granted and revoked at the player data level. Always sync to the client afterward:
 
```java
SomniumPlayerData data = SomniumCapability.get(player);
 
data.grantPower(ModPowers.FIRE.get());
SomniumNetwork.syncToClient(player);
```
 
Players can hold multiple powers simultaneously. Each power gets its own tab in the ability inventory, its own progression tracking, and its own power level if enabled:
 
```java
data.grantPower(ModPowers.FIRE.get());
data.grantPower(ModPowers.ICE.get());
data.grantPower(ModPowers.LIGHTNING.get());
SomniumNetwork.syncToClient(player);
```
 
Revoking removes the power and all of its abilities from the player:
 
```java
data.revokePower(ModPowers.FIRE.get());
SomniumNetwork.syncToClient(player);
```
 
Or via command: `/somnium power add @s yourmod:fire`
 
## Querying Power State
 
```java
SomniumPlayerData data = SomniumCapability.get(player);
 
// Check if a player has a power
boolean hasFire = data.hasPower(ModPowers.FIRE.get());
 
// Get all abilities in a power
List<AbilityType> fireAbilities = ModPowers.FIRE.get().getAbilityTypes();
 
// Check if a specific ability is unlocked
boolean hasFireball = data.isAbilityUnlocked(ModPowers.FIREBALL.get());
 
// Get all granted power keys
Set<ResourceLocation> allPowers = data.getGrantedPowerKeys();
```
 
## See Also
 
- [Power Leveling](Powers-Leveling) — Optional XP/level system per power
- [Abilities](Abilities) — Creating the abilities that powers contain
- [Tags & Prerequisites](Tags-and-Prerequisites) — All available gating conditions
