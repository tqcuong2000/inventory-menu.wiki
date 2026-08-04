
You can make a menu action charge a player before it runs, available from version 1.3. There are 3 types of action costs: XP cost, Item cost and Score cost:

### XP Cost

XP cost charges player experience point or level. This action costs 3 XP levels before sending the message.

```json
{
  "type": "message",
  "message": {
    "text": "You paid 3 levels."
  },
  "action_cost": {
    "type": "minecraft:xp",
    "xp": 3,
    "is_level": true
  }
}
```

Use `"is_level": false` if you want to charge XP points instead of levels.

### Item Cost

Item cost charges items in player's inventory. This action costs 2 emeralds.

```json
{
  "type": "message",
  "message": {
    "text": "You paid 2 emeralds."
  },
  "action_cost": {
    "type": "minecraft:item",
    "item": {
      "id": "minecraft:emerald",
      "count": 2
    }
  }
}
```

The item must match the item and its data. For example, a named item only matches the same named item.

### Score Cost

This action costs 5 points from the `coins` scoreboard objective.

```json
{
  "type": "message",
  "message": {
    "text": "You spent 5 coins."
  },
  "action_cost": {
    "type": "minecraft:score",
    "objective": "coins",
    "amount": 5
  }
}
```

The scoreboard objective must exist, and the player must have enough score.

### Multiple Costs On One Action

You can write one cost or a list of costs.

This action costs 2 XP levels and 5 coins.

```json
{
  "type": "message",
  "message": {
    "text": "You paid both costs."
  },
  "action_cost": [
    {
      "type": "minecraft:xp",
      "xp": 2,
      "is_level": true
    },
    {
      "type": "minecraft:score",
      "objective": "coins",
      "amount": 5
    }
  ]
}
```

All costs must be paid before the action runs.

### Fail Message

Add `fail_message` inside a cost if you want to tell the player why the action did not run.

```json
"action_cost": {
  "type": "minecraft:xp",
  "xp": 3,
  "is_level": true,
  "fail_message": {
    "message": {
      "text": "You need 3 XP levels.",
      "color": "red"
    }
  }
}
```

If more than one action has a fail message, each non-empty fail message is sent.

### Action Cost Placeholder

Use `%action_cost%` in item names or lore to show the cost.

```text
Cost: %action_cost%
```

Use `%action_cost:<bullet>%` to show one cost per line.

```text
%action_cost:-%
```

This can show:

```text
- 2 levels
- 5 coins
```

### Multiple Actions

In this example, the player must have both 1 diamond and 2 XP levels.

If either cost cannot be paid, nothing runs and nothing is charged.

```json
"action": [
  {
    "type": "message",
    "message": {
      "text": "Diamond paid."
    },
    "action_cost": {
      "type": "minecraft:item",
      "item": {
        "id": "minecraft:diamond",
        "count": 1
      }
    }
  },
  {
    "type": "message",
    "message": {
      "text": "XP paid."
    },
    "action_cost": {
      "type": "minecraft:xp",
      "xp": 2,
      "is_level": true
    }
  }
]
```

### Notes

Teleport actions still keep old `cost` field.

If a teleport action has both `cost` and `action_cost`, both costs are used.

- `action_cost` is checked and paid first.
- The teleport action then runs.
- The teleport action still checks and pays its own `cost`.

Using `action_cost` for cost control is recommended.
