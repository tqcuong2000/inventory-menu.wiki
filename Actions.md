# Actions 

Actions define what happens when a player clicks an item in your menu. They are the final step in adding powerful, interactive functionality to your layouts.
Each action provides a different functionality, so choosing the correct one to fit your needs is crucial.For example, the 'teleport' action is designed specifically for teleportation and is the ideal choice for any teleport-related item.

This guide will walk you through the correct JSON structure needed to configure different types of actions.

## 1. `Command` action

The Command Action offers ultimate flexibility by allowing you to run any command when an item is clicked. This versatility means you can achieve almost any functionality you need in one click.

For executing many commands at once, I suggest to define them within a `.mcfunction` file. The table below provides the details on how to configure this action:

| FIELD | TYPE | REQUIRED? | DESCRIPTION |
| :--- | :--- | :--- | :--- |
|type|`"command"`|**Yes**|The value must be set to "command"|
|commands|`String` or `List [String]`|**Yes**|Command to be executed|

## 2. `Teleport` action
You can use the `command` action for basic teleportation, but the dedicated `teleport` action is recommended as it provides advanced features, including dynamic XP costs and location danger checking.

| FIELD | TYPE | REQUIRED? | DESCRIPTION |
| :--- | :--- | :--- | :--- |
|type|`"teleport"`|**Yes**|The value must be set to "teleport"|
|target|`String`, `BlockPos` or `GlobalPos`|**Yes**| Can be player `name` or `uuid`, set of [`x`, `y`, `z`] or {`"pos"`:[`x`, `y`, `z`], `"dimension"`: `dimentionId`}|
|cost|`Int` or [`int`, `int`]|No| Experience cost for teleportation. Set [`min`, `max`] for dynamic XP cost based on distance.
|saturation|`int`|No|Determines the rate of cost increase, the larger this value is, the slower increase rate.
|isPoint|`boolean`|No|If set `true`, the XP cost will be in point. Default value: `false` 
|safecheck|`boolean`|No|Set this to `true` to prevent user teleport to dangerous location. Default value `false`|

**Important Note:** 
* The `dimensionId` represent an dimension. Possible values are `minecraft:overword`, `minecraft:the_nether` and `minecraft:the_end`.
* The distance related xp cost is calculated following this formula: `min` + (`max` - `min`) * [`distance` / (`distance` + `saturation`)] 

### Placeholders for this action:
* `%xp_cost%`: Show the xp cost
* `%xp_cost_type%`: Show "level" or "points" depends on action.
* `%targetpos%`: Destination in X Y Z.
* `%targetname%`: Name of target player (if present).

## 3. `Navigate` action
Not to be confused with the `teleport` action which moves the player, the `navigate` action allows you to move between different menus. This navigation is based on a grouping system.
The grouping system is defined within each menu's JSON file:
1. The `group` field: To make a menu part of a group, you must add the `group` field to it. This field should be a JSON object.
2. The `name` property: Inside the `group` object, you must specify a `name`. Menus that share the same group name are considered to be in the same group.
3. The `index` property: Also inside the `group` object, an 'index' property determines the menu's order within that group (e.g., 0, 1, 2...).
The 'navigate' action then uses this group name and index as a reference to direct the player to the next, previous menu in the sequence

| FIELD | TYPE | REQUIRED? | DESCRIPTION |
| :--- | :--- | :--- | :--- |
|type|`"navigate"`|**Yes**|The value must be set to "navigate"|
|action|`String`|**Yes**|Values: `"open"`,`"close"`,`"next"`,`"previous"`.
|menu|`String`|Yes/No|Required if you set action to `"open"`, the `ID` of the menu you want to open.

## 4. `Message` action
This action sends a message to the player. The message is fully customizable and supports placeholders.

| FIELD | TYPE | REQUIRED? | DESCRIPTION |
| :--- | :--- | :--- | :--- |
|type|`"message"`|**Yes**|The value must be set to "teleport"|
|message|`String` or `TextComponent`|**Yes**| The message you want to send, can use Minecraft text format to define.
|global|`boolean`|If set `true`, the message will show for everyone on the server. Default value `false`
