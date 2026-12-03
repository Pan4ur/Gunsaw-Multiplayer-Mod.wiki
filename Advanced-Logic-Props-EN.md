# Advanced Logic Props

Ever wanted to create your own game mode or a cool story-driven level? With Advanced Logic, it’s no problem (provided, of course, that you figure out how it works).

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
- Shared cooldown
- Team restriction
- Boolean access condition
- Enabled state

Its On Interact output starts the program, and `$player` identifies the interacting player.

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

## HUD and presentation

| Prop | What it does and when to use it |
|---|---|
| HUD | Creates, updates, shows, hides or destroys custom interface elements. Useful for scores, objectives, timers and status indicators |
| HUD Event | Detects HUD button presses. Useful for custom menus and interface-based actions |
| Camera | Changes camera position, zoom, followed entity or shake. Useful for cutscenes and drawing attention to important events |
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

HUD buttons are interactive through the pause menu.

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