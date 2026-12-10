# Advanced Logic Props

Ever wanted to create your own game mode or a cool story-driven level? With Advanced Logic, it’s no problem (provided, of course, that you figure out how it works).

You can also use [Py2GALP](https://github.com/Pan4ur/Gunsaw-Multiplayer-Mod/tree/main/Examples/Py2GALP) if you prefer writing in Python (I recommend using PyCharm)


Requirements:

1. Create the map’s framework (including buttons, Interact props, and detectors)
2. Decompile your map code into Python: ```python -m decompile_map map.txt map.py``` (this will generate stubs for the main methods and events)
3. Write the logic you need
4. Recompile the map and test it in-game ```python -m compile_map map.py map.txt```

Obviously, third-party libraries and some Python language features are not supported due to prop limitations

## Basic principle

Advanced Logic is a visual programming system that allows you to create programs directly inside the level editor without writing code.

Each prop performs a specific task: calculating values, storing information, checking conditions, reacting to events or interacting with the game world.

All programmable props can be found in the **</>** tab.

### Execution

Execution determines when a prop performs its action.

To connect two props, set the **Execution Out** of the first prop and the **Execution In** of the second prop to the same number.

For example:

| Prop | Execution In | Execution Out |
|---|---|---|
| Map Loaded | — | `1` |
| Sleep | `1` | `2` |
| Debug | `2` | `-1` |

When the map loads, Map Loaded activates Sleep, which waits for a specified duration before activating Debug.

Execution IDs are identifiers, not line numbers. Their numerical order does not matter. An ID of `-1` disables the connection.

### Values

While Execution connections determine when something happens, Value connections determine what data is used.

Let's say we want to add two numbers and display the result.

Create a **Math** prop and configure it as follows:

- Operation: `Add`
- A: `20`
- B: `25`
- Value Out: `1`

The Math prop now provides the result of `20 + 25` through Value ID `1`.

But how do we tell another prop to use this result?

To read a value from another prop, enter `@` followed by its Value ID. In our case, this would be `@1`.

For example, setting the Value field of a Debug prop to `@1` will make it print `45` when executed.

If we enter `1` instead of `@1`, the Debug prop will simply print the number `1`.

This is the difference between providing a value directly and referencing a value from another prop.

Unlike Execution connections, Value connections do not trigger any actions. They only provide data when it is requested.

### Connection rules

- Execution IDs and Value IDs are independent.
- Multiple props can receive the same Execution ID.
- Each Value ID must have only one source, but can have multiple readers.
- Props such as Math and Compare calculate their results when requested.
- Props such as Random and Call Function must execute before their results become available.

Additional prop settings appear to the left of the main inspector. Available fields may change depending on the selected operation.

## Data types

The type of a value determines what kind of information it represents and which operations can be performed on it.

| Type | Example or purpose |
|---|---|
| Integer | `12` — whole numbers |
| Float | `1.23` — decimal numbers |
| Boolean | `true` or `false` - conditions and states |
| String | `"Hello, world!"` - text |
| Null | `null` - absence of a value |
| Vector2 | Two numbers representing position, direction or velocity |
| Color | RGBA color components |
| Array | An ordered collection of values |
| Dictionary | A collection of key-value pairs |
| PlayerRef | Reference to a player |
| EntityRef | Reference to a entity |
| NpcRef | Reference to an NPC |
| PropRef | Reference to a map prop |
| ExecutionRef | Reference to a running execution context |

Text must be enclosed in double quotes. For example, `100` is a number, while `"100"` is text.

Integer arithmetic produces whole numbers: `5 / 2` returns `2`, while `5.0 / 2` returns `2.5`.

The **Convert** prop allows you to convert compatible types, such as the String `"10"` into the Integer `10`.

It can also create a Vector2 from `"1,2"` or a Color from `"1,0,0,1"`.

The **Constant** prop provides a fixed value that can be reused by multiple props. It is particularly useful for shared settings such as prices, damage amounts or time limits.

## Variables

A variable is a named storage location that holds a value.

Unlike a Constant, a variable can change during gameplay.

Variables are useful for storing scores, money, player roles, completed objectives, cooldowns and other information.

### Creating and reading variables

Create a **Variable** prop:

- Type: `Integer`
- Name: `score`
- Initial value: `0`
- Scope: `Map`
- Value Out: `3`

There are two ways to read this variable:

- `@3` — through its Value ID.
- `$score` — directly by its name.

Both return the current value stored in the variable.

### Working with variables

| Prop | Purpose |
|---|---|
| Variable | Declares a variable and its initial value |
| Get Variable | Reads a variable from a specific scope |
| Set Variable | Replaces its current value |
| Modify Variable | Modifies its current value |

When using Set Variable or Modify Variable, enter `"score"` in the Variable name field.

`"score"` identifies the variable, while `$score` reads the value stored inside it.

Modify Variable supports addition, subtraction, multiplication, division, modulo, min, max, boolean toggling and resetting to the initial value.

It also supports CompareExchange, which replaces a value only if its current value matches an expected value. This is useful when several execution contexts compete for the same resource.

### Variable scopes

Imagine that you want every player to have their own balance. A single shared variable would cause everyone to spend the same money.

Scopes solve this problem by determining where variables are stored and how long they exist.

| Scope | When to use it |
|---|---|
| Map | Shared objectives, global settings and persistent map state |
| Round | Round scores, wave counters and temporary match state. Resets on round transitions |
| Local | Temporary values belonging to one execution or function call |
| Event | Information shared between an event and the functions it calls |
| Player | Personal money, experience, roles or abilities. Survives respawning |
| Entity | Information associated with a specific object until it is destroyed |

## Always specify the appropriate Scope when reading or modifying a variable

Player and Entity scopes automatically use a compatible reference from the current event unless an owner is explicitly specified.

For example, `Player @5` accesses variables belonging to the player referenced by Value ID `5`.

## Calculations and conditions

| Prop | What it does and when to use it |
|---|---|
| Math | Performs arithmetic, trigonometric and bitwise calculations. Useful for damage formulas, prices, scores and progression |
| Compare | Compares two values and returns a Boolean. Useful for checking requirements, health thresholds or victory conditions |
| Boolean | Combines conditions using And, Or, Not and other logical operations. Useful when an action requires several conditions to be met |
| Select | Returns one of two values depending on a condition. Useful for conditional prices, rewards, colors or positions |
| Random | Generates a random number or selects an item from a collection. Useful for loot, random rewards and unpredictable events |
| Vector | Creates and manipulates Vector2 values. Useful for movement, distances, directions and positions |
| String | Combines, formats and modifies text. Useful for HUD elements, dynamic messages and player statistics |
| Color | Creates, modifies and interpolates colors. Useful for team colors, indicators and visual transitions |

For example, Compare with GreaterOrEqual, `A set to `$score` and `B` set to `100` returns true when the score reaches 100.

## Control flow

Control flow determines which actions execute, in what order and how many times.

| Prop | What it does and when to use it |
|---|---|
| Branch | Executes either its True or False output depending on a condition. Useful for purchases, access checks and alternative outcomes |
| Sequence | Executes multiple chains in a specified order, waiting for each to finish. Useful when several actions must happen in a predictable sequence |
| Switch | Selects an execution chain based on a matching value. Useful for difficulty settings, player roles and game phases |
| Loop | Repeats an execution chain. Useful for spawning multiple objects, repeating actions and continuous tasks |
| Break | Exits the current loop. Useful for stopping a search or cancelling repetition when a condition is met |
| Continue | Skips the remainder of the current iteration. Useful for ignoring unsuitable elements |

### Loop modes

| Mode | Behavior |
|---|---|
| Repeat | Repeats a specified number of times |
| For | Iterates through a range defined by start, exclusive end and step |
| While | Repeats while a condition remains true |
| Forever | Repeats until stopped or cancelled |

Loop automatically repeats its Body chain. There is no need to manually connect the last prop back to Loop.

Its Value Out provides the current iteration index inside the loop body.

Avoid unlimited loops without delays or other stopping conditions.

## Time and execution

Advanced Logic operates using logical ticks rather than rendered frames. At 50 ticks per second, one tick represents 0.02 seconds of game time.

Each event creates an independent execution context with its own temporary values and Local variables.

Pausing one context does not pause the entire program.

| Prop | What it does and when to use it |
|---|---|
| Map Loaded | Executes when map logic is initialized. Useful for setting initial state and creating HUD elements |
| Map Started | Executes on the first logical tick. Useful for starting gameplay logic |
| Sleep | Pauses the current chain for a specified duration. Useful for cooldowns, delayed actions and scripted sequences |
| Wait Until | Waits for a condition to become true or a timeout to expire. Useful for waiting until enemies are defeated or an objective is completed |
| Timer | Provides a controllable countdown with Tick and Finished outputs. Useful for round timers and timed objectives |
| Get Tick | Returns the current logical tick number |
| Get Game Time | Returns elapsed game time in seconds. Useful for measuring time between events |
| Get Delta Time | Returns the current tick duration. Useful for calculating changes per second |
| Get Execution | Returns a reference to the current execution context |
| Cancel Execution | Cancels a context using its reference. Useful for interrupting abilities, cutscenes or delayed actions |

Sleep and Timer use seconds of game time. Positive durations are rounded up to a whole number of ticks.

Timer can be started, stopped or reset. Its Value Out provides the remaining time in seconds.

## Collections

Collections allow you to store multiple values together.

An **Array** is an ordered list accessed by numerical indices, starting at zero.

A **Dictionary** stores values using String or Integer keys.

| Prop | When to use it |
|---|---|
| Array | Weapon lists, spawn positions, queues, player lists or query results |
| Dictionary | Item prices, named settings or values associated with identifiers |
| For Each | Performing an action for every element of an Array or Dictionary |

Array supports reading, replacing, adding, removing, sorting, shuffling and copying elements.

Dictionary supports reading, adding and removing entries, checking keys and retrieving collections of keys or values.

Collections must be created using the Create operation before they can be used. A collection variable can initially contain `null` and receive the created collection later.

For Each provides the current Element, Index and, for dictionaries, Key through Value IDs.

Collections are passed by reference. Assigning the same collection to another variable does not create an independent copy. Use Copy to create a separate container.

For Each iterates over a snapshot, so modifying the original collection does not change the current iteration's list of elements.

## Functions

A function is a reusable execution chain that can receive arguments and return a result.

Functions are useful when the same logic needs to be executed from several different places.

| Prop | Purpose |
|---|---|
| Function | Declares a function, its parameters, return type and Body chain |
| Call Function | Executes a function by its Function ID and supplies arguments |
| Return | Finishes the function and returns a value |

Parameters are declared in the additional inspector and can be read inside the function using `$name` or their assigned Value IDs.

For example, a function with a parameter named `amount` can access its argument through `$amount`.

Call Function waits until the function finishes and provides its returned value through Value Out.

Functions can contain delays, loops and other function calls. Each call has its own Local variables.

Use the Null return type when a function does not need to return a value.

Functions support up to 32 nested calls.

## Events

Events start execution chains when something happens.

They often provide additional values describing what happened, such as the affected player, object, position or damage amount.

| Prop | When to use it |
|---|---|
| Player Event | Reacting to player spawning, death, kills, damage, healing, weapon usage, team changes and other player actions |
| NPC Event | Tracking NPC spawning, damage, death and destruction |
| Entity Event | Tracking entity creation, removal, activation, damage and healing |
| Collision Event | Reacting to physical contact between objects. Requires registration through Physics Action / WatchCollisions |
| Variable Event | Reacting to variable changes. Useful for updating the HUD without constantly checking values |
| Detector Event | Reacting to players or NPCs entering and leaving an area |
| Round Event | Reacting to round starts, endings and restarts |
| HUD Event | Reacting to HUD button presses |

Event values are available through their configured Value IDs and, where supported, predefined names such as `$player`, `$entity`, `$position` and `$victim`.

Available values depend on the selected event.

### Custom events

Custom events allow separate parts of a program to communicate without being directly connected.

| Prop | Purpose |
|---|---|
| Custom Event | Listens for a specified Event ID and executes when it is emitted. |
| Emit Event | Sends an event with optional arguments to its subscribers. |
| Wait Event | Pauses the current chain until the next matching event or timeout. |

Multiple Custom Event props can listen to the same Event ID.

This is useful when several independent systems need to react to the same objective, purchase, phase transition or other gameplay event.

Each subscriber receives its own execution context.

### Before events

Unlike ordinary events, Before Event executes before a supported action is completed.

It supports Damage, Death, Respawn, ItemPickup and Interaction.

The **Event Control** prop allows you to change the outcome:

| Action | Purpose |
|---|---|
| Cancel | Prevents the action |
| SetAmount | Changes the damage amount |
| SetPosition | Changes the respawn position |

These props are useful for damage resistance, conditional interactions, custom respawning and pickup restrictions.

Before Event handlers must finish synchronously. Delays and other asynchronous operations cannot be used inside them.

## Legacy Logic

Advanced Logic can communicate with the default logic props using Activation IDs.

Activation IDs represent HIGH and LOW signals and are independent of Execution IDs and Value IDs.

| Prop | When to use it |
|---|---|
| On Signal | Starts an Advanced Logic chain when a legacy signal changes or remains HIGH |
| Emit Signal | Sends a pulse to a legacy mechanism |
| Execution To Signal | Converts an Execution command into a legacy signal pulse |
| Boolean To Signal | Holds a signal HIGH until executed with a false value |
| Read Signal | Reads the current state of a legacy signal |
| Signal To Boolean | Provides the current signal state as a Boolean |

On Signal supports four modes:

- EveryHighTick — executes every tick while HIGH
- RisingEdge — executes when LOW changes to HIGH
- FallingEdge — executes when HIGH changes to LOW
- AnyChange — executes on either transition

Signals sent from Advanced Logic reach the legacy system on the next logical tick.

## Players and objects

To interact with a specific player or object, Advanced Logic uses references.

References identify actual game objects rather than their names.

A PlayerRef remains valid after the player respawns, while an EntityRef identifies a specific physical body that may be destroyed or replaced.

The **Is Valid** prop checks whether a reference is still valid. Use it before accessing objects that may have been destroyed or players who may have disconnected.

### Finding objects

| Prop | When to use it |
|---|---|
| Query Players | Finding all players, living players or members of a team |
| Query NPCs | Finding NPCs in the current scene |
| Query Inventory | Reading a player's weapon slots |
| Query Entities and Props | Finding entities or map props by type, tag, UID or area |
| Query Filter | Filtering query results by team, type, state, tag, location or owner |

Queries return collections that can be processed using Array or For Each.

They are particularly useful when an action needs to affect an entire team, multiple enemies or a group of objects.

### Reading and changing properties

**Game Property** reads information about a player, NPC, entity or prop.

**Set Property** changes a supported property.

Depending on the target, available properties include:

| Category | Examples |
|---|---|
| Health | Health, MaxHealth, IsAlive, IsConscious |
| Movement | Position, Velocity, Rotation |
| Physics | Mass, GravityScale, Friction, Bounciness |
| Appearance | Scale, Color, Opacity, Visible |
| Identity | Name, Team, Species |
| Inventory | CurrentWeapon, MagazineAmmo, Inventory |
| Statistics | Kills, Deaths, Headshots |
| Modifiers | SpeedMultiplier, JumpMultiplier, DamageMultiplier, Invulnerable |
| Object information | Enabled, Tags, ObjectType, UID, MessageText |

These props are useful for inspecting game state, modifying character abilities, moving objects, changing appearances and implementing custom gameplay mechanics.

Not every property is writable or supported by every object type.

### Player actions

| Prop | What it allows you to do |
|---|---|
| Player Action | Damage, heal, kill or respawn players; manage weapons, ammunition, inventory, teams, species, lives, movement modifiers and other player states |
| Teleport Player | Move a player to a Vector2 position, optionally resetting velocity |

Player Action is useful for equipment management, rewards, abilities and custom combat rules.

Teleport Player is useful for portals, checkpoints and returning players to designated locations.

## Physics and NPCs

| Prop | What it does and when to use it |
|---|---|
| Raycast | Finds the first physical object along a ray. Useful for checking line of sight, obstacles and objects in a given direction |
| Overlap | Finds physical entities within a circular or rectangular area. Useful for area damage, proximity checks and detecting nearby objects |
| Physics Action | Applies forces, impulses and torque, attaches bodies or registers collision monitoring. Useful for physical mechanisms and scripted movement |
| NPC Action | Controls NPC targets, AI, aggression, teams, weapons and horizontal movement. Useful for controlling enemies, allies and scripted characters |

Raycast provides Hit, Entity, Point, Normal and Distance outputs. Check Hit before using the returned entity.

Overlap returns a collection of unique EntityRef values.

Both queries support physics layer masks.

Physics actions require supported bodies and appropriate simulation authority.

NPC targets can still be reconsidered by the original AI. MoveTo controls horizontal movement rather than providing general-purpose pathfinding.

`MoveToWithAI` allows an NPC to move towards a horizontal destination while keeping its original AI enabled.

`SetFacingDirection` explicitly changes the direction an NPC is facing.

The NPC Spawner's `Idle movement` setting controls whether an NPC uses its prefab's default idle behavior or stays in place when it has no target.

### Creating objects

| Prop | Purpose |
|---|---|
| Entity Template | Defines a reusable Crate or NPC spawning template using a Template ID |
| Entity Action | Spawns, clones, destroys, damages, heals, activates, deactivates or tags supported entities |
| Prop Action | Activates or enables existing legacy props and changes supported Message text |

Entity Template does not spawn anything by itself. Use Entity Action / Spawn with the corresponding Template ID and a position.

Spawn and Clone return references to the created entities.

These props are useful for dynamic objects, enemy waves, destructible objectives and mechanisms that change during gameplay.

## Interaction and input

### Detectors

Detector can communicate directly with Advanced Logic through a Detector ID.

Configure its Mode Y field using the following syntax:

| Mode Y | Detects |
|---|---|
| `0 @10` | Players |
| `1 @10` | NPCs |
| `2 @10` | Both |

Here, `10` is the Detector ID. This is a special Detector syntax rather than a Value reference.

**Detector Event** executes when an object enters or leaves the detector.

**Detector State** reads the current number of occupants or whether the area is occupied.

These props are useful for checkpoints, capture zones, restricted areas, automatic doors and proximity-based events.

### Interaction

The **Interaction** prop creates an interactive point that players can activate using the game's Use key.

It provides configurable:

- Prompt text
- Interaction radius
- Shared cooldown or single-use behavior
- Team restriction
- Boolean access condition
- Enabled state
- Button visibility
- Button color
- Cooldown color

Its On Interact output starts the program, and `$player` identifies the interacting player.

Set Cooldown to `-1` to create a one time use interaction. Once successfully activated, it becomes unavailable to all players until the map is reloaded.

The button model can be hidden without disabling the interaction itself. This is useful for interacting with existing map objects, doors or invisible interaction points.

Interaction is useful for shops, terminals, conversations and control panels.

### Custom Input

The **Custom Input** prop allows maps to define their own keyboard actions.

| Mode | Behavior |
|---|---|
| Pressed | Activates when the key is pressed |
| Released | Activates when the key is released |
| Held | Activates repeatedly while held, up to five times per second |
| Axis | Uses two keys to produce values of -1, 0 or 1 |

Custom Input is useful for abilities, scripted equipment and custom vehicle or mechanism controls.

The event provides `$player`, `$action` and `$value`.

Custom Input is suppressed while interactive HUD UI mode is open.

In multiplayer, `F5` and `F6` are reserved while a headless server vote is displayed. Avoid relying on these keys for actions that must remain available during voting.

## HUD and presentation

| Prop | What it does and when to use it |
|---|---|
| HUD | Creates, updates, shows, hides or destroys custom interface elements and controls interactive UI mode. Useful for scores, objectives, timers, shops and custom menus |
| HUD Event | Detects HUD button presses. Useful for custom menus and interface-based actions |
| Camera | Changes camera position, zoom, followed entity or shake. Supports smooth camera transitions for cutscenes and scripted sequences |
| Sound | Plays, stops and modifies supported sounds. Useful for notifications, environmental audio and gameplay feedback |
| Effect | Creates or removes supported particle effects. Useful for teleportation, abilities and visual feedback |

### HUD elements

| Type | Purpose |
|---|---|
| Text | Displays messages or formatted values |
| Image | Displays a supported game texture |
| Progress Bar | Displays progress from 0 to 1 |
| Panel | Provides a visual background or container |
| Button | Provides an interactive interface element |

HUD elements are identified by Element IDs and can be displayed to all players, a specific player or a team.

Use the same Element ID when updating an existing element.

The additional inspector provides settings for position, size, anchor, color, opacity and other appearance options.

Personal HUD elements can share an Element ID while displaying different information to different players.

HUD buttons can be used through the pause menu or by explicitly opening interactive UI mode with the `Open UI` operation.

`Open UI` captures gameplay input for the selected audience, allowing players to interact with HUD buttons without opening the pause menu. Use `Close UI` to restore normal gameplay input.

Text and Button elements support TextMeshPro rich text, allowing you to format text using colors, bold, italics and other supported tags.

For example, `<b>Objective</b> <color=#40FF44>Ready</color>` displays a bold objective label followed by green text.

## Game modes and rules

Advanced Logic allows you to control match rules, scoring, round transitions and victory conditions.

| Prop | What it does and when to use it |
|---|---|
| Game Rule | Overrides supported game rules, including PvP, friendly fire, respawning, equipment, lives, gravity and round duration |
| Custom Game Mode | Disables selected built-in mechanics so they can be replaced with custom logic |
| Game Action | Controls scores, winners, rounds, level restarts and permitted map changes |
| Round Action | Starts, ends or restarts a round |
| Round Event | Executes when a round starts, ends or restarts |
| Round State | Reads the round number, active state, remaining time, winner or result stat |
| Reset Round Variables | Resets variables belonging to the Round scope |

Custom Game Mode does not automatically implement a new game mode. It allows your program to take responsibility for mechanics such as scoring and victory conditions

Game Action can declare individual players, teams or collections of players as winners. Passing `null` declares a draw

Round transitions reset Round variables but preserve Map and Player variables

To permit custom map rules, the host must enable `AllowMapGameRules = true`.

Scripted map changes require the destination to be included in the host's `MapChangeTargets` configuration (BepInEx config file).

## Multiplayer behavior

Advanced Logic executes on the host, but some actions must be applied by the client that owns the affected character.

This is why certain props provide different execution outputs:

| Output | Meaning |
|---|---|
| Done | The operation completed successfully |
| Error | The operation failed, was rejected or timed out |
| Queued | The host accepted the command for delivery to clients |

Queued does not guarantee that a client has already applied the command.

For supported remote player actions, execution waits for the owner's confirmation before continuing through Done.

Remember that:

- Players may disconnect during delays
- Entities may be destroyed while their references are still stored
- Remote properties may briefly contain outdated network information
- Certain operations require host authority or specific lobby permissions
- Multiple execution contexts may access the same shared variables

Use Is Valid, Error outputs and atomic variable modifications where appropriate.

## Debugging

The **Debug** prop prints information to the BepInEx log and debug screen (Ctrl + Shift + F9 for the host).

| Mode | Purpose |
|---|---|
| Value | Prints a value |
| Format | Prints a formatted message using `{0}` as a value placeholder |
| Context | Prints information about the current execution context |
| Variables | Prints available variable information |

Debug is useful for checking whether an execution chain starts, whether a condition returns the expected result and whether an action successfully completes.

If nothing works, check your Execution IDs first. If a value is incorrect, check its type, Value ID, variable name and scope.

## Performance

Prefer event-driven logic over constantly checking values in loops.

For example, Variable Event can update a HUD element when a score changes instead of updating it on every tick.

Avoid unnecessary physics queries, repeated world actions and unlimited loops without delays.

Advanced Logic has safety limits for operations performed per tick, spawned objects, HUD elements and other resources.

The number of placed props alone is not the main performance concern. What matters is how much work those props perform during execution.

## Addon integration

Addons can extend Advanced Logic with additional operations and events.

| Prop | Purpose |
|---|---|
| Addon Property | Reads a property registered by an addon |
| Addon Action | Executes an addon operation |
| Addon Query | Requests data from an addon |
| Addon Event | Reacts to an event published by an addon |

These props are useful for integrating gameplay mechanics provided by other mods.

They require the corresponding addon to be installed.

# Detailed

## Startup and variables

| Prop | Purpose | How to use | Fields, accepted values and what they do |
| --- | --- | --- | --- |
| Map Loaded | Initialize logic when the map finishes loading | Route it to your setup chain | **Execution Out** (execution ID) starts setup |
| Map Started | Run logic on the first simulation tick | Route it to gameplay startup | **Execution Out** (execution ID) starts gameplay logic |
| Constant | Provide a fixed typed value | Set the type and literal, then read its output | **Type** (type choice) sets the output type<br>**Value** (literal convertible to that type) supplies the data<br>**Value Out** (value ID) publishes it |
| Variable | Declare a typed variable | Place one definition and read its output or use a variable prop | **Type** (type choice) sets stored type<br>**Name** (1–128 letters, digits or underscores) names the variable<br>**Initial value** (literal convertible to the type) sets its starting value<br>**Scope** (scope choice) selects storage<br>**Value Out** (value ID) reads the current value |
| Get Variable | Read a named variable | Point it at an existing declaration | **Variable name** (String such as `"score"`) selects the variable<br>**Scope** (scope choice) selects storage<br>**Value Out** (value ID) publishes its current value |
| Set Variable | Replace a variable's value | Trigger it with the new value | **Execution In** (execution ID) starts the write<br>**Variable name** (String) selects the variable<br>**Value** (value convertible to its type) replaces it<br>**Scope** (scope choice) selects storage<br>**Execution Out** (execution ID) continues after the write |
| Modify Variable | Update a variable using its current value | Choose an operation and trigger it | **Execution In** (execution ID) starts the update<br>**Variable name** (String) and **Scope** (scope choice) select storage<br>**Operation** chooses `Set`, `Add`, `Subtract`, `Multiply`, `Divide`, `Modulo`, `Min`, `Max`, `Toggle`, `Reset` or `CompareExchange`<br>**Value or expected value** supplies the new value for Set, an Integer or Float for arithmetic or the expected value for CompareExchange<br>**Replacement** supplies the new value when CompareExchange matches<br>**Execution Out** and **Mismatch** (execution IDs) route success or a failed comparison<br>**Value Out** (value ID) publishes the resulting value |
| Variable Event | React when a variable changes | Match its declaration by name, type and scope | **Variable** (plain name) and **Type** (type choice) select the declaration<br>**Scope** (scope choice) listens across all owners for Player or Entity<br>**Execution Out** (execution ID) runs on a change<br>**Name**, **Previous**, **Current**, **Owner** (value IDs) publish the String name, old and new typed values, and the PlayerRef or EntityRef owner where applicable |

## Calculation and conversion

| Prop | Purpose | How to use | Fields, accepted values and what they do |
| --- | --- | --- | --- |
| Math | Calculate numbers or manipulate bits | Select an operation and read the result | **Operation**, **A**, **B**, **C** select the calculation and supply the [operands below](#math-operations)<br>**Value Out** (value ID) publishes the number |
| Compare | Test how two values relate | Use the Boolean result in a condition | **Operation** chooses `Equal`, `NotEqual`, `Greater`, `GreaterOrEqual`, `Less`, `LessOrEqual` or `ApproximatelyEqual`<br>**A**, **B** accept any values for equality and Integer or Float values for ordering or approximate equality, which uses a tolerance of `0.00001`<br>**Value Out** (value ID) publishes the Boolean |
| Boolean | Combine or invert conditions | Feed in Booleans and use the result as a condition | **Operation** chooses `And`, `Or`, `Xor`, `Not`, `Nand`, `Nor` or `Xnor`<br>**A**, **B** (Boolean) supply the operands, with only A used by Not<br>**Value Out** (value ID) publishes the Boolean |
| Convert | Convert a value to another type | Choose a target type and read its output | **Type** (type choice) sets the destination<br>**Value** supplies the source, such as an Integer, Float or numeric String for numeric conversion, a Boolean String for Boolean, or a comma-separated component String for Vector2 or Color<br>**Value Out** (value ID) publishes the converted value |
| Select | Pick one of two values | Read its output wherever a conditional value is needed | **Condition** (Boolean) selects **True value** or **False value** (any values)<br>**Value Out** (value ID) publishes the selected value |
| Random | Generate a number or pick a collection item | Trigger it once per draw and read the result on Done | **Execution In** (execution ID) draws a result<br>**Operation** chooses `Integer`, `Float` or `Item`<br>**Min**, **Max** (Integer or Float matching the operation) set the range, with an inclusive Integer maximum<br>**Collection** (Array or Dictionary) supplies items for Item, which picks a value<br>**Seed** (optional Integer or `null`) makes a draw repeatable when set<br>**Done**, **Error** (execution IDs) route the result or failure<br>**Value Out** (value ID) publishes the draw |
| Vector | Build or calculate with 2D vectors | Choose an operation and read its value | **Operation** and its inputs are listed under [Vector operations](#vector-operations)<br>**Value Out** (value ID) publishes a Vector2 or Float |
| String | Build, inspect or transform text | Choose an operation and read its value | **Operation** and its inputs are listed under [String operations](#string-operations)<br>**Value Out** (value ID) publishes a String, Integer, Boolean or Array |
| Color | Build or adjust colors | Choose an operation and read its value | **Operation** and its inputs are listed under [Color operations](#color-operations)<br>**Value Out** (value ID) publishes a Color or Float |

## Execution and timing

| Prop | Purpose | How to use | Fields, accepted values and what they do |
| --- | --- | --- | --- |
| Branch | Route execution by a Boolean condition | Wire each outcome to a separate chain | **Execution In** (execution ID) triggers the test<br>**Condition** (Boolean) chooses the path<br>**True**, **False** (execution IDs) route each outcome |
| Switch | Route execution by a matching value | Add cases in additional settings and wire a fallback | **Execution In** (execution ID) starts matching<br>**Value** (any value) is tested<br>**Cases** (up to 32 entries, each a unique literal and execution ID) route matches<br>**Default** (execution ID) routes unmatched values |
| Sequence | Run several execution paths in order | Enter step IDs or add them in additional settings | **Execution In** (execution ID) starts the sequence<br>**Steps** (up to 64 comma-separated execution IDs) run in the given order |
| Sleep | Delay the current execution | Place it between two actions | **Execution In** (execution ID) starts the delay<br>**Seconds** (Float seconds from 0 to 86400) sets the delay<br>**Execution Out** (execution ID) resumes the chain |
| Wait Until | Wait for a condition or timeout | Connect the success and timeout paths | **Execution In** (execution ID) starts polling<br>**Condition** (Boolean) is checked each tick<br>**Timeout (seconds)** (Float seconds from 0 to 86400) sets the deadline<br>**Done**, **Timeout** (execution IDs) route a true condition or deadline |
| Loop | Run a body repeatedly | Wire Body to the work and Done to the next action | **Execution In** (execution ID) starts the loop<br>**Mode** and **Count / condition / range** take `Repeat` with a nonnegative Integer count, `For` with Integer `start, exclusive end, step` and a nonzero step, `While` with a Boolean, or `Forever` with no argument<br>**Body**, **Done** (execution IDs) route each iteration and loop exit<br>**Value Out** (value ID) publishes the Integer loop counter inside Body |
| Break | Exit the current loop | Trigger it from a Loop or For Each body to proceed to Done | **Execution In** (execution ID) triggers the exit |
| Continue | Skip the rest of a loop iteration | Trigger it from a Loop or For Each body to advance the loop | **Execution In** (execution ID) triggers the skip |
| Get Execution | Identify the running execution | Read the reference and store it if another path needs it | **Value Out** (value ID) publishes the current ExecutionRef |
| Cancel Execution | Stop an active execution | Pass a live reference from Get Execution | **Execution In** (execution ID) triggers cancellation<br>**Execution** (ExecutionRef) selects the execution<br>**Execution Out** (execution ID) continues the cancelling chain if it is still active |
| Get Tick | Read the current simulation tick | Link its output to a value input | **Value Out** (value ID) publishes the Integer tick |
| Get Game Time | Read elapsed map simulation time | Link its output to a value input | **Value Out** (value ID) publishes Float seconds |
| Get Delta Time | Read the current simulation step length | Use its output for per-second calculations | **Value Out** (value ID) publishes Float seconds per tick |
| Timer | Run a countdown with tick and finish events | Give Start, Stop and Reset distinct execution IDs | **Start** starts a fresh countdown, **Stop** freezes the remaining time, and **Reset** restarts a running timer or clears a stopped one (execution IDs)<br>**Duration (seconds)** (Float seconds from 0 to 86400) sets the countdown<br>**Tick**, **Finished** (execution IDs) route updates and completion<br>**Value Out** (value ID) publishes remaining Float seconds |

## Functions, events and collections

| Prop | Purpose | How to use | Fields, accepted values and what they do |
| --- | --- | --- | --- |
| Function | Define a reusable execution chain | Add parameters, connect Body and use Return for a typed result | **Function ID** (nonnegative Integer) links calls to the definition<br>**Function name** (optional text) labels it<br>**Return type** (type choice) sets the output contract<br>**Body** (execution ID) starts the function<br>**Parameters** (up to 32 rows with a name, type and value ID) expose arguments inside the function |
| Call Function | Run a function and read its result | Match the Function ID and supply arguments in declaration order | **Execution In** (execution ID) triggers the call<br>**Function ID** (nonnegative Integer) selects the definition<br>**Arguments** (up to 32 value inputs matching parameter types) supply data<br>**Done**, **Error** (execution IDs) route success or failure<br>**Value Out** (value ID) publishes the return value |
| Return | Exit a function with a result | Trigger it inside the function body | **Execution In** (execution ID) triggers the return<br>**Return value** (value convertible to the declared type) supplies the result |
| Custom Event | Define a handler for a named event ID | Match it with Emit Event and wire the handler | **Event ID** (nonnegative Integer) identifies the event<br>**Event name** (optional text) labels it<br>**On event** (execution ID) starts the handler<br>**Parameters** (up to 32 rows with a name, type and value ID) expose event arguments |
| Emit Event | Send a custom event | Match a Custom Event's ID and argument order | **Execution In** (execution ID) triggers emission<br>**Event ID** (nonnegative Integer) selects the event<br>**Arguments** (up to 32 value inputs matching parameter types) carry data<br>**Done** (execution ID) continues the sender |
| Wait Event | Pause until a custom event arrives | Start waiting before the event is emitted | **Execution In** (execution ID) starts the wait<br>**Event ID** (nonnegative Integer) selects the event<br>**Timeout (seconds)** (Float seconds from 0 to 86400) sets the deadline, with 0 routing directly to Timeout<br>**Done**, **Timeout** (execution IDs) route receipt or expiry |
| Array | Store and manipulate an ordered list | Trigger Create and pass its output to other Array props | **Operation**, **Collection**, **Index / key / value**, **Value / count** select an [Array operation](#array-and-dictionary-operations) and supply its inputs<br>**Execution In**, **Execution Out** (execution IDs) run and continue triggered operations<br>**Value Out** (value ID) publishes the operation result |
| Dictionary | Store and look up keyed values | Trigger Create and pass its output to other Dictionary props | **Operation**, **Collection**, **Index / key / value**, **Value / count** select a [Dictionary operation](#array-and-dictionary-operations) and supply its inputs<br>**Execution In**, **Execution Out** (execution IDs) run and continue triggered operations<br>**Value Out** (value ID) publishes the operation result |
| For Each | Visit each entry in a collection | Link a collection and wire the per-entry work to Body | **Execution In** (execution ID) starts iteration<br>**Collection** (Array or Dictionary) supplies a snapshot of entries<br>**Body**, **Done** (execution IDs) route each entry and completion<br>**Element**, **Index**, **Key** (value IDs) publish the current value, zero-based Integer iteration index and entry key |

## Legacy signals and debugging

| Prop | Purpose | How to use | Fields, accepted values and what they do |
| --- | --- | --- | --- |
| Emit Signal | Pulse a legacy activation ID | Connect an execution path to a legacy prop's activation ID | **Execution In** (execution ID) triggers the pulse<br>**Activation ID** (nonnegative Integer) selects the legacy channel<br>**Execution Out** (execution ID) continues the chain |
| Execution To Signal | Convert execution into a legacy pulse | Wire it the same way as Emit Signal | **Execution In** (execution ID) triggers the pulse<br>**Activation ID** (nonnegative Integer) selects the legacy channel<br>**Execution Out** (execution ID) continues the chain |
| Boolean To Signal | Hold or release a legacy signal | Trigger it to apply the current Boolean and trigger it again to change it | **Execution In** (execution ID) applies **State** (Boolean), where true holds the signal high and false releases it<br>**Activation ID** (nonnegative Integer) selects the channel<br>**Execution Out** (execution ID) continues the chain |
| On Signal | Start execution from a legacy signal | Match an activation ID and choose when to fire | **Activation ID** (nonnegative Integer) selects the channel<br>**Mode** takes `EveryHighTick`, `RisingEdge`, `FallingEdge` or `AnyChange`<br>**Execution Out** (execution ID) starts the chain |
| Read Signal | Read a legacy activation channel | Link the output to a condition input | **Activation ID** (nonnegative Integer) selects the channel<br>**Value Out** (value ID) publishes whether the signal is high |
| Signal To Boolean | Convert a legacy signal to a Boolean value | Wire it the same way as Read Signal | **Activation ID** (nonnegative Integer) selects the channel<br>**Value Out** (value ID) publishes whether the signal is high |
| Debug | Inspect values or execution state | Put it in the chain you want to inspect | **Execution In** (execution ID) triggers logging<br>**Mode** takes `Value`, `Format`, `Context` or `Variables`<br>**Value** (any value) supplies the data for Value or Format<br>**Format** (plain text up to 256 characters) replaces `{0}` with the value<br>**Execution Out** (execution ID) continues the chain |

## Players, entities and physics

| Prop | Purpose | How to use | Fields, accepted values and what they do |
| --- | --- | --- | --- |
| Player Event | React to player activity | Choose an event and use its outputs in the handler | **Event** takes `Joined`, `Left`, `Spawned`, `Respawned`, `Died`, `Killed`, `Damaged`, `Healed`, `Unconscious`, `Recovered`, `SpeciesChanged`, `TeamChanged`, `VehicleEntered`, `VehicleExited`, `WeaponChanged`, `WeaponFired`, `WeaponReloaded`, `WeaponPickedUp`, `WeaponDropped`, `WeaponHit`, `ItemAdded`, `ItemRemoved`, `Carried`, `Dropped`, `Grabbed`, `Released`<br>**Execution Out** (execution ID) starts the handler<br>**Player**, **Body**, **Position**, **Victim** (value IDs) publish the subject PlayerRef, body EntityRef, Vector2 position and victim PlayerRef for Killed, Died or WeaponHit when available |
| Detector Event | React when a detector gains or loses an occupant | Enter `2 @5` in Player Detector's **Targets** for players and NPCs, then set Detector ID to `5` | **Detector ID** (nonnegative Integer) selects the detector<br>**Transition** takes `Enter` or `Leave`<br>**Execution Out** (execution ID) starts the handler<br>**Player**, **Entity**, **Occupant count**, **Is occupied** (value IDs) publish the PlayerRef when applicable, EntityRef, Integer count and Boolean occupancy |
| Detector State | Check current detector occupancy | Set the same Detector ID as the Player Detector suffix | **Detector ID** (nonnegative Integer) selects the detector<br>**Property** takes `Count` for an Integer or `IsOccupied` for a Boolean<br>**Value Out** (value ID) publishes the state |
| Before Event | Inspect an event before the game applies it | Choose an event and run Event Control immediately if you need to change the outcome | **Before** takes `Damage`, `Death`, `Respawn`, `ItemPickup` or `Interaction`<br>**Execution Out** (execution ID) starts the handler<br>**Player** (value ID) publishes the subject PlayerRef<br>**Damage amount** publishes Float damage, **Position** publishes a Vector2 for Respawn, ItemPickup or Interaction, and **Item entity** publishes an EntityRef for ItemPickup (value IDs) |
| Event Control | Cancel or adjust an event handled by Before Event | Trigger it in that event's immediate execution chain | **Execution In** (execution ID) applies the change<br>**Action** takes `Cancel`, `SetAmount` for Damage or `SetPosition` for Respawn<br>**Damage amount or respawn position** (Float or Vector2) supplies the replacement when used<br>**Execution Out** (execution ID) continues the handler |
| Entity Event | React to a tracked entity changing | Select an event and read its entity in the handler | **Event** takes `Spawned`, `Destroyed`, `Damaged`, `Healed` or `Activated`<br>**Execution Out** (execution ID) starts the handler<br>**Value Out** (value ID) publishes the EntityRef<br>**Amount** (value ID) publishes Float damage or healing when applicable |
| Collision Event | React to a watched body touching or leaving another collider | Enable Physics Action → WatchCollisions on the body first | **Event** takes `Enter` or `Exit`<br>**Execution Out** (execution ID) starts the handler<br>**Value Out**, **Other entity** (value IDs) publish the watched body and other collider as EntityRef values |
| NPC Event | React to an NPC lifecycle event | Choose the event and use the NPC reference in the handler | **Event** takes `Spawned`, `Damaged`, `Killed` or `Destroyed`<br>**Execution Out** (execution ID) starts the handler<br>**Value Out**, **Position** (value IDs) publish the NpcRef and Vector2 position |
| Game Property | Read live game data | Feed in a reference from an event or query | **Property**, **Target** select a [game property](#game-properties) and the accepted reference<br>**Typed result** (value ID) publishes the selected property |
| Set Property | Change a writable game property | Pick a writable property and trigger it with a target and value | **Execution In** (execution ID) starts the write<br>**Property**, **Target**, **New value** use a writable entry from [game properties](#game-properties)<br>**Done**, **Error** (execution IDs) route success or failure |
| Is Valid | Test whether a game reference still resolves | Check a reference before passing it to an action | **Reference** (PlayerRef, EntityRef, NpcRef, PropRef or `null`) supplies the target<br>**Value Out** (value ID) publishes the Boolean |
| Query Players | Get player references | Trigger the query and pass its result to For Each or Array | **Execution In** (execution ID) runs the query<br>**Query** takes `AllPlayers`, `AlivePlayers` or `PlayersInTeam`<br>**Team** (String) selects a team for PlayersInTeam<br>**Execution Out** (execution ID) continues after the query<br>**Array result** (value ID) publishes PlayerRef entries |
| Query NPCs | Get NPC references | Trigger the query and read the result downstream | **Execution In**, **Execution Out** (execution IDs) run and continue the query<br>**Array result** (value ID) publishes NpcRef entries |
| Query Inventory | List a player's inventory | Trigger it with a PlayerRef | **Execution In**, **Execution Out** (execution IDs) run and continue the query<br>**Player** (PlayerRef) selects whose inventory to read<br>**Array result** (value ID) publishes weapon-slot names as Strings or `null` for empty slots |
| Query Entities and Props | Find physical entities or map props | Pick a query and use the returned references | **Execution In**, **Execution Out** (execution IDs) run and continue the query<br>**Query** takes `AllEntities` with no input, `EntitiesByType` or `PropsByType` with a String type,`NpcByUID` with a String NPC UID, `EntitiesByTag` or `PropsByTag` with a String tag, `PropsByUID` with a String map prop UID, or `EntitiesInArea` with a Vector2 center and Float radius or Vector2 box size<br>**Array result** (value ID) publishes EntityRef, NpcRef or PropRef entries |
| Query Filter | Narrow an array of game references | Feed in an array from a query and choose a filter | **Execution In** (execution ID) runs filtering<br>**Source** (Array of up to 1024 entries) supplies candidates<br>**Filter** takes `Type`, `Team`, or `Tag` with the matching String field, `State` with `"Alive"`, `"Dead"`, `"Conscious"`, `"Unconscious"`, `"Enabled"` or `"Disabled"`, `WithinRadius` with Vector2 center and Float radius greater than 0 and up to 10000, `WithinBox` with Vector2 center and positive Vector2 box dimensions up to 10000, or `OwnedBy` with PlayerRef<br>**Done**, **Error** (execution IDs) route success or failure<br>**Array result** (value ID) publishes matching references |
| Raycast | Find the first collider along a ray | Supply a start point, direction and distance | **Execution In**, **Execution Out** (execution IDs) run and continue the cast<br>**Origin** (Vector2) sets the start and **Direction** (nonzero Vector2) sets the heading<br>**Distance** (Float greater than 0 and up to 10000) limits the cast<br>**Layer mask** (signed Integer bit mask or blank for default) selects layers<br>**Output IDs** (up to five comma-separated value IDs, in order) publish Hit (Boolean), Entity (EntityRef), Point and Normal (Vector2), Distance (Float) |
| Overlap | Find colliders inside a circle or box | Supply an area and use the returned entity array | **Execution In**, **Execution Out** (execution IDs) run and continue the query<br>**Center** (Vector2) sets the area center<br>**Radius or box size** (positive Float radius or positive Vector2 width and height, up to 10000 per component) sets the area<br>**Layer mask** (signed Integer bit mask or blank for default) selects layers<br>**Array result** (value ID) publishes entity references |
| Physics Action | Apply physics or watch collisions | Select an action and give it a body reference | **Execution In** (execution ID) triggers the action<br>**Action** and its arguments are listed under [world actions](#world-actions)<br>**Done**, **Error** (execution IDs) route success or failure |
| NPC Action | Change an NPC's behavior | Pass an NPC reference from a query or event | **Execution In** (execution ID) triggers the action<br>**Action** and its arguments are listed under [world actions](#world-actions)<br>**Done**, **Error** (execution IDs) route success or failure |
| Entity Template | Define an entity that logic can spawn | Give it an ID and use that ID with Entity Action → Spawn | **Template ID** (nonnegative Integer) identifies the template<br>**Kind** takes `Crate` or `NPC`<br>**Prefab or species** (built-in name up to 96 characters) selects what to spawn<br>**NPC team** (optional text up to 64 characters) assigns the NPC team |
| Entity Action | Spawn, clone or change a world entity | Choose an action and pass a template ID or entity reference | **Execution In** (execution ID) triggers the action<br>**Action** and its arguments are listed under [world actions](#world-actions)<br>**Done**, **Error** (execution IDs) route success or failure<br>**EntityRef result** (value ID) publishes the created entity for Spawn or Clone |
| Prop Action | Operate an existing map prop | Find a supported legacy prop with Query Entities and Props and extract its PropRef | **Execution In** (execution ID) triggers the action<br>**Action** and its arguments are listed under [world actions](#world-actions)<br>**Done**, **Error** (execution IDs) route success or failure |
| Player Action | Change a player, body or inventory | Pick an action and supply a PlayerRef | **Execution In** (execution ID) triggers the action<br>**Action**, **Player** (PlayerRef) and the [action-specific fields](#player-action-operations) select and configure the operation<br>**Done**, **Error** (execution IDs) route success or failure |
| Teleport Player | Move a player to a world position | Pass a PlayerRef and a destination vector | **Execution In** (execution ID) starts teleporting<br>**Player** (PlayerRef) selects the target<br>**Position** (Vector2) sets the destination<br>**Reset velocity** (Boolean) chooses whether to clear momentum<br>**Done**, **Error** (execution IDs) route success or failure |

### Finding a specific map NPC

Use `Query Entities and Props` with `NpcByUID` to find an NPC placed directly in the level editor.

Click **Select a map NPC** to select an NPC by its name and position. The editor assigns an UID and fills in the NPC UID field automatically.

The query returns an Array containing one NpcRef if the NPC is found, or an empty Array otherwise.

Check the Array length before reading the element at index `0`.

For NPCs created dynamically using Entity Action → Spawn, use the reference returned by Spawn instead.

## Input, presentation and addons

| Prop | Purpose | How to use | Fields, accepted values and what they do |
| --- | --- | --- | --- |
| Custom Input | Start logic from a player's key input | Assign a unique Action ID and connect the event path | **Action ID** (nonnegative Integer) identifies the binding<br>**Mode** takes `Pressed`, `Released`, `Held` or `Axis`<br>**Key / positive key**, **Negative key** take Unity key names `A`–`Z`, `Alpha0`–`Alpha9`, `Keypad0`–`Keypad9`, `F1`–`F12`, `Comma`, `Period`, `Minus` or `Equals`, with a distinct negative key for Axis only<br>**Execution Out** (execution ID) starts the handler<br>**Player**, **Action**, **Input value** (value IDs) publish the PlayerRef, Integer Action ID and Float input value |
| Interaction | Add a world prompt and a usable interaction point | Place it where players should interact and wire On Interact | **Prompt** (plain text, 1–96 single-line characters) displays the action text<br>**Radius** (Float from 0.1 to 32 world units) sets reach<br>**Cooldown** (Integer seconds from 0 to 3600) limits repeat use. `-1` makes the interaction single-use for all players until the map is reloaded. Rejected or cancelled interactions do not consume the single use.<br>**Team** (plain text up to 64 characters or blank for everyone) filters players<br>**Condition** (Boolean value input or blank for true) gates use<br>**Enabled** (Boolean) controls the starting state<br><br>Show button (Boolean, default `true`) controls the visibility of the button model without disabling the prompt or interaction.
<br>Button color (HTML color text, default `#FF9939`) sets the normal button color.
<br>Cooldown color (HTML color text or blank) sets the button color during cooldown. For single-use interactions, this color remains after successful activation.**On Interact** (execution ID) starts the handler<br>**Activator**, **Position** (value IDs) publish the PlayerRef and Vector2 position |
| HUD | Create or manage an on-screen element | Create an element, then reuse its ID to update or remove it | **Execution In** (execution ID) triggers the change<br>**Element ID** (nonnegative Integer) identifies the element<br>**Operation** takes `Create`, `Update`, `Open UI`, `Close UI`, `Show`, `Hide` or `Destroy`<br>**Queued**, **Error** (execution IDs) route a queued change or failure<br>[HUD style fields](#hud-style-fields) configure Create and Update <br>Open UI and Close UI capture or release gameplay input for the selected audience
<br>Audience takes `All`, `Player` or `Team`
<br>Audience target takes `null` for All, PlayerRef for Player, or String team name for Team
<br>Use the same dedicated Element ID and audience for Open UI and Close UI, separate from visible HUD elements |
| HUD Event | React to a HUD button click | Match the Element ID of a Button | **Element ID** (nonnegative Integer) selects the button<br>**Execution Out** (execution ID) starts the handler<br>**Player**, **Element** (value IDs) publish the clicking PlayerRef and Integer Element ID |
| Camera | Control player cameras | Choose an operation and send it to one player or everyone | **Execution In** (execution ID) triggers the change<br>**Operation** takes `SetPosition` (Vector2), `FollowEntity` (game reference), `SetZoom` (Float 2–30), `Shake` (Float strength 0–1.5 and Float duration 0.05–3 seconds) or `Reset` (no extra input)<br><br>`SmoothPosition` smoothly moves the camera to Position (Vector2, up to ±100000 per axis)
<br>`SmoothZoom` smoothly changes Zoom (Float from 2 to 30)
<br>`SmoothReset` smoothly restores the normal camera position and zoom
<br>Duration (seconds) for smooth operations takes a Float from 0.05 to 30, default `1`
<br>Curve takes `Linear`, `EaseIn`, `EaseOut` or `EaseInOut`, default `EaseInOut`**Recipient** (PlayerRef or `null` for everyone) selects the audience<br>**Queued**, **Error** (execution IDs) route a queued change or failure<br>Queued confirms that the camera command was queued, not that the camera transition has finished |
| Sound | Play or control a built-in sound | Play a sound and reuse its ID to control playback | **Execution In** (execution ID) triggers the operation<br>**Sound ID** (nonnegative Integer) identifies the playback instance<br>**Operation** takes `Play`, `Stop`, `SetVolume` (Float 0–1) or `SetPitch` (Float 0.25–3)<br>For Play, **Recipient** (PlayerRef or `null` for all) selects listeners, **Sound** (resource path text) selects a clip, such as `sounds/footstep/wood/1`, and **Playback** takes `2D`, `Spatial`, `2DLoop` or `SpatialLoop`<br>**Position** (Vector2) locates spatial sounds<br>**Queued**, **Error** (execution IDs) route a queued change or failure |
| Effect | Create or remove a built-in visual effect | Create an effect at a position and reuse its ID to destroy it | **Execution In** (execution ID) triggers the operation<br>**Effect ID** (nonnegative Integer) identifies the effect<br>**Operation** takes `Create` or `Destroy`<br>For Create, **Recipient** (PlayerRef or `null` for all) selects viewers, **Position** (Vector2) places the effect, **Effect** (prefab name text) selects a particle-only prefab from the game’s `Resources/Spawnables` catalog, and **Lifetime** (Float 0.15–30 seconds) sets its duration<br>**Queued**, **Error** (execution IDs) route a queued change or failure |
| Addon Property | Read a value from an installed addon | Enter the registered property ID and link its result | **Addon ID** (registered `plugin.guid/name@version`) selects the property<br>**Argument 1–3** (values matching the addon's signature) supply inputs<br>**Value Out** (value ID) publishes the addon's typed value |
| Addon Action | Run an installed addon's action | Enter the registered action ID and trigger it | **Execution In** (execution ID) invokes the action<br>**Addon ID** (registered `plugin.guid/name@version`) selects it<br>**Argument 1–3** (values matching the addon's signature) supply inputs<br>**Done**, **Error** (execution IDs) route success or failure |
| Addon Query | Run an addon operation with a result | Trigger the registered query and read its output on Done | **Execution In** (execution ID) invokes the query<br>**Addon ID** (registered `plugin.guid/name@version`) selects it<br>**Argument 1–3** (values matching the addon's signature) supply inputs<br>**Done**, **Error** (execution IDs) route success or failure<br>**Value Out** (value ID) publishes the addon's typed result |
| Addon Event | React to an event from an installed addon | Enter the registered event ID and wire the handler | **Addon ID** (registered `plugin.guid/name@version`) selects the event<br>**Execution Out** (execution ID) starts the handler<br>**Argument 1–3** (value IDs) publish the event data in signature order |

## Rounds and game rules

| Prop | Purpose | How to use | Fields, accepted values and what they do |
| --- | --- | --- | --- |
| Round Action | Control the current round | Choose the round transition and trigger it | **Execution In** (execution ID) applies the action<br>**Action** takes `Start`, `End` or `Restart`<br>**Done**, **Error** (execution IDs) route success or failure |
| Round Event | Run logic on a round transition | Choose the event and wire its handler | **Event** takes `Started`, `Ended` or `Restarted`<br>**Execution Out** (execution ID) starts the handler<br>**Value Out** (value ID) publishes the Integer round number |
| Round State | Read the current round status | Choose the property needed by your logic | **Property** takes `Number` (Integer), `IsActive` (Boolean), `TimeRemaining` (Float seconds), `HasResult` (Boolean) or `Winner` (PlayerRef, player Array, team String or `null`)<br>**Value Out** (value ID) publishes the selected state |
| Reset Round Variables | Restore Round-scope variables to their initial values | Trigger at your chosen reset point | **Execution In**, **Execution Out** (execution IDs) run and continue the reset |
| Game Action | Manage round flow, scores, winners or maps | Choose the action and trigger it from your game logic | **Execution In** (execution ID) applies the action<br>**Action** takes `StartRound`, `EndRound`, `RestartRound`, `RestartLevel`, `ResetScores`, `SetScore` or `AddScore` (PlayerRef and Integer score), `SetWinner` (PlayerRef, player Array, team String or `null` for draw), or `ChangeMap` (String map name, multiplayer host only)<br>**Done**, **Error** (execution IDs) route success or failure |
| Game Rule | Override a permitted rule for the lifetime of the map | Place one prop per rule and enable map game rules on the host | **Rule** selects the setting and **Value** supplies its [rule-specific value](#game-rule-values) |
| Custom Game Mode | Disable standard modes or round behavior for a custom map | Place one prop and enable map game rules on the host | **Disable Auto Restart**, **Disable Gun Game**, **Disable Prop Hunt**, **Disable Scoring**, **Disable Win Conditions** (each `On` for `true` or `Off` for `false`) disable the corresponding standard behavior when on |

## Math operations

| Operation | Inputs and result |
| --- | --- |
| `Add`, `Subtract`, `Multiply`, `Divide`, `Modulo` | Integer or Float **A**, **B** give the sum, difference, product, quotient or remainder, with a nonzero B for Divide and Modulo |
| `Power` | Integer or Float **A** is the base and **B** is the exponent |
| `SquareRoot` | Integer or Float **A** is the nonnegative input |
| `Min`, `Max` | Integer or Float **A**, **B** supply the two candidates |
| `Clamp` | Integer or Float **A** is the input, **B** the minimum and **C (Maximum)** the maximum |
| `Abs`, `Negate`, `Sign`, `Floor`, `Ceil`, `Round` | Integer or Float **A** gives the magnitude, opposite, sign, floor, ceiling or rounded number |
| `Sin`, `Cos`, `Tan` | Integer or Float **A** is an angle in radians |
| `Asin`, `Acos`, `Atan` | Integer or Float **A** supplies the ratio and the result is in radians, with A between -1 and 1 for Asin and Acos |
| `Atan2` | Integer or Float **A** is Y and **B** is X for the angle in radians |
| `Lerp` | Integer or Float **A**, **B** are endpoints and **C (Fraction)** controls interpolation |
| `And`, `Or`, `Xor`, `Not` | Integer **A**, **B** supply bit patterns, with only A used for Not |
| `LeftShift`, `RightShift` | Integer **A** is shifted by Integer **B** from 0 to 31 bits |

## Vector operations

| Operation | Inputs and result |
| --- | --- |
| `Compose` | **X**, **Y** (Float) set the two Vector2 components |
| `GetX`, `GetY`, `Length` | **Vector** (Vector2) yields a component or its magnitude as Float |
| `Normalize` | **Vector** (Vector2) yields a unit vector or zero for a zero vector |
| `Add`, `Subtract` | **Vector**, **Other vector** (Vector2) yield their sum or difference |
| `Distance`, `Dot`, `Angle` | **Vector**, **Other vector** (Vector2) yield distance, dot product or signed angle in radians as Float |
| `Multiply`, `Divide` | **Vector** (Vector2) is scaled by **Value** (Float), with a nonzero divisor |
| `Rotate` | **Vector** (Vector2) turns by **Radians** (Float) |
| `Lerp` | **Vector**, **Other vector** (Vector2) set the endpoints and **Fraction** (Float) controls interpolation |

## String operations

| Operation | Inputs and result |
| --- | --- |
| `Concat` | Appends **Suffix** to **Text** (both String) |
| `Format` | **Pattern** (String) contains placeholders such as `{0}` and **Arguments** (one value or an Array) supply replacements |
| `Length` | **Text** (String) yields its length as Integer |
| `Contains`, `StartsWith`, `EndsWith` | **Text** and **Search**, **Prefix** or **Suffix** (String) give a case-sensitive Boolean match |
| `Substring` | Extracts from **Text** (String) using **Start** (zero-based Integer) and **Length** (nonnegative Integer within the remaining text) |
| `Replace` | Replaces every case-sensitive **Search** (nonempty String) in **Text** with **Replacement** (String) |
| `Split` | Splits **Text** (String) at **Separator** (nonempty String) into an Array of Strings |
| `Join` | Combines **Source** (Array of Strings) using **Separator** (String) |
| `Uppercase`, `Lowercase`, `Trim` | Changes the case of **Text** (String) or removes surrounding whitespace |

## Color operations

| Operation | Inputs and result |
| --- | --- |
| `Compose` | **Red**, **Green**, **Blue** (Float 0–1) create an opaque Color |
| `GetRed`, `GetGreen`, `GetBlue`, `GetAlpha` | **Color** supplies the selected channel as Float |
| `WithRed`, `WithGreen`, `WithBlue`, `WithAlpha` | **Color** supplies the source and **Value** (Float 0–1) replaces the selected channel |
| `Lerp` | **Color**, **Other color** supply the endpoints and **Fraction** (Float clamped to 0–1) blends between them |

## Array and Dictionary operations

**Collection** takes an Array or Dictionary reference of the matching kind for every operation except Create<br>Array indices start at zero and Dictionary keys are Integer or String<br>Rows that say “reads” evaluate through **Value Out** and the other operations run through **Execution In**

| Prop | Operation | Additional inputs and result |
| --- | --- | --- |
| Both | `Create` | Publishes a new empty collection |
| Both | `Clear`, `Copy` | Empties the source or publishes a copy |
| Array | `Get` | Reads the element at **Index** (Integer) |
| Array | `Length` | Reads the Integer element count |
| Array | `Contains`, `IndexOf` | Reads whether **Value** exists or its first Integer index, with `-1` for missing |
| Array | `Set`, `Insert` | Replaces or inserts **Value** at **Index** (Integer), with insertion allowed at the end |
| Array | `Push`, `Pop` | Appends **Value** or removes and returns the last element |
| Array | `RemoveAt`, `RemoveValue` | Removes at **Index** (Integer) or removes the first matching **Value** and returns whether it was found |
| Array | `Sort`, `Reverse`, `Shuffle` | Sorts numeric entries or Strings, reverses order or randomizes order in place |
| Array | `Slice` | Publishes a new Array using **Index** (Integer start) and **Count** (nonnegative Integer length within the remaining array) |
| Dictionary | `Get`, `GetOrDefault` | Reads the entry at **Key**, with **Value** as a fallback for GetOrDefault |
| Dictionary | `ContainsKey`, `Count` | Reads whether **Key** exists or the Integer entry count |
| Dictionary | `Set`, `Remove` | Writes **Value** at **Key** or removes **Key** and returns whether it existed |
| Dictionary | `Keys`, `Values` | Publishes a new Array of keys or values |

## HUD style fields

| Field | Accepted values | Purpose |
| --- | --- | --- |
| Element type | `Text`, `Image`, `Progress Bar`, `Panel`, `Button` | Selects how the element is drawn |
| Audience | `All`, `Player`, `Team` | Selects who sees it |
| Audience target | `null` for All, PlayerRef for Player, or String team name for Team | Selects a specific player or team |
| Content | String up to 256 characters for Text or Button, Unity texture resource ID up to 128 characters for Image, or Float from 0 to 1 for Progress Bar | Sets the displayed content. Text and Button support TextMeshPro rich text tags, which count towards the 256-character limit. Panel has no displayed content |
| Anchor | `TopLeft`, `Top`, `TopRight`, `Left`, `Center`, `Right`, `BottomLeft`, `Bottom`, `BottomRight` | Picks a screen anchor |
| Position | Vector2 as plain `X,Y` with two Floats from -4096 to 4096, such as `16.5,16` | Offsets the element in reference pixels |
| Size | Vector2 as plain `Width,Height` with two Floats greater than 0 and up to 4096, such as `240.5,36` | Sizes the element in reference pixels |
| Color | HTML color text such as `#FFFFFF` | Sets the element tint |
| Opacity | Float from 0 to 1, such as `0.5` | Sets transparency |
| Font size | Integer from 8 to 72 | Sets text size |

### Interactive HUD example

You can create a custom menu that opens without using the pause menu.

For example, create a terminal using an Interaction prop:

| Prop | Settings |
| --- | --- |
| HUD | Operation: `Create`, Element type: `Button`, Element ID: `101`, Audience: `Player`, Audience target: `$player`, Content: `"Close"` |
| HUD | Operation: `Open UI`, Element ID: `100`, Audience: `Player`, Audience target: `$player` |

Trigger both HUD props from the Interaction execution chain.

To close the menu, configure a HUD Event with Element ID `101` and connect it to the following actions:

| Prop | Settings |
| --- | --- |
| HUD | Operation: `Hide`, Element ID: `101`, Audience: `Player`, Audience target: `$player` |
| HUD | Operation: `Close UI`, Element ID: `100`, Audience: `Player`, Audience target: `$player` |

Use HUD Event rather than Custom Input to close the menu, since gameplay input is captured while the UI is open.

### Rich text

Text and Button elements support TextMeshPro rich text formatting.

| Content | Appearance |
| --- | --- |
| `<b>Warning</b>` | Bold text |
| `<i>Optional objective</i>` | Italic text |
| `<color=#FF0000>Danger</color>` | Red text |
| `<color=#40FF44>Completed</color>` | Green text |
| `<b><color=#FF9939>Interact</color></b>` | Bold orange text |

Formatting tags are included in the 256-character content limit.

## World actions

| Prop | Action | Fields, accepted values and what they do |
| --- | --- | --- |
| Physics Action | `ApplyForce`, `ApplyImpulse`, `ApplyTorque` | **Body** (EntityRef, NpcRef or PlayerRef) receives **Force** or **Impulse** (Vector2 up to ±10000 per axis) or **Torque** (Float from -10000 to 10000) |
| Physics Action | `Attach`, `Detach` | **Body** (EntityRef, NpcRef or PlayerRef) is attached to **Anchor** (same reference types or `null` for a fixed world anchor), or detached |
| Physics Action | `WatchCollisions` | **Body** (EntityRef, NpcRef or PlayerRef) starts or stops emitting Collision Events according to **Watch** (Boolean) |
| NPC Action | `SetTarget`, `ClearTarget` | **NPC** (NpcRef or EntityRef) selects the NPC and **Target** (EntityRef, NpcRef or PlayerRef) supplies the target for SetTarget |
| NPC Action | `SetAIEnabled`, `SetAggression` | **NPC** (NpcRef or EntityRef) receives **AI enabled** or **Aggressive** (Boolean) |
| NPC Action | `SetTeam`, `SetWeapon` | **NPC** (NpcRef or EntityRef) receives a **Team** or **Weapon** name (String) |
| NPC Action | `MoveTo` | NPC (NpcRef or EntityRef) moves towards Position (Vector2) along the horizontal axis |
| NPC Action | `MoveToWithAI` | NPC (NpcRef or EntityRef) moves towards Position (Vector2) along the horizontal axis while keeping its original AI enabled |
| NPC Action | `StopMoving` | NPC (NpcRef or EntityRef) stops its scripted movement. No Position input is required |
| NPC Action | `SetFacingDirection` | NPC (NpcRef or EntityRef) receives Direction (Float), either `-1` for left or `1` for right |
| Entity Action | `Spawn`, `Clone` | **Template ID** (Integer) selects a spawn template or **Entity** (EntityRef) selects a source to clone, and **Position** (Vector2) sets where it appears |
| Entity Action | `Destroy` | **Entity** (EntityRef) selects the managed entity to remove |
| Entity Action | `AddTag`, `RemoveTag` | **Entity** (EntityRef, NpcRef, PlayerRef or PropRef) gains or loses **Tag** (String) |
| Entity Action | `Damage`, `Heal` | **Entity** (EntityRef, NpcRef, PlayerRef or PropRef accepted by the field) receives **Amount** (Float) where the target supports that action |
| Entity Action | `Activate`, `Deactivate` | **Entity** (EntityRef, NpcRef, PlayerRef or PropRef accepted by the field) is enabled or disabled where supported |
| Prop Action | `Activate`, `SetEnabled`, `SetMessage` | **Prop** (PropRef) receives **Activation ID** (nonnegative Integer), **Enabled** (Boolean) or **Message** (String) where the prop supports that action |

### Scripted NPC movement

MoveToWithAI enables the original AI and directs the NPC towards the specified horizontal position until it is within 0.3 world units of the target.

This operation controls horizontal movement and does not provide general-purpose pathfinding. (TODO!)

While MoveToWithAI is active, the NPC's facing direction is constrained by its movement direction. Use SetFacingDirection after the NPC reaches its destination if it needs to face another direction.

The NPC Spawner also provides an Idle movement setting:

| Mode | Behavior |
| --- | --- |
| `Prefab default` | Uses the prefab's original idle movement behavior |
| `Stay in place` | Prevents idle movement when the NPC has no target |

## Player Action operations

Each action requires **Player** (PlayerRef) to select its target

| Action | Additional fields, accepted values and what they do |
| --- | --- |
| `Damage` | **Damage** (Float greater than 0 and up to 10000) sets the amount and optional **Damage details** takes an attacker PlayerRef, body-part Integer index or String name, `null`, or a Dictionary with `"attacker"` and `"part"` keys |
| `Kill` | Optional **Kill details** takes a killer PlayerRef, death cause String, `null`, or a Dictionary with `"killer"` and `"cause"` keys<br>Death causes are `Unknown`, `Fire`, `Drowning`, `Suffocation`, `Fall`, `Saw`, `Acid`, `Restart`, `SelfKill`, `Explosion`, `HotPlate`, `Observer`, `Incinerator`, `Telekinesis`, `EatenByDune` |
| `Heal`, `SetHealth` | **Health** (Float greater than 0 and up to 10000) sets the amount to restore or the new health |
| `GiveWeapon`, `RemoveWeapon`, `EquipWeapon` | **Weapon** (String name) selects the weapon |
| `SetAmmo` | **Weapon** (String name) selects the weapon and **Amount** (Integer 0–10000) sets its ammo |
| `GiveItem`, `RemoveItem` | **Item** (String name) selects the item and **Amount** (Integer 1–10000) sets the count |
| `SetLoadout` | **Loadout** (Array of up to three weapon-name Strings or `null` slots) supplies the weapon slots |
| `ApplyImpulse` | **Impulse** (Vector2) sets the push direction and strength |
| `ChangeSpecies`, `ChangeTeam` | **Species** or **Team** (String name) sets the new species or team |
| `Respawn` | **Position** (Vector2 or `null`) uses a specific destination or normal spawn selection |
| `SetConsciousness`, `SetObserver` | **Conscious** or **Observer** (Boolean) sets the state |
| `SetLives` | **Lives** (Integer 0–65535) sets remaining lives |
| `SetModifier` | **Modifier** (String) takes `SpeedMultiplier`, `JumpMultiplier`, `GravityMultiplier`, `DamageMultiplier`, `DamageReceivedMultiplier`, `InputEnabled` or `Invulnerable`<br> **Value** takes Float 0–10 for multipliers or Boolean for the last two |
| `DamageBodyPart` | **Body part** (Integer index or String name) selects the part and **Damage** (Float greater than 0 and up to 10000) sets the amount |
| `ClearInventory`, `ExitVehicle`, `ForceRelease`, `RestoreBody` | The Player field alone selects whose inventory to clear, vehicle to exit, grasp to release or body to restore |

## Game rule values

| Rule | Value type | Accepted input | Purpose |
| --- | --- | --- | --- |
| `Pvp` | Boolean | `true` or `false` | Enables player-versus-player combat |
| `CanGrab`, `GrabOnlyUnconscious` | Boolean | `true` or `false` | Allows player grabbing or limits it to unconscious players |
| `AllowRespawn`, `AutoRestart` | Boolean | `true` or `false` | Allows respawning or automatic level restart |
| `RespawnTime` | Integer | 0–3600 seconds, such as `15` | Sets the respawn delay |
| `NumberOfLives` | Integer | 0–65535, with `0` for unlimited | Sets the life limit |
| `PlayerCollisions` | Boolean | `true` or `false` | Enables collisions between players |
| `AllowSwap`, `AllowScaleChanging`, `AllowObserver` | Boolean | `true` or `false` | Allows character swapping, scale changes or observer mode |
| `StartingWeapon`, `RespawnWeapon` | Text | Weapon names in `Slot1;Slot2;Slot3` format, `Default`, or `Random` with optional `[in=Name;Name]` or `[ex=Name;Name]` | Sets the join or respawn loadout |
| `StartingAmmo`, `RespawnAmmo` | Four Integers | `Pistol;Rifle;Heavy;Grenade` quantities, such as `12;15;2;0`, each clamped to 0–999999 | Sets ammo on joining or respawning |
| `RoundTime` | Integer | 0–3600 seconds, with `0` for no deadline | Sets the round time limit |
| `GlobalGravity` | Vector2 (two Floats) | Plain `X,Y`, each from -100 to 100 inclusive, such as `0,-15.5` | Sets horizontal and vertical world gravity |
| `WeaponPickupEnabled`, `FriendlyFire` | Boolean | `true` or `false` | Allows weapon pickups or damage between teammates |
| `DefaultScoring`, `DefaultWinConditions` | Boolean | `true` or `false` | Enables standard scoring or win checks |

## Game properties

**Target** uses the references below and **New value** takes the listed type for writable properties<br>Character means PlayerRef, NpcRef or a character EntityRef<br>Physical means PlayerRef, NpcRef or a physical EntityRef<br>Any accepts PlayerRef, NpcRef, EntityRef or PropRef<br>Writes require a supported target and map authority

| Property | Target | Type | What it reads or writes |
| --- | --- | --- | --- |
| `Health` | Character or EntityRef | Float | Current health, writable on supported living targets with a value greater than 0 and up to 10000 |
| `MaxHealth` | Character | Float | Maximum health |
| `IsAlive`, `IsConscious` | Character | Boolean | Whether the character is alive or conscious |
| `IsObserver` | PlayerRef | Boolean | Whether the player is observing |
| `Position`, `Rotation` | Any | Vector2, Float | World position or angle in degrees, writable on Physical targets with position components up to ±100000 or rotation up to ±36000 |
| `Velocity`, `AngularVelocity` | Physical | Vector2, Float | Linear or angular speed, writable up to ±10000 per value or component |
| `Mass`, `GravityScale` | Physical | Float | Rigidbody mass or gravity multiplier, writable from 0.001 to 10000 or -100 to 100 respectively |
| `Friction`, `Bounciness` | Physical | Float | Surface friction or bounce, writable from 0 to 1 |
| `PhysicsEnabled` | Physical | Boolean | Whether physics simulation is enabled, writable on supported bodies |
| `IsGrounded`, `IsInVehicle` | Character | Boolean | Whether the character is on the ground or in a vehicle |
| `CurrentVehicle` | Character | EntityRef | Current vehicle reference |
| `Team`, `Species` | Character | String | Team name or species name |
| `Name` | Any | String | Display name |
| `FacingDirection` | Character | Float | Horizontal facing direction |
| `AimPosition`, `AimDirection` | Character | Vector2 | World aim position or aim direction |
| `CurrentWeapon` | Character | String | Equipped weapon name |
| `MagazineAmmo` | Character | Integer | Rounds in the current magazine |
| `Inventory` | PlayerRef | Array | Weapon-slot names with `null` for empty slots |
| `Tags` | Any | Array | Assigned tag names |
| `IsGrabbed`, `IsCarried` | PlayerRef | Boolean | Whether someone is grabbing or carrying the player |
| `GrabbedBy` | PlayerRef | EntityRef | Entity grabbing the player |
| `Carrier` | PlayerRef | PlayerRef | Player carrying the target |
| `Kills`, `Deaths`, `Headshots`, `LivesRemaining` | PlayerRef | Integer | The corresponding stat or remaining lives |
| `SpeedMultiplier`, `JumpMultiplier`, `GravityMultiplier`, `DamageMultiplier`, `DamageReceivedMultiplier` | PlayerRef | Float | Player multipliers for movement, jumping, gravity, damage dealt and damage taken, writable from 0 to 10 |
| `InputEnabled`, `Invulnerable` | PlayerRef | Boolean | Player input or invulnerability state, writable |
| `Scale`, `Opacity` | Any | Float | Object scale or opacity, writable from 0.1 to 10 or 0 to 1 respectively |
| `Color` | Any | Color | Renderer tint, writable |
| `Visible` | Any | Boolean | Renderer visibility, writable |
| `CollisionEnabled` | Physical | Boolean | Collider state, writable |
| `Enabled` | Any | Boolean | Object activation, writable on supported EntityRef, NpcRef or PropRef targets |
| `ObjectType` | Any | String | Type name usable by queries and filters |
| `UID` | PropRef | String | Map prop UID |
| `MessageText` | PropRef | String | Message prop text, writable for supported Message props |
