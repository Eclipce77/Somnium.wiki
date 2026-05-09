<html><body>
<!--StartFragment--><html><head></head><body><h1>Getting Started</h1>
<h2>Requirements</h2>
<ul>
<li><strong>Minecraft:</strong> 1.20.1</li>
<li><strong>Forge:</strong> 47.4.0+</li>
<li><strong>Java:</strong> 17</li>
</ul>
<h2>Adding Somnium as a Dependency</h2>
<p>Somnium is available via <a href="https://jitpack.io">JitPack</a>, which builds directly from GitHub releases. No manual publishing required.</p>
<h3>build.gradle</h3>
<pre><code class="language-groovy">repositories {
    maven { url = "https://jitpack.io" }
}

dependencies {
    implementation fg.deobf("com.github.Eclipce77:Somnium:${somnium_version}")
}
</code></pre>
<h3>gradle.properties</h3>
<pre><code class="language-properties">somnium_version=1.0.0
</code></pre>
<blockquote>
<p>Replace <code>1.0.0</code> with the <a href="https://github.com/Eclipce77/Somnium/releases">latest release tag</a>. JitPack builds from GitHub tags, so the version must match an existing release or commit hash.</p>
</blockquote>
<h3>Alternative: Local Jar</h3>
<p>If you prefer not to use JitPack, you can reference Somnium as a local jar:</p>
<pre><code class="language-groovy">dependencies {
    implementation fg.deobf(files("libs/somnium-1.0.0.jar"))
}
</code></pre>
<p>Place the Somnium jar in a <code>libs/</code> folder in your project root.</p>
<h3>mods.toml</h3>
<p>Add Somnium as a required dependency:</p>
<pre><code class="language-toml">[[dependencies.yourmod]]
    modId = "somnium"
    mandatory = true
    versionRange = "[1.0,)"
    ordering = "AFTER"
    side = "BOTH"
</code></pre>
<h2>Optional Dependencies</h2>
<p>Somnium has optional integrations with three libraries. You only need these if your addon uses their features.</p>

Library | Purpose | Setup Guide
-- | -- | --
GeckoLib 4 | Animated entities, armor, projectiles | GeckoLib Compat
Curios API | Equippable items that interact with Somnium | Curios Compat
Pehkui | Entity scaling for transformations | Pehkui Compat


<h2>Project Structure</h2>
<p>A typical Somnium addon has this structure:</p>
<pre><code>src/main/java/com/yourmod/
├── YourMod.java              // Mod entry point
├── ModPowers.java            // Power &amp; ability registration
├── abilities/
│   ├── FireballAbility.java  // Custom ability implementations
│   └── DragonForm.java       // Transformation implementation
└── items/
    └── PowerItem.java        // Item that grants a power
</code></pre>
<h2>Minimal Example</h2>
<h3>1. Register an Ability</h3>
<pre><code class="language-java">public class ModPowers {
    public static final DeferredRegister&lt;AbilityType&gt; ABILITIES =
        DeferredRegister.create(SomniumRegistries.ABILITY_TYPE_KEY, "yourmod");

    public static final DeferredRegister&lt;Power&gt; POWERS =
        DeferredRegister.create(SomniumRegistries.POWER_KEY, "yourmod");

    public static final RegistryObject&lt;AbilityType&gt; FIREBALL =
        ABILITIES.register("fireball", FireballAbility::new);

    public static final RegistryObject&lt;Power&gt; FIRE = POWERS.register("fire",
        () -&gt; Power.builder()
            .displayName(Component.literal("Fire"))
            .ability(() -&gt; FIREBALL.get())
            .build());

    public static void init(IEventBus bus) {
        ABILITIES.register(bus);
        POWERS.register(bus);
    }
}
</code></pre>
<h3>2. Implement the Ability</h3>
<pre><code class="language-java">public class FireballAbility extends AbilityType {
    public FireballAbility() {
        super(new Properties()
            .activationType(ActivationType.INSTANT)
            .cooldown(40)
            .staminaCost(15f)
        );
    }

    @Override
    public void onActivate(AbilityActivationContext context) {
        ServerPlayer player = context.getPlayer();
        // Spawn a fireball, deal damage, play effects, etc.
    }
}
</code></pre>
<h3>3. Register in Your Mod Constructor</h3>
<pre><code class="language-java">@Mod("yourmod")
public class YourMod {
    public YourMod() {
        IEventBus bus = FMLJavaModLoadingContext.get().getModEventBus();
        ModPowers.init(bus);
    }
}
</code></pre>
<h3>4. Grant the Power</h3>
<p>In-game via command: <code>/somnium power add @s yourmod:fire</code></p>
<p>Or programmatically:</p>
<pre><code class="language-java">SomniumPlayerData data = SomniumCapability.get(player);
data.grantPower(ModPowers.FIRE.get());
SomniumNetwork.syncToClient(player);
</code></pre>
<h2>Next Steps</h2>
<ul>
<li><a>Powers</a> — Understanding the power system</li>
<li><a>Abilities</a> — All ability types and how to use them</li>
<li><a>Stamina</a> — How stamina and overuse work</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Getting Started

## Requirements

- **Minecraft:** 1.20.1
- **Forge:** 47.4.0+
- **Java:** 17

## Adding Somnium as a Dependency

Somnium is available via [[JitPack](https://jitpack.io/)](https://jitpack.io), which builds directly from GitHub releases. No manual publishing required.

### build.gradle

```groovy
repositories {
    maven { url = "https://jitpack.io" }
}

dependencies {
    implementation fg.deobf("com.github.Eclipce77:Somnium:${somnium_version}")
}
```

### gradle.properties

```properties
somnium_version=1.0.0
```

> Replace `1.0.0` with the [[latest release tag](https://github.com/Eclipce77/Somnium/releases)](https://github.com/Eclipce77/Somnium/releases). JitPack builds from GitHub tags, so the version must match an existing release or commit hash.

### Alternative: Local Jar

If you prefer not to use JitPack, you can reference Somnium as a local jar:

```groovy
dependencies {
    implementation fg.deobf(files("libs/somnium-1.0.0.jar"))
}
```

Place the Somnium jar in a `libs/` folder in your project root.

### mods.toml

Add Somnium as a required dependency:

```toml
[[dependencies.yourmod]]
    modId = "somnium"
    mandatory = true
    versionRange = "[1.0,)"
    ordering = "AFTER"
    side = "BOTH"
```

## Optional Dependencies

Somnium has optional integrations with three libraries. You only need these if your addon uses their features.

| Library | Purpose | Setup Guide |
|---------|---------|-------------|
| [[GeckoLib 4](https://modrinth.com/mod/geckolib)](https://modrinth.com/mod/geckolib) | Animated entities, armor, projectiles | [GeckoLib Compat](Compat-GeckoLib) |
| [[Curios API](https://modrinth.com/mod/curios)](https://modrinth.com/mod/curios) | Equippable items that interact with Somnium | [Curios Compat](Compat-Curios) |
| [[Pehkui](https://modrinth.com/mod/pehkui)](https://modrinth.com/mod/pehkui) | Entity scaling for transformations | [Pehkui Compat](Compat-Pehkui) |

## Project Structure

A typical Somnium addon has this structure:

```
src/main/java/com/yourmod/
├── YourMod.java              // Mod entry point
├── ModPowers.java            // Power & ability registration
├── abilities/
│   ├── FireballAbility.java  // Custom ability implementations
│   └── DragonForm.java       // Transformation implementation
└── items/
    └── PowerItem.java        // Item that grants a power
```

## Minimal Example

### 1. Register an Ability

```java
public class ModPowers {
    public static final DeferredRegister<AbilityType> ABILITIES =
        DeferredRegister.create(SomniumRegistries.ABILITY_TYPE_KEY, "yourmod");

    public static final DeferredRegister<Power> POWERS =
        DeferredRegister.create(SomniumRegistries.POWER_KEY, "yourmod");

    public static final RegistryObject<AbilityType> FIREBALL =
        ABILITIES.register("fireball", FireballAbility::new);

    public static final RegistryObject<Power> FIRE = POWERS.register("fire",
        () -> Power.builder()
            .displayName(Component.literal("Fire"))
            .ability(() -> FIREBALL.get())
            .build());

    public static void init(IEventBus bus) {
        ABILITIES.register(bus);
        POWERS.register(bus);
    }
}
```

### 2. Implement the Ability

```java
public class FireballAbility extends AbilityType {
    public FireballAbility() {
        super(new Properties()
            .activationType(ActivationType.INSTANT)
            .cooldown(40)
            .staminaCost(15f)
        );
    }

    @Override
    public void onActivate(AbilityActivationContext context) {
        ServerPlayer player = context.getPlayer();
        // Spawn a fireball, deal damage, play effects, etc.
    }
}
```

### 3. Register in Your Mod Constructor

```java
@Mod("yourmod")
public class YourMod {
    public YourMod() {
        IEventBus bus = FMLJavaModLoadingContext.get().getModEventBus();
        ModPowers.init(bus);
    }
}
```

### 4. Grant the Power

In-game via command: `/somnium power add @s yourmod:fire`

Or programmatically:

```java
SomniumPlayerData data = SomniumCapability.get(player);
data.grantPower(ModPowers.FIRE.get());
SomniumNetwork.syncToClient(player);
```

## Next Steps

- [Powers](Powers) — Understanding the power system
- [Abilities](Abilities) — All ability types and how to use them
- [Stamina](Stamina) — How stamina and overuse work