# Somnium API

**Somnium** is a flexible power and ability framework for Minecraft Forge 1.20.1. It provides the foundation for addon mods to create custom powers, abilities, transformations, stamina systems, and progression mechanics — without reinventing the wheel.

## What Somnium Provides

**Powers & Abilities** — A complete ability system with five activation types (Instant, Toggle, Hold, Charged, Passive), groupable into Powers with configurable unlock conditions. Includes a drag-and-drop ability inventory, a 6-slot HUD bar with paging, and customizable categories.

**Stamina & Overuse** — A universal stamina resource that drains when abilities are used and regenerates over time. Pushing too far triggers the Overuse system — a three-stage penalty that discourages ability spam while creating meaningful risk-reward decisions.

**Composition** — A permanent growth stat unique to each player. Composition increases through gameplay (ability usage, stamina recovery, overuse survival) and directly expands the player's stamina capacity. Diminishing returns ensure no hard cap while maintaining balance.

**Power Leveling** — Optional per-power XP and leveling. Abilities can require minimum power levels to unlock, and XP is earned through ability usage within that power.

**Custom Meters** — A flexible value system for addon developers to create their own resources (mana, rage, focus, etc.) with independent drain, regen, and scaling.

**Transformations** — A dedicated ability type for shapeshifting, with phase transitions, visual data hooks, and automatic inventory management.

**Tag System** — A lightweight labeling system for gating abilities behind conditions. Tags can be granted by items, events, curios, or any custom logic.

**Optional Compatibility** — First-class integration with [[GeckoLib 4](https://modrinth.com/mod/geckolib)](https://modrinth.com/mod/geckolib), [[Curios API](https://modrinth.com/mod/curios)](https://modrinth.com/mod/curios), and [[Pehkui](https://modrinth.com/mod/pehkui)](https://modrinth.com/mod/pehkui). All optional — Somnium works without any of them.

## For Addon Developers

Somnium is an API, not a content mod. It provides systems and hooks — you provide the content. A typical addon mod:

1. Adds Somnium as a dependency
2. Registers Powers and Abilities via `DeferredRegister`
3. Implements ability logic by extending `AbilityType`
4. Grants powers to players through commands, items, events, or custom logic

See [Getting Started](Getting-Started) for setup instructions.