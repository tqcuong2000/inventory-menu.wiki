### Prepare the datapack
To create menus with this mod, your project needs to be set up within a Minecraft Datapack.<br><br>
A Datapack is a standard Minecraft feature used for adding and modifying game content. However, for our purposes, you do not need to know how to code a Datapack. You only need to use its folder structure as a place to store your JSON menu files. All your JSON menu files must be placed inside the following directory within your datapack: `yourpack/data/your_namespace/menu/`

### How do I create my first menu?
Menus are defined using JSON files. You can use any text editor, but I recommend Visual Studio Code for the best experience. Copy and paste the minimal JSON code below into the file you just created. This represents the most basic structure for a valid menu.
``` json
{
  "id": "my_first_menu",
  "name": "My First Menu!",
  "rows": 3,
  "items": [
    {"type": "item" ,"slot" : [1,1], "item": {"id":"minecraft:diamond"}}
]
}
```
Now, save this file as` my_first_menu.json` in the correct directory inside your datapack, then use `/reload` command and `/menu my_first_menu`, the menu should appears, if not make sure to check if your datapack enabled by use `/datapack list` and `/datapack enable` commands.<br>
The menu should appears like this:

<img width="355" height="153" alt="image" src="https://github.com/user-attachments/assets/139a3b0c-aa5f-4c98-8cee-0579eaafeacf" />



 
