# Quick guide
Welcome to the Inventory Menu Wiki! This quick guide will walk you through setting up your first menu and explain the basic features of the mod.

## ⚙️ Datapack Installation

If you’re not familiar with creating datapacks, check out [**this tutorial**](https://minecraft.wiki/w/Tutorial:Creating_a_data_pack) to learn how to set one up.

## ✏️ Create your first menu

All menus are defined in **.json** files. To edit these files effectively, It's recommended using a proper code editor. While a basic text editor like Notepad will work, using one with syntax highlighting will help you avoid common errors.

Your menu files must be placed inside a folder named 'menu', which is located within your datapack's namespace directory.
```
your_datapack/
└── data/
    └── your_namespace/
        ├── advancement/
        ├── function/
        └── menu/      <-- Your .json menu files go here
```
To create your first menu file, follow these steps:

1. Navigate to your datapack's namespace folder (e.g., `your_namespace`). This is the same level where you would find the `function` folders.

2. Create the `menu` folder inside your namespace folder if it doesn't already exist.

3. Create your file inside the new menu folder. For this guide, let's create a new file and name it `my_menu.json`.

4. In the `my_menu.json` file, paste the JSON below into it then save and run `/reload` command if you're in Minecraft.
 
```JSON
{"name": "My menu", "items": [{"type": "item", "slot": [1,1], "item": {"id": "minecraft:diamond"}}]}
```

5. In Minecraft, type `/menu `, you should see the suggestion of `<namespace>:my_menu` 

> After changing the content of a file, don’t forget to **save it** and to run the `/reload` command so the server can update your changes.

## 📃 JSON Structure

As shown in the example above, the entire menu is defined within a single JSON object (using { and }). Besides the name and items fields, there are several other fields you can use for more customization. [This table](https://github.com/tqcuong2000/inventory-menu/wiki/Menu-Layout#menu-structure) lists all available fields and their purpose.

Fields that accept a TextComponent (like custom_name and lore) or an ItemStack use the standard vanilla Minecraft JSON format. Here's an example for creating a menu with an item that has custom name and lore:

```JSON
{
  "name": "My menu",
  "items": [
    {
      "type": "item",
      "slot": [1, 1],
      "item": {
        "id": "minecraft:diamond",
        "components": {
          "custom_name": "§bA special diamond",
          "lore": ["&7Shiny!"]}}}]
}
```

> In older versions of Minecraft, some examples **might not work**. To fix this, simply add the `/"` character at the beginning and end of any string in the custom name and lore fields.

Beside custom name and lore, you can also set custom model, enchant glint, item count, ... Everything that a Minecraft item supports!
To add more than one item, simply place another item object inside the square brackets [ ], separating each object with a comma (,).
 
```JSON
{
  "name": "My menu",
  "items": [{
    "type": "item",
    "slot": [1, 1],
    "item": {"id": "minecraft:diamond", "components": {"custom_name":"§bA special diamond"}}
  },
  {
    "type": "item",
    "slot": [1, 2],
    "item": {"id": "minecraft:emerald", "components": {"custom_name":"§bVillager's fortune"}}
  },
  {
    "type": "item",
    "slot": [1, 3],
    "item": {"id": "minecraft:gold_ingot", "components": {"custom_name":"§6Pure gold"}}
  }]
}
```

## 📖 Open a Menu

Each menu has a **unique ID** determined by the name of the file that defines it.
For example: `minecraft:shop`, `server:rules/show`, and so on.
Inventory Menu provides several ways for players to open a menu.

### 1. Menu Command

The fastest way to open a menu is by using the /menu command.
For example, to open the `minecraft:shop menu`, use the following command:
```mcfunction
/menu minecraft:shop
```

### 2. Item interaction

Right-click an item that contains custom data with the menu key.
Example command to give yourself an item that opens a specific menu:
```mcfunction
/give @s minecraft:book[minecraft:custom_data={menu:"<namespace>:<menu_id>"}]
```

### 3. Entity Interaction
Right-click an entity tagged with a menu identifier.
Example command to summon an entity that opens a specific menu when clicked:
```
/summon minecraft:villager ~ ~ ~ {Tags:["menu-<namespace>:<menu_id>"]}
```
Because the `/tag` command doesn’t accept special characters, use the following command instead to add a menu tag to an existing entity:
```mcfunction
/data merge entity @e[type=villager,limit=1,sort=nearest] {Tags:["menu-minecraft:shop"]}
```


## 📃 Placeholders and display text on context

In many scenarios, you'll want to display dynamic information on your menu items—such as a player's name or the server's player count—rather than fixed text. The placeholder system is the tool for this job.

A placeholder is a special piece of text wrapped in percent signs (e.g., %name%) that the mod automatically replaces with up-to-date information when a player views the menu.

Here's how to use them in your menu:

```JSON
{
  "name": "My menu - %version%", 
  "items": [
    {
      "type": "item", 
      "slot": [1,1], 
      "item": {
          "id": "minecraft:diamond", 
          "components": {
              "custom_name":"§b%name%'s diamond count", 
              "lore"       :["§7Diamonds picked up: §b%stat.picked_up.diamond%"]}}
    }
  ]
}
```

There're many placeholders. Learn more about them [here](https://github.com/tqcuong2000/inventory-menu/wiki/Placeholders)

## ⚙️ The Action System

Actions are what bring your menus to life. They define what happens when a player clicks on an item. There are several action types available, each serving a different purpose—from sending a message to teleporting a player.

This guide will focus on what is arguably the most versatile of these: the Command action. Learn detail about other actions [here](https://github.com/tqcuong2000/inventory-menu/wiki/Actions)

The Command action runs a single command, or a list of commands, when a player clicks the item containing it. Below, you'll find the details on how to add this action to your menu.

```JSON
{
  "name": "My menu - %version%",
  "items": [
    {
      "type": "item",
      "slot": [1, 1],
      "item": {
        "id": "minecraft:diamond",
        "components": {
          "custom_name": "§b%name%'s diamond count",
          "lore": ["§7Diamond picked: §b%stat.picked_up.diamond%"]
        }
      },
      "action": {
        "type": "command",
        "command": "say %name% has picked up a grand total of %stat.picked_up.diamond% diamonds!"
      }
    },
    {
      "type": "item",
      "slot": [1, 2],
      "item": {
        "id": "minecraft:emerald",
        "components": {
          "custom_name": "§aGive effect",
          "lore": ["§7Nigh vision: §a30s", "§7Glowing: §a15s"]
        }
      },
      "action": {
        "type": "command",
        "command": [
          "effect give %name% night_vision 30 0",
          "effect give %name% glowing 15 0"
        ]
      }
    }
  ]
}
```

The command field is flexible and can be defined in two ways, depending on your needs:
For a single command: Provide a single string containing the command.

```JSON
"action":{
    "type"   :"command",
    "command": "say %name% has picked up a grand total of %stat.picked_up.diamond% diamonds!"
}

```

For multiple commands: Provide a list (or array) of strings. The commands will be executed in the order they are listed.

```JSON
"action":{
    "type"   : "command",
    "command": [
        "effect give %name% night_vision 30 0",
        "effect give %name% glowing 15 0"
    ]
}
```

## 📝 Predicates

Predicates are JSON structures found in `predicate` folder within the datapack. They are invoked with various means to check conditions within the world. They return a pass or fail result to the invoker, who acts differently based on this result. The return value of a predicate will determine if a player is allowed to do a certain action or open a menu. You can learn more about predicate on [The Minecraft Wiki](https://minecraft.wiki/w/Predicate) or easily generate one using [this incredible tool](https://misode.github.io/predicate/) from Misode!

In predicate folder inside `minecraft` namespace create a predicate and name it `hold_diamond.json`, then paste this JSON data below into it: 
```JSON
{
  "condition": "minecraft:entity_properties",
  "entity"   : "this",
  "predicate": {
      "equipment": {
          "mainhand": {
          "items"   : "minecraft:diamond"}}}
}
```
This predicate will check if the player is holding a diamond. And then, to use this in your menu, you just need to put it in the root of the menu or on an item in the items list:
```JSON
{
  "name"     : "My menu - %version%",
  "predicate": {"id": "minecraft:hold_diamond"},
  "items"    : [{
      "type"     : "item",
      "slot"     : [1,1],
      "predicate": {"id": "minecraft:hold_diamond"},
      "item"     : {
          "id"        : "minecraft:diamond",
          "components": {
              "custom_name":"§b%name%'s diamond count",
              "lore"       :["§7Diamond picked: §b%stat.picked_up.diamond%"]}},
      "action": {
          "type"   : "command",
          "command": "say %name% has picked up a grand total of %stat.picked_up.diamond% diamonds!"}}]
}
```
Only a player that is holding a diamond is able to open this menu, or use the diamond item in the menu. Of course, this is a simple predicate example, you can create a much more powerful conditional checking with predicate.

## ➕ Grouping menus
To enable navigation between a set of related menus (for example, different pages in a shop), you can assign them to a group. This allows you to use the 'navigate' action to easily scroll between them.
This is done by adding a group object to your menu's JSON file. This object requires two fields:

* name (String): A shared name that identifies the group. Menus with the same group name are considered part of the same collection.

* index (Integer): The position of this specific menu within the group, starting from 0. This determines the order for "next" and "previous" navigation.

In the `menu` folder, create another menu and name it "page2.json". then copy this JSON and paste into it:
```JSON
{
  "name" : "Page 2",
  "group": {"name": "my_menu", "index": 2},
  "items": [{
      "type": "navigate", "slot": [3,1] , "action": "previous"}]
}
```

In the `my_menu.json` add a `group` field and an `item` like this:

```JSON
{
  "group": {"name": "my_menu", "index": 1},
  "items": [{
      "type": "navigate", "slot": [3,9] , "action": "next"}]
}
```
Click on an arrow to navigate to the correct menu.

And that's it! You now know the basics of creating menus, adding items, and making them interactive with actions. The best way to learn is by experimenting, so go ahead and try creating your own custom menu. Happy building!



