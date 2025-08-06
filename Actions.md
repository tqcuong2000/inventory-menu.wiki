# Actions 

Actions define what happens when a player clicks an item in your menu. They are the final step in adding powerful, interactive functionality to your layouts.
Each action provides a different functionality, so choosing the correct one to fit your needs is crucial.For example, the 'teleport' action is designed specifically for teleportation and is the ideal choice for any teleport-related item.

This guide will walk you through the correct JSON structure needed to configure different types of actions.

### 1. Command Action

The Command Action offers ultimate flexibility by allowing you to run any command when an item is clicked. This versatility means you can achieve almost any functionality you need in one click.

For executing many commands at once, I suggest to define them within a `.mcfunction` file. The table below provides the details on how to configure this action:

| Field | Type | Required? | Description |
| :--- | :--- | :--- | :--- |
|type|`"command"`|**Yes**|The value must be set to "command"|
|commands|`String` or `List [String]`|**Yes**|Command to be executed|
