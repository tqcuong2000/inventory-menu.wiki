# Structure for MenuLayout

This guide explains the correct JSON file structure required for a a menu. Following this structure is essential for your menu to load correctly.

Your JSON file must be a single object `{}` containing the fields described below.

---

## Menu Structure

These are the top-level fields in your JSON object.

| Field | Type | Required? | Description |
| :--- | :--- | :--- | :--- |
| id | `String` | **Yes** | A unique identifier for your menu. If two menus share the same id, only one will be loaded|
| name | `TextComponent` | No | The title displayed at the top of the menu. Defaults to an empty title if not set.|
| rows | `Int[1-6]` | No | The number of rows in the menu. Must be between 1 and 6. Defaults to 3.|
| group | {`"name"`:`String`, `"index"`:`int`} | No | Use for grouping this menu with others.|
| items | `ItemsList` | **Yes** | A list where each object defines an item to be displayed in the menu.|

## Items list
Contains a list of items that appears in your menu, following a format like this: [{`_item1_`},{`__item2__`}]

There are currently 3 item types, each type has its own function depending on your purpose. More types will be added in the future.The types are `item`, `navigate` and `advancement`.

Each item in the items list should have the following structure. The exact fields depend on the which type item you choose: 

### 1. For type `item`: 
This type lets you fully define your item such as custom name, lore, and more.
| Field | Type | Required? | Description |
| :--- | :--- | :--- | :--- |
|slot|[`int`, `int`]|**Yes**| The position of the item in the menu, for example `"slot":[1,5]` will make the item appear on **row** 1, **column** 5 of the menu.
|type|`"item"`|**Yes**|Must be set to `"item"`|
|item|`ItemStack`|**Yes**|Represent the item, following Minecraft Items Format.|
|action|`Action`|No|An action to be performed when the item is clicked.|

### 2. For type `navigate`:
This type is designed to be a navigator and simplifies your work by providing some built-in items to navigate through menus. It allows you to create items that open other menus, close the current one, or navigate between pages in a menu group.

| Field | Type | Required? | Description |
| :--- | :--- | :--- | :--- |
|slot|[`int`, `int`]|**Yes**|Position of item.
|type|`"navigate"'|**Yes**|Must be set to `"navigate"`
|action|`"close"`,`"open_menu"`, `next_page`,`"previous_page"`|**Yes**|The navigate action, this will redicret you to another menu or close the current one.
|menu|`String`|**Yes/No**|Id of the menu that will be opened. Only required if action value is `"open_menu"`

### 3. For type `advancement`:
As the name suggests, it shows your advancement progress. This can be default Minecraft advancements or ones you've added with a datapack. The item that appears in the menu depends on the advancement's display item.

| Field | Type | Required? | Description |
| :--- | :--- | :--- | :--- |
|slot|[`int`, `int`]|**Yes**|Position of item.
|type|`"advancement"`|**Yes**|Must be set to `"advancement"`
|advancementId|`Identifier`|**Yes**|Your advancement id, for example: `"mineraft:story/mine_diamond"`, `"mypack:feed_a_parrot"`

## Some Important Note
* The first index of `slot` field (row index) can't be larger than the `rows` field of the menu. Obviously, the item's slot can't be larger than the size of menu itself.
* These field `TextComponent` and `ItemStack` is default Minecraft JSON format, meaning you can use datapack generator on [Misode Datapack Generator](https://misode.github.io/) to design them.


## Basic Example

Menu with a close button, a paper on click that sends a message "Hello!", and a Diamond advancement.

```json
{
  "id": "example_menu",
  "name": "§3§lExample",
  "group": {"name": "example_group", "index": 1},
  "rows": 5,
  "items": [
    {"slot":[5, 5], "type": "navigate", "action":"close"},
    {"slot":[2, 4], "type": "item", "item":{"id":"minecraft:paper","components":{"custom_name":"§aSay hello!"}},
      "action":{
         "type":"sendmessage",
         "message": "Hello!"}},
    {"slot":[2,6], "type":"advancement", "advancementId":"minecraft:story/mine_diamond"}
  ]
}
```

