# Quick guide
You know those chest menus on big servers like Hypixel? Most of them are plugins. But Inventory Menu lets you, especially datapack makers, create your own in-game chest menus. The best thing about Inventory Menu is it's fully compatible with the vanilla datapack style. That means all the stuff you already know—text components, items, predicates, etc.—it all just works. If you've worked with datapacks before, using this mod will be really easy.

Inventory Menu provides a powerful framework, but its real magic comes from you! To get started, you'll need to create your own menu files and place them inside a datapack. This quick guide will walk you through the essential features this mod offers. By the end, you'll have a solid understanding of the core concepts and be ready to build your first menus.

## What is a datapack? How do I setup one?

If you already have installed a datapack in your world, you can skip this part.

A datapack is a vanilla Minecraft feature that lets you customize the game by creating new advancements, commands, item modifiers, and more. Inventory Menu simply adds one more powerful tool to that list: custom menus.

Just like other datapack features, you'll define everything in JSON files. The process is like building with LEGO bricks: you just need to learn what each piece does, and then you can snap them together to create something amazing!

Follow these steps to install the datapack:

1. Download [this datapack](https://github.com/tqcuong2000/inventory-menu/blob/master/inventory-menu.zip).

2. Unzip the downloaded file. You should now have a folder.

3. Place this unzipped folder into the datapacks folder, which is located inside your Minecraft world's save directory.

4. If you are in the game, run the command `/datapack list` to find its name and `/datapack enable` to activate the datapack.

### Notes:
* If you're not sure how to find your world's save folder, this [video](https://www.youtube.com/watch?v=5tlgOxnYkTE) provides a clear, step-by-step guide

* If you're the server owner or administrator, world save usually named `world` in the server directory.

## Create your first menu

All menus are defined in .json files. To edit these files effectively, I recommend using a proper code editor. While a basic text editor like Notepad will work, using one with syntax highlighting will help you avoid common errors.

Your menu files must be placed inside a folder named menu, which is located within your datapack's namespace directory. To understand the structure, here is a visual example:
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


* This menu will be the example through this quick guide. 

*  After changing the content of a file, don’t forget to save it and to run the /reload command so the server can update your changes.

## The layout of menu

As shown in the example above, the entire menu is defined within a single JSON object (using { and }). Besides the name and items fields, there are several other fields you can use for more customization. [This table](https://github.com/tqcuong2000/inventory-menu/wiki/Menu-Layout#menu-structure) lists all available fields and their purpose.

You know that you can name an item or lore whatever you want? Here's how to do it:
```JSON
{"name": "My menu", "items": [
  {
    "type": "item", 
    "slot": [1,1], 
    "item": {"id": "minecraft:diamond", "components": {"custom_name":"§bA special diamond", "lore":["&7Shiny!"]}}
  }
 ]
}
```

Beside custom name and lore, you can also set custom model, enchant glint, ... Everything that a Minecraft item supports!

The items field is a JSON array, which means it is a list that can hold multiple item objects. To add more than one item, simply place another item object inside the square brackets [ ], separating each object with a comma (,).
 
```JSON
"items": [
  {
    "type": "item"
    "slot": [1, 1],
    "item": {"id": "minecraft:diamond", "components": {"custom_name":"\"§bA special diamond\"", "lore":["\"&7Shiny!\""]}}
  },
  {
    "type": "item"
    "slot": [1, 2],
    "item": "minecraft:emerald", "components": {"custom_name":"\"§bVillager's fortune\""}
  },
  {
    "type": "item"
    "slot": [1, 3],
    "item": "minecraft:paper"
  }
]
```

## Display dynamic information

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
              "custom_name":"\"§b%name%'s diamond count\"", 
              "lore"       :["\"§7Diamonds picked up: §b%stat.picked_up.diamond%\""]}}
    }
  ]
}
```

There're many placeholders. Learn more about them [here](https://github.com/tqcuong2000/inventory-menu/wiki/Placeholders)

### The Action System

Actions are what bring your menus to life. They define what happens when a player clicks on an item. There are several action types available, each serving a different purpose—from sending a message to teleporting a player.

This guide will focus on what is arguably the most versatile of these: the Command action. Learn detail about other actions [here](https://github.com/tqcuong2000/inventory-menu/wiki/Actions)

The Command action runs a single command, or a list of commands, when a player clicks the item containing it. Below, you'll find the details on how to add this action to your menu.

```JSON
{
  "name" : "My menu - %version%",
  "items": [
    {
      "type": "item",
      "slot": [1,1],
      "item": {
          "id": "minecraft:diamond",
          "components": {
              "custom_name":"\"§b%name%'s diamond count\"",
              "lore"       :["\"§7Diamond picked: §b%stat.picked_up.diamond%\""]}},
      "action": {
        "type"   : "command",
        "command": "say %name% has picked up a grand total of %stat.picked_up.diamond% diamonds!"
      }
    },
    {
      "type": "item",
      "slot": [1,2],
      "item": {
          "id": "minecraft:emerald",
          "components": {
              "custom_name": "\"Give effect\"",
              "lore"       : ["\"§7Nigh vision: §a30s\"", "\"§7Glowing: §a15s\""]}},
      "action": {
        "type"   : "command",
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

## Predicates

Predicates are JSON structures found in `predicate` folder within the datapack. They are invoked with various means to check conditions within the world. They return a pass or fail result to the invoker, who acts differently based on this result. The return value of a predicate will determine if a player is allowed to do a certain action or open a menu. You can learn more about predicate on [The Minecraft Wiki](https://minecraft.wiki/w/Predicate) or easily generate one using [this incredible tool](https://misode.github.io/predicate/) from Misode!

In predicate folder create a predicate and name it `hold_diamond.json`, then paste this JSON data below into it: 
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
  "predicate": {"id": "<namespace>:hold_diamond"},
  "items"    : [{
      "type"     : "item",
      "slot"     : [1,1],
      "predicate": {"id": "<namespace>:hold_diamond"}
      "item"     : {
          "id"        : "minecraft:diamond",
          "components": {
              "custom_name":"\"§b%name%'s diamond count\"",
              "lore"       :["\"§7Diamond picked: §b%stat.picked_up.diamond%\""]}},
      "action": {
          "type"   : "command",
          "command": "say %name% has picked up a grand total of %stat.picked_up.diamond% diamonds!"}}]
}
```
Don't forget to change the `<namespace>` to the namespace of where your menu is stored.
Only a player that is holding a diamond is able to open this menu, or use the diamond item in the menu. Of course, this is a simple predicate example, you can create a much more powerful conditional checking with predicate.

## Grouping menus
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



