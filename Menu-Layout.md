# Structure for MenuLayout

This guide explains the correct JSON file structure required for a a menu. Following this structure is essential for your menu to load correctly.

Your JSON file must be a single object `{}` containing the fields described below.

---

## Menu Structure

These are the top-level fields in your JSON object.

| Field | Type | Required? | Description |
| :--- | :--- | :--- | :--- |
| name | `TextComponent` | No | The title displayed at the top of the menu. Defaults to an empty title if not set.|
| rows | `int` | No | The number of rows in the menu. Must be between 1 and 6. Defaults to 3.|
| group | {`"name"`:`string`, `"index"`:`int`} | No | Use for grouping this menu with others.|
| items | `ItemsList` | **Yes** | A list where each object defines an item to be displayed in the menu.|
| predicate | [`predicate_object`](https://github.com/tqcuong2000/inventory-menu/wiki/Predicates) | No | ID of the predicate; if present, it will determine if a player is able to open the menu.

Example:
```JSON
{
  "name" : "§6§lShop menu",
  "rows" : 5, 
  "group": {
      "name" : "gold_shop",
      "index": 1}
  "items": [
      {"type": "item", "slot": [1, 1], "item":{"id": "minecraft:gold_ingot"}}
  ]
}

```

## Items list
Contains a list of items that appears in your menu, following a format like this: [{`_item1_`},{`__item2__`}]

There are currently 3 item types, each type has its own function depending on your purpose. More types will be added in the future.The types are `item`, `navigate` and `advancement`.

Each item in the items list should have the following structure. The exact fields depend on the which type item you choose: 

### 1. For type `item`: 
This type lets you fully define your item such as custom name, lore, and more.

| Field | Type | Required? | Description |
| :--- | :--- | :--- | :--- |
|type|`string`|**Yes**|Must be set to `"item"`|
|slot|[`int`, `int`]|**Yes**| The position of the item in the menu, for example `"slot":[1,5]` will make the item appear on **row** 1, **column** 5 of the menu 
|item|`ItemStack`|**Yes**|Represent the item, following Minecraft Items Format.|
|action|[`Action`](https://github.com/tqcuong2000/inventory-menu/wiki/Actions)|No|An action to be performed when the item is clicked.|
|predicate|[`predicate_object`](https://github.com/tqcuong2000/inventory-menu/wiki/Predicates)|No|"Predicate ; if present, it will determine if a player is able to use the item."

Example
```JSON
{
  "type": "item",
  "slot": [1, 9]
  "item": {"id":"minecraft:diamond"}
}
```

### 2. For type `navigate`:
This type is designed to be a navigator and simplifies your work by providing some built-in items to navigate through menus. It allows you to create items that open other menus, close the current one, or navigate between pages in a menu group.

| Field | Type | Required? | Description |
| :--- | :--- | :--- | :--- |
|type|`string`|**Yes**|Must be set to `"navigate"`
|slot|[`int`, `int`]|**Yes**|Position of item.
|action|`"close"`,`"open"`, `next`,`"previous"`|**Yes**|The navigate action, this will redicret you to another menu or close the current one.
|menu|`Identifier`|**Yes/No**|Id of the menu that will be opened. Only required if action value is `"open"`

Example:
```JSON
{
  "type"   : "navigate",
  "slot"   : [1, 9],
  "action" : "open",
  "menu"   : "<namespace>:warp_menu"
}
```

### 3. For type `advancement`:
As the name suggests, it shows your advancement progress. This can be default Minecraft advancements or ones you've added with a datapack. The item that appears in the menu depends on the advancement's display item.

| Field | Type | Required? | Description |
| :--- | :--- | :--- | :--- |
|type|`string`|**Yes**|Must be set to `"advancement"`
|slot|[`int`, `int`]|**Yes**|Position of item.
|id|`Identifier`|**Yes**|Your advancement id, for example: `"mineraft:story/mine_diamond"`, `"mypack:feed_a_parrot"`|
|show_description|`boolean`|No|Should display description? Default: `true`|
|show_complete|`boolean`|No|Should display complete status? Default: `true`| 

Example:
```JSON
{
  "type": "advancement",
  "slot": [1, 9]
  "id"  : "minecraft:story/mine_diamond",
  "show_description" : true,
  "show_complete"    : true
}
```

## Important Note
* The first index of `slot` field (row index) can't be larger than the `rows` field of the menu. Obviously, the item's slot can't be larger than the size of menu itself.
* These field `TextComponent` and `ItemStack` is default Minecraft JSON format, meaning you can use datapack generator on [Misode Datapack Generator](https://misode.github.io/) to design them.


