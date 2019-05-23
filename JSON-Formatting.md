## Items
Descriptions for **all** items are optional.
### Item
``` JSON
{
  "type": "item",
  "name": "[item name]",
  "weight": "[item weight]",
  "descriptions": [
    "hashmap key:hashmap value",
  ]
}
```
### Health
The health value should be a value between 0.0 and 1.0 inclusive.
``` JSON
{
  "type": "health",
  "name": "[item name]",
  "weight": "[item weight]",
  "health": "[health value]",
  "descriptions": [
    "hashmap key:hashmap value",
  ]
}
```
### Food
The food and water values should be between 0.0 and 1.0 inclusive.
``` JSON
{
  "type": "food",
  "name": "[item name]",
  "weight": "[item weight]",
  "food": "[food value]",
  "water": "[water value]",
  "descriptions": [
    "hashmap key:hashmap value",
  ]
}
```
### Weapon
The weapon value should be between 0.0 and 1.0 inclusive.
``` JSON
{
  "type": "weapon",
  "name": "[item name]",
  "weight": "[item weight]",
  "damage": "[weapon damage]",
  "descriptions": [
    "hashmap key:hashmap value",
  ]
}
```
### Key
``` JSON
{
  "type": "key",
  "name": "[item name]",
  "weight": "[item weight]",
  "code": "[key code to match with a door]",
  "descriptions": [
    "hashmap key:hashmap value",
  ]
}
```




## Places

### Preset
`presets.json`
``` JSON
{
  "presets": [
    {"item info"},
    {"item info"},
    {"item info"}
  ]
}