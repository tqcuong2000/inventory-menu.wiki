# Predicates

Predicates are JSON structures found in `predicate` folder within the datapack. They are invoked with various means to check conditions within the world. They return a pass or fail result to the invoker, who acts differently based on this result. The return value of a predicate will determine if a player is allowed to do a certain action or open a menu. You can learn more about predicate on [The Minecraft Wiki](https://minecraft.wiki/w/Predicate) or easily generate one using [this incredible tool](https://misode.github.io/predicate/) from Misode!

## Predicate object structure:
| Field | Type | Required? | Description |
| :--- | :--- | :--- | :--- |
|id|`Identifier`|YES|ID of predicate (e.g. "minecraft:is_flying", "my_datapack:holding_item", ...)
|on_true|`Action`|NO|Action to execute when predicate returns true|
|on_false|`Action`|NO|Action to execute when predicate returns false|

Example:
```JSON
{
    "id"      : "mypack:is_enough_point",
    "on_true" : {"type": "command", "command": "function mypack:do_something"},
    "on_false": {"type":"message",  "message": "You can't open this menu because...."}
}
```
