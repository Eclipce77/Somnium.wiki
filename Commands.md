# Commands
 
All Somnium commands use the `/somnium` prefix. Most commands that target a player default to the executing player when no player is specified.
 
## General
 
| Command | Description |
|---------|-------------|
| `/somnium` | Welcome message with GitHub and Issues links |
| `/somnium help` | Lists all available commands |
| `/somnium player [player]` | Shows comprehensive stats for a player |
 
## Powers
 
| Command | Description |
|---------|-------------|
| `/somnium power add <player> <power>` | Grants a power to a player |
| `/somnium power remove <player> <power>` | Revokes a power from a player |
| `/somnium power list <player>` | Lists all granted powers |
 
## Abilities
 
| Command | Description |
|---------|-------------|
| `/somnium ability unlock <player> <ability>` | Force-unlocks an ability |
| `/somnium ability lock <player> <ability>` | Locks an ability |
 
## Tags
 
| Command | Description |
|---------|-------------|
| `/somnium tag add <player> <tag>` | Adds a tag to a player |
| `/somnium tag remove <player> <tag>` | Removes a tag |
| `/somnium tag list <player>` | Lists all tags |
 
## Stamina
 
| Command | Description |
|---------|-------------|
| `/somnium meter stamina get <player>` | Shows stamina, overuse state, and timers |
| `/somnium meter stamina set <player> <value>` | Sets stamina to a value |
| `/somnium meter stamina add <player> <amount>` | Adds stamina |
| `/somnium meter stamina max <player> <value>` | Sets max stamina |
 
## Composition
 
| Command | Description |
|---------|-------------|
| `/somnium composition get [player]` | Shows composition, multiplier, and effective max stamina |
| `/somnium composition set <player> <value>` | Sets composition to an exact value |
| `/somnium composition add <player> <amount>` | Adds composition directly (no diminishing returns) |
| `/somnium composition reset <player>` | Resets composition to 0 |
 
## Power Leveling
 
| Command | Description |
|---------|-------------|
| `/somnium powerlevel get <player> <power>` | Shows level, XP, and progress |
| `/somnium powerlevel setlevel <player> <power> <level>` | Sets power level directly |
| `/somnium powerlevel addxp <player> <power> <amount>` | Adds XP to a power |
 
## Player State
 
| Command | Description |
|---------|-------------|
| `/somnium player state reset <player> <power>` | Resets unlock progress for a power |
| `/somnium player state complete <player> <power>` | Completes all unlock conditions for a power |
 
## Gamerules
 
| Gamerule | Default | Description |
|----------|---------|-------------|
| `somniumCompositionLossOnDeath` | true | Whether players lose composition on death |
