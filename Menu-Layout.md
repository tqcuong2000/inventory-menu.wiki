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

### 1. `Standard` item: 

The Standard item type gives you complete control over every aspect of the item displayed in your menu. It uses the standard vanilla Minecraft ItemStack JSON format, meaning anything you can create with a /give command, you can create here.

This allows for deep customization, including but not limited to:

*    Custom Name & Lore: Define unique names and multi-line descriptions using the full range of JSON text components (colors, bold, italics, etc.).

*    Custom Models & Textures: Assign a `ItemModel` component to your item, allowing it to have a completely unique appearance when used with a resource pack.

*    Enchantment glint: Add enchantment glint to your item.

*    And much more: Control the item count, set damage/durability, add item flags, and anything else the ItemStack format supports.

While this type requires more configuration than specialized items, it offers limitless possibilities for creating truly unique menu elements.

| Field | Type | Required? | Description |
| :--- | :--- | :--- | :--- |
|type|`string`|**Yes**|Must be set to `"item"`|
|slot|[`int`, `int`]|**Yes**| The position of the item in the menu, for example `"slot":[1,5]` will make the item appear on **row** 1, **column** 5 of the menu |
|item|`ItemStack`|**Yes**|Represent the item, following Minecraft Items Format.|
|action|[`Action`](https://github.com/tqcuong2000/inventory-menu/wiki/Actions)  or List[`Action`]|No|Actions to be performed when the item is clicked.|
|predicate|[`predicate_object`](https://github.com/tqcuong2000/inventory-menu/wiki/Predicates)|No|"Predicate ; if present, it will determine if a player is able to use the item."

Example
```JSON
{
  "type": "item",
  "slot": [1, 9],
  "item": {"id":"minecraft:diamond"}
}
```

### 2. `Navigator` item:
The Navigator is a specialized item type designed to simplify menu navigation. It provides pre-configured buttons for common tasks, such as:

*    Opening other menus

*    Closing the current menu

*    Navigating to the 'next' or 'previous' page within a menu group

**Convenience vs. Customization**

You can achieve the same results by creating a standard item and adding a 'navigate' action to it manually. The difference is a trade-off:

*    The Manual Method ('navigate' action): Offers full control over the item's appearance (name, lore, model), but requires more configuration.

*    The Navigator Item Type: Is much faster and easier to set up for common navigation tasks, but offers fewer customization options.

Choose the method that best fits your needs. If you just need a simple "next page" button, the Navigator type is an excellent choice. If you need a uniquely designed button, use the manual method.

| Field | Type | Required? | Description |
| :--- | :--- | :--- | :--- |
|type|`string`|**Yes**|Must be set to `"navigate"`
|slot|[`int`, `int`]|**Yes**|Position of item.
|action|`string`|**Yes**|The navigate action, this will redirect you to another menu or close the current one. Possible values" `next`, `previous`, `open`, `close`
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

### 3. `Advancement` item:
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
  "slot": [1, 9],
  "id"  : "minecraft:story/mine_diamond",
  "show_description" : true,
  "show_complete"    : true
}
```

### 4. `Defined` item

In some cases, you may want to reuse the same item across multiple menus. With defined items, you can pre-define an item once and reference it in different menus. The best part is that any changes you make to the item will automatically apply everywhere it’s used.

Follow these step to create your item:

1. Create a folder name `menu-item` in your datapack namespace.
2. In the `menu-item` folder, create a json file. The file name will determine its id.
3. Write your item in this json file.

The structure is similar to a regular menu item, but without the `slot` and `predicate` fields.

Example for `my-item.json`
```JSON
{
  "type": "item",
  "item": {
     "id"         : "minecraft:emerald",
     "components" : {
       "custom_name": "My item",
       "lore"       : ["This is my item"]}},
  "action": {
    "type": "message",
    "message": "Hello %name%!"
}}
```

Use a defined item in your menu:

```JSON
{
  "type": "defined",
  "slot": [1, 1],
  "item_id": "<namespace>:my-item"
}
```

## Important Notes

*    `slot` value validation: The value of an item's slot cannot be greater than the total number of available slots in the menu. Remember that each row has 9 columns.

     *   Example: In a menu with rows: 3 (which has 3 rows and 9 columns), the maximum allowed value for slot is [3, 9].

*    Using Vanilla JSON Formats: Fields that accept a `TextComponent` (like `custom_name` and `lore`) or an ItemStack use the standard vanilla Minecraft JSON format.

     *   This means you can use external tools like the [Misode Datapack Generator](https://misode.github.io/) to create the complex JSON for these fields, and then simply paste the result into your menu file.

