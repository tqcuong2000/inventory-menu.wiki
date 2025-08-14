# Actions 

Actions are the way to tell your menu what will happen if you click on an item. There are multiple actions designed for different purposes. Choose the one that fits your need.

## 1. `Command` action

The Command Action offers ultimate flexibility by allowing you to run any command when an item is clicked. This versatility means you can achieve almost any functionality you need in one click.

| FIELD | TYPE | REQUIRED? | DESCRIPTION |
| :--- | :--- | :--- | :--- |
|type|`string`|**Yes**|The value must be set to "command".|
|command|`string` or `List [string]`|**Yes**|Command(s) to be executed.|
|silent|``boolean`|No|Should hide the command result? Defalt: `false`.|
|as_player|`boolean`|No|Execute command as an player, limited by their permission level. Default: `false`.|

### Examples

Run a single command: 
```JSON
"action":{"type": "command", "command":"execute as @a run effect give @s minecraft:glowing 20 0"}
```

Run multiple commands:
```JSON
"action":{"type": "command", "command":["say This is the first message", "say This is the second message"]}
```

Run command as player:
```JSON
"action":{"type": "command", "command":"Hello!", "as_player": true}
```

Run a command without showing the player command's result
```JSON
"action":{"type": "command", "command":"effect give %name% minecraft:night_vision 20 0", "silent": true}
```

## 2. `Teleport` action
Besides teleporting player around, it also comes with a dynamic XP cost based on range and location safety checking.

| FIELD | TYPE | REQUIRED? | DESCRIPTION |
| :--- | :--- | :--- | :--- |
|type|`string`|**Yes**|The value must be set to "teleport"|
|pos|`string`, `BlockPos` or `GlobalPos`|**Yes**|`String:` The name or UUID of a player to teleport to. `BlockPos`: A specific coordinate in the current dimension, formatted as an array of three integers [x, y, z]. `GlobalPos`: An object for teleporting between dimensions.|
|cost|`int` or `CostObject`|No| XP cost, can be a number or object. Default value: `0`|
|safe_check|`boolean`|No|Set this to `true` to prevent user teleport to dangerous location. Default value `false`|

### Structure for `CostObject`:

| FIELD | TYPE | REQUIRED? | DESCRIPTION |
| :--- | :--- | :--- | :--- |
|amount|`int` or [`int`,`int`]|**Yes**|The amount to be given. Can be a fixed integer or a [min, max] array for a dynamic amount.|
|saturation|`int`|No|Determines the rate of cost increase, the greater this value is, the slower increase rate.|
|is_point|`boolean`|No|Determines the unit for the XP cost. Set to `true` to use XP points instead of `levels`. Default: `false`.|

### Examples

Teleport to a coordinates:
```JSON
"action":{"type": "teleport", "pos": [100, 65, 100]}
```

Teleport to the nether

```JSON
"action":{"type": "teleport",
    "pos": {"pos": [50, 85, 30], "dimension": "minecraft:the_nether"}
}
```

Teleport to a player

```JSON
"action":{"type": "teleport", "pos": "InfinityI"}
```

Send teleport request to a player

```JSON
"action":{"type": "teleport", 
    "pos": {"name": "InfinityI", "direct_tp": false}
}
```

Teleport with fixed XP cost and safety checking:

```JSON
"action":{"type": "teleport", "pos": [100, 65, 100], "cost": 3, "safe_check": true
}
```

Teleport with cost increases by range:

```JSON
"action":{ "type": "teleport", "pos": [100, 65, 100],
    "cost":{"amount": [0, 10], "saturation": 1000}
}
```

* Use [this graph on Desmos](https://www.desmos.com/calculator/t92pngyud2) to help you visualize and choose a right saturation value.


### Placeholders for this action:
* `%xp_cost%`: Show the XP cost
* `%xp_cost_type%`: Show "level" or "points" depends on `is_point` field.
* `%target_pos%`: Destination in X Y Z.
* `%target_name%`: Name of player target (if present)

## 3. `Navigate` action
Not to be confused with the `teleport` action which moves the player, the `navigate` action allows you to move between different menus. This navigation is based on grouping system by using group name and index as a reference to direct the player to the next or previous menu in the sequence

| FIELD | TYPE | REQUIRED? | DESCRIPTION |
| :--- | :--- | :--- | :--- |
|type|`string`|**Yes**|The value must be set to "navigate"|
|action|`string`|**Yes**|Possible values: `"open"`,`"close"`,`"next"`,`"previous"`.
|menu|`string`|Yes/No|Only required if you set action to `"open"`. `id` of the menu to open.

### Examples:

Open a menu:

```JSON
"action": {"type": "navigate", "action": "open", "<namespace>:shop"}
```

Go to the next menu: 
```JSON
"action": {"type": "navigate", "action": "next"}
```

Go to the previous menu: 
```JSON
"action": {"type": "navigate", "action": "previous"}
```

## 4. `Message` action
This action sends a message to the player. The message is fully customizable by supporting placeholders.

| FIELD | TYPE | REQUIRED? | DESCRIPTION |
| :--- | :--- | :--- | :--- |
|type|`string`|**Yes**|The value must be set to "teleport"|
|message|`string` or `TextComponent`|**Yes**| The message you want to send, can use Minecraft text format to define.
|global|`boolean`|No|If set `true`, the message will show for everyone on the server. Default: `false`

### Examples:

Send a message:
```JSON
"action":{"type":"message", "message": "Welcome %name% to the server!"}
```

Send multiples messages:
```JSON
"action":{"type":"message", "message":[
    "§eYour hunter stats:", 
    "Killed zombies: %stat.killed.zombie%",
    "Killed skeletons: %stat.killed.skeleton%"
]}
```


