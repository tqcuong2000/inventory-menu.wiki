Starting from version 1.1.0, an interactive sound system has been introduced to make menu creation easier, less complex, and more engaging.
Inventory Menu now provides ten preset vanilla sounds that can play when clicking on an item.
In earlier versions, this functionality could only be achieved using the /playsound command in command actions.

## Sound effects

| Name | Sound Event | Pitch | Description |
| -- | -- | -- | -- |
| `click` | `minecraft:ui.button.click` | 1.0 | Standard button click sound. |
| `success` | `minecraft:entity.player.levelup` | 1.5 | Played when an action succeeds.|
| `fail` | `minecraft:entity.player.teleport` | 0.4 | Used for failed or invalid actions.|
| `villager_success` | `minecraft:entity.villager.yes` | 1.75 | Success feedback with villager tone.|
| `villager_fail` | `minecraft:entity.villager.no` | 1.5 | Failure feedback with villager tone.|
| `select` | `minecraft:block.note_block.pling` | 2.0 | Used when selecting or highlighting items.|
| `open` | `minecraft:block.chest.open` | 1.0 | Plays when a menu or container opens.|
| `close` | `minecraft:block.chest.close` | 1.5 | Plays when a menu or container closes.|
| `page_turn` | `minecraft:item.book.page_turn` | 1.0 | Sound effect for turning pages or tabs.|
| `teleport` | `minecraft:entity.player.teleport` | 1.0 | Teleport or quick-travel sound effect.|

## Assign a sound effect to a menu item

To add a sound effect to an item, simply include a field called sound.
When the item is clicked, if no predicate is present or the predicate returns success, the sound will play for the menu opener.

Example: 
```json
{
      "type": "item",
      "slot": [1, 1],
      "item": {"id": "minecraft:diamond"},
      "sound": "click",
    }
```
In certain cases, you may want different sounds to play depending on the predicate result.
For example, play the success sound when the predicate passes, and the fail sound when it fails.
This can be achieved by defining both sound effects as a list, the first one is for predicate passed and the second one is for predicate fails.

Example

```json
{
      "type": "item",
      "slot": [1, 2],
      "item": {"id": "minecraft:diamond"},
      "sound": ["success", "fail"],
      "predicate": {"id": "minecraft:hold_diamond"}
    }
```



