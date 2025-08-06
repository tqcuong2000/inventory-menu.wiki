# Structure for MenuLayout

This guide explains the correct JSON file structure required for a a menu. Following this structure is essential for your menu to load correctly.

Your JSON file must be a single object `{}` containing the fields described below.

---

## Menu Structure

These are the top-level fields in your JSON object.

| Field | Type | Required? | Description |
| :--- | :--- | :--- | :--- |
| id | `String` | **Yes** | A unique identifier for your menu. If two menus share the same id, only one will be loaded|
| name | `Text Component` | No | The title displayed at the top of the menu. Defaults to an empty title if not set.|
| rows | `1-6` | No | The number of rows in the menu. Must be between 1 and 6. Defaults to 3.|
| group | [`name`, `index`] | No | Use for grouping this menu with others.|
| items | `Item List` | **Yes** | A list where each object defines an item to be displayed in the menu.|

## Item list
Contains a list of items that appears in your menu, following a format like this: [{`_item1_`},{`__item2__`}]

There are currently 3 item types, each type has its own function depending on your purpose. More types will be added in the future.The types are `item`, `navigate` and `advancement`.

Each item in the items list should have the following structure. The exact fields depend on the which type item you choose: 

### 1. For type `item`: 
This type lets you fully define your item such as custom name, lore, and more.
| Field | Type | Required? | Description |
| :--- | :--- | :--- | :--- |
|slot|[`row`, `column`]|**Yes**| The position of the item in the menu, for example `"slot":[1,5]` will make the item appear on row 1, column 5 of the menu.
|type|`"item"`|**Yes**|Type of menu item, value is `"item"`|
|item|`ItemStack`|**Yes**|Represent the item, following Minecraft Item Format.|
|action|`Action`|No|An action to be performed when the item is clicked.|

### 2. For type `navigate`
This type is designed to be a navigator and simplifies your work by providing some built-in items to navigate through menus. It allows you to create items that open other menus, close the current one, or navigate between pages in a menu group.

| Field | Type | Required? | Description |
| :--- | :--- | :--- | :--- |
|slot|[`row`, `column`]|**Yes**|Position of item.
|type|`"navigate"'|**yes**|Type of menu item, value is `"navigate"`
|navigate|`Navigate Action`|**Yes**|The navigate action see this.|
## Basic Example

```json
{
  "id": "example_menu",
  "name": "§3§lExample",
  "group": ["example_group", 1]
  "rows": 5,
  "items": [
    {"slot":[5, 5], "type": "navigate", "navigate": "close"}
  ]
}
```

