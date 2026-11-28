## Headless mode

Run a Gunsaw multiplayer lobby without a game window

### Quick start

1. Install BepInEx and the multiplayer mod in the game directory. On Linux, you can use the [ready-to-run archive](https://e621.su/gunsaw-linux-headless.zip) and update its multiplayer mod to the version your players use
2. Paste a valid custom level code into `default_map.txt` in the game directory. Use `-headlessMap` to select a different file.
3. Open a terminal in the game directory and run the command for your platform
4. In the multiplayer menu, connect to the same lobby directory as the server and look for `Weekend Lobby`. Press Ctrl+C in the server terminal to stop it

**Windows**
Run [Start-Headless.bat](https://github.com/Pan4ur/Gunsaw-Multiplayer-Mod/blob/main/Start-Headless.bat) in the game directory

**Windows · PowerShell**

```powershell
.\Gunsaw.exe -batchmode -nographics -headlessLobby -headlessMap ".\default_map.txt" -logFile - --master "https://pl.expie.fun" --name "Weekend Lobby" --host "Server" --max-players 16 2>&1 | Tee-Object -FilePath ".\headless.log"
```

**Linux · Bash**

```bash
chmod +x Gunsaw run_bepinex.sh
./run_bepinex.sh Gunsaw -batchmode -nographics -headlessLobby -headlessMap "./default_map.txt" -logFile - --master "https://pl.expie.fun" --name "Weekend Lobby" --host "Server" --max-players 16 2>&1 | tee ./headless.log
```

### Game mode examples

Add one of these sets of options before `2>&1` in either launch command.

| Mode | Options to add |
| --- | --- |
| Co-op | `--no-pvp --no-teams --no-gungame --no-prop-hunt` |
| PvP deathmatch | `--pvp --no-teams --no-gungame --no-prop-hunt --allow-respawn --respawn-seconds 5` |
| Team PvP | `--pvp --teams --teams-cfg "Expies:blue;Milkies:red" --no-gungame --no-prop-hunt` |
| GunGame | `--pvp --no-teams --gungame --no-prop-hunt --allow-respawn --gg-sequence "Derringer;Vitya;Sniper rifle" --gg-on-death Rollback` |
| Prop Hunt | `--prop-hunt --no-gungame --no-teams --prop-hunt-time 240 --prop-hunt-hunters 2` |

### Launch arguments

The tables cover every headless and lobby flag provided by the multiplayer mod, plus the Unity flags used in the launch commands.

Use a space between a flag and its value, as in `--max-players 16`. Quote paths and values containing spaces or semicolons. A lobby toggle such as `--pvp` can be enabled with `--pvp` or `--pvp true`. Disable it with `--no-pvp` or `--pvp false`

#### Startup and lobby access

| Argument | Example | What it does |
| --- | --- | --- |
| `-headlessLobby` | `-headlessLobby` | Starts the mod's headless lobby |
| `-headlessMap <path>` | `-headlessMap "./maps/Foundry.txt"` | Loads a text file containing a custom level code. Defaults to `default_map.txt` in the game directory |
| `-batchmode` | `-batchmode` | Runs Unity without input |
| `-nographics` | `-nographics` | Runs batch mode without initializing a gpu |
| `-logFile <path>` | `-logFile "./headless.log"` or `-logFile -` | Writes Unity logs to a file or, with `-`, sends them to console output for the pipelines above |
| `--master <url>` | `--master "https://pl.expie.fun"` | Sets the lobby directory |
| `--name <name>` | `--name "Weekend Lobby"` | Sets the lobby name |
| `--host <name>` | `--host "Server"` | Sets the "host" name |
| `--operator <name>` | `--operator "CoolAdmin1337"` | Grants the matching player instant map votes and access to `!stop` |
| `--password <password>` | `--password "qwerty123"` | Requires a password to join. To reopen a lobby with a saved password, clear `Password` under `[Lobby]` in the config (BepInEx folder) |
| `--max-players <count>` | `--max-players 16` | Sets the lobby size limit from 2 to 64 |
| `--connection <mode>` | `--connection Relay` | `Relay` uses the relay and is the default. `P2P` requires a direct connection to join. `Auto` tries a direct connection first with relay fallback |

#### Gameplay and respawning

| Argument | Example | What it does |
| --- | --- | --- |
| `--brutal` | `--brutal` | Starts in Brutal difficulty |
| `--pvp` | `--pvp` | Toggle peevipee |
| `--can-grab` | `--no-can-grab --no-grab-only-unconscious` | Toggle grabbing other players. Disable both grabbing settings to turn grabbing off completely |
| `--grab-only-unconscious` | `--grab-only-unconscious` | Toggle restricting grabs to unconscious players. Enabling this also enables grabbing |
| `--allow-respawn` | `--allow-respawn` | Toggle respawning |
| `--auto-restart` | `--auto-restart` | Toggle restarting the level when only one player or team remains |
| `--respawn-at-start` | `--no-respawn-at-start` | Toggle respawning at spawn points. Disable it to respawn near the death location when possible |
| `--respawn-seconds <seconds>` | `--respawn-seconds 8` | Sets the respawn delay from 0 to 3600 seconds |
| `--lives <count>` | `--lives 3` | Sets lives per player per level. Use `0` for unlimited lives |
| `--player-collisions` | `--no-player-collisions` | Toggle physical collisions between players |
| `--cheats` | `--cheats` | Toggle built-in cheats |
| `--allow-swap` | `--no-allow-swap` | Toggle character changes through `/swap` |
| `--allow-scale-changing` | `--no-allow-scale-changing` | Toggle whether players can change their character scale |
| `--allow-observer` | `--no-allow-observer` | Toggle whether players can activate Observer |
| `--teams` | `--teams` | Toggle team play |
| `--teams-cfg <teams>` | `--teams-cfg "Expies:blue;Milkies:#e621ff"` | Sets team names and colors in `Name:color;Name:color` format\ |
| `--initial-scale <multiplier>` | `--initial-scale 1.25` | Sets player scale on join and respawn from 0.25 to 3 |
| `--uniform-hp` | `--uniform-hp` | Toggle same max health for every character species. This takes priority over `--health-factor` |
| `--uhp-value <hp>` | `--uhp-value 150` | Sets max health with Uniform HP enabled, from 1 to 10,000. |
| `--health-factor <multiplier>` | `--health-factor 1.5` | Multiplies max health by a value from 0.01 to 10 |
| `--regen-factor <multiplier>` | `--regen-factor 0.5` | Multiplies health regeneration speed by a value from 0 to 10 |
| `--no-npcs` | `--no-npcs` or `--no-npcs false` | Toggle blocking NPC spawns. Set it to `false` to allow NPCs |

#### Weapons and ammo

| Argument | Example | What it does |
| --- | --- | --- |
| `--starting-weapon <loadout>` | `--starting-weapon "Derringer;Vitya;None"` | Sets weapons on join |
| `--respawn-weapon <loadout>` | `--respawn-weapon "Random[in=Derringer;Vitya];None;None"` | Sets weapons on respawn |
| `--starting-ammo <amounts>` | `--starting-ammo "12;15;2;0"` | Sets ammo on join in `Pistol;Rifle;Heavy;Grenade` order |
| `--respawn-ammo <amounts>` | `--respawn-ammo "30;60;15;3"` | Sets ammo on respawn in the same order |

Weapon loadouts use `Slot1;Slot2;Slot3`. Choose `Default` for the game's default loadout or `None` for an empty slot. Use `Random` for a random weapon, `Random[in=Derringer;Vitya]` to pick from a list, or `Random[ex=Sniper rifle]` to exclude weapons

#### GunGame

| Argument | Example | What it does |
| --- | --- | --- |
| `--gungame` | `--gungame` | Toggle advancing through a weapon sequence with each kill |
| `--gg-sequence <weapons>` | `--gg-sequence "Derringer;Vitya;Sniper rifle"` | Sets weapon names in progression order |
| `--gg-on-death <mode>` | `--gg-on-death Rollback` | `Reset` returns to the first weapon, `Rollback` moves back one weapon, and `None` keeps the current weapon |

#### Prop Hunt

| Argument | Example | What it does |
| --- | --- | --- |
| `--prop-hunt` | `--prop-hunt` | Toggle Prop Hunt rounds |
| `--prop-hunt-time <seconds>` | `--prop-hunt-time 240` | Sets the hunt duration from 1 to 3600 seconds after the 30-second hiding phase |
| `--prop-hunt-hunters <count>` | `--prop-hunt-hunters 2` | Requests 1 to 63 hunters, capped by the number of players so one prop always remains |
| `--prop-hunt-shot-penalty <percent>` | `--prop-hunt-shot-penalty 5` | Percentage of max health a hunter loses for a missed shot or kick, from 0 to 100 |
| `--prop-hunt-shot-healing <percent>` | `--prop-hunt-shot-healing 15` | Percentage of max health a hunter recovers for shooting a prop, from 0 to 100 |
| `--prop-hunt-telekinesis-penalty <percent>` | `--prop-hunt-telekinesis-penalty 5` | Percentage of maximum health a hunter loses per interval while holding an ordinary object with telekinesis, from 0 to 100 |
| `--prop-hunt-telekinesis-interval <seconds>` | `--prop-hunt-telekinesis-interval 0.5` | Sets the time between telekinesis penalties from 0.01 to 3600 seconds |
| `--prop-hunt-stun-cooldown <seconds>` | `--prop-hunt-stun-cooldown 20` | Sets the time between prop stuns from 0 to 3600 seconds |
| `--prop-hunt-change-cooldown <seconds>` | `--prop-hunt-change-cooldown 15` | Sets the time between disguise changes from 0 to 3600 seconds |
| `--prop-hunt-locator` | `--no-prop-hunt-locator` | Toggle the hunter's locator ability on J |
| `--prop-hunt-locator-cooldown <seconds>` | `--prop-hunt-locator-cooldown 45` | Sets the time between locator uses from 0 to 3600 seconds |

// TODO BlackOut, SawTuner (0.5.4)

### Chat commands

Map votes require a majority of connected players. The operator can apply them immediately

| Command | What it does |
| --- | --- |
| `!help` | Lists headless chat commands |
| `!tps` | Shows tick rate, timing, and network throughput |
| `!vote restart` | Votes to restart the current level |
| `!vote change campaign1` | Votes to load a built-in scene by ID |
| `!vote change Foundry` | Votes to load a map by name from the [custom level catalog](https://gunsaw-level-codes.jimmyking.dev/) |
| `!votedefault` | Votes to reload the startup map |
| `!stop` | Stops the server. Available only to the operator |
