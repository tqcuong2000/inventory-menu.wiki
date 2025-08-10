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

### **Important Note:** 
* The `GlobalPos` object can be use to archive dimensional travel, it contains two fields: `pos` and `dimension`. Possible values for `dimension` are `minecraft:overword`, `minecraft:the_nether` and `minecraft:the_end`.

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

## 4. `Message` action
This action sends a message to the player. The message is fully customizable by supporting placeholders.

| FIELD | TYPE | REQUIRED? | DESCRIPTION |
| :--- | :--- | :--- | :--- |
|type|`string`|**Yes**|The value must be set to "teleport"|
|message|`string` or `TextComponent`|**Yes**| The message you want to send, can use Minecraft text format to define.
|global|`boolean`|No|If set `true`, the message will show for everyone on the server. Default: `false`
