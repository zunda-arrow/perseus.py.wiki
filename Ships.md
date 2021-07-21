## The Ship Object
The Ship object is the API's implementation of a ship. It is designed to give values that scale with the Ship Object's level, retrofit, enhancements, etc.

### Getting a Ship object
Basic
```python
from perseus import Perseus
api = Perseus()
ship = api.Ship("Perseus")
```
Catching the result
```python
from perseus import Perseus, PerseusAPIError
api = Perseus()
try:
    ship = api.Ship("Perseus")
except PerseusAPIError:
    #Do what you want here
    pass
```

### How the constructor works
The constructor will automatically decide to create the ship based on its ID or name depending on if the first argument in the constructor is a string or int.<br>
`ship = api.Ship("Perseus")` generates the ship object from the name `Perseus`. Ship names can have any capitalization.<br>
`ship = api.Ship(20606)` generates generates the ship object based on the ship's ID. The last digit of the ID (the one representing limit break) is cut off for simplicity.

### Optional arguments
```
level :int
limit_break :int //Goes from 0-3
enhancements :bool //If enhancements should be factored into the ship's stats.
affinity :int
oathed :bool
retrofit :bool
```

#### Using my nicknames
Add `nicknames=True` to the Constructor.

### Attributes
The stats/information for each ship is stored as attributes and functions. Here what all of them are.
<br><br>`class ship.name` - the ships name in English.
<br><br>`class ship.name_en` - The ships name in English.
<br><br>`class ship.name_jp` - The ships name in Japanese. 
<br><br>`class ship.name_cn` - The ships name in Chinese.
<br><br>`class ship.id` - The ship's id. Do not set this value, instead create a new object.
<br><br>`class ship.retrofit_id` - The ship's ID after they get retrofitted. Is only different on certain ships like San Diego or Mogami.
<br><br>`class ship.hull_class` - The English name for the ship's hull class.
<br><br>`class ship.hull_id` - The in game ID assigned to the ship's hull class.
<br><br>`class ship.armor_type` - The English name for the ship's armor type.
<br><br>`class ship.armor_id` - The in game ID assigned to the ship's armor type.
<br><br>`class ship.rarity_id` - The in game ID assigned to the ship's rarity.
<br><br>`class ship.rarity` - The English name for the ship's rarity.
<br><br>`class ship.stats` - Returns the ships stats as a dictionary. Example output:
```
{'hp': 5257, 'fp': 178, 'trp': 0, 'aa': 365, 'avi': 0, 'rld': 156, 'acc': 157, 'eva': 97, 'spd': 33, 'luk': 0, 'asw': 154, 'oil': 12}
```
Subs will also have oxy. Hunting Range is not considered part of stats. Instead it is a separate attribute. 
<br><br>`class ship.slot_ids` - The in game IDs for the ship's equip slots.
<br><br>`class ship.slot_names` - The English names for the ship's equip slots.
<br><br>`class ship.efficiency` - The efficiency of the ship's equip slots.
<br><br>`class ship.base_list` - The amount of mounts each equip slot has.
<br><br>`class ship.ship_class` - The class for the ship. For PRs, the ship name is used instead of "Plan Class" to mimic the wiki.
<br><br>`class ship.limit_break` - The ships limit break as a number between 0 & 3. Use `ship._limit_break` to get the value between 1 & 4.
<br><br>`class ship.limit_break_text` - Array
<br><br>`class ship.has_retrofit` - Bool
<br><br>`class ship.retrofit_nodes` - Returns the ship's retrofit nodes as an array of dictionaries. Example output:
```
[
   {
      "condition_id":[
         
      ],
      "description":{
         "cn": str,
         "en": str,
         "jp": str
      },
      "effect":[
         {
            "stat": int
         }
      ],
      "gear_score":[
         int
      ],
      "icon":"URL",
      "letter": str,
      "level_limit": int,
      "max_level": int,
      "name":{
         "cn": str,
         "en": str,
         "jp": str
      },
      "next_nodes":[
         int,
         ...
      ],
      "node":int,
      "recurrence":1,
      "required_nodes":[
         int,
         ...
      ],
      "ship_id":[
         int
      ],
      "skill_id": int,
      "skin_id": int,
      "star_limit": int,
      "use_gold": int,
      "use_item":[
         [
            [
               int,
               int
            ]
         ]
      ],
      "use_ship": int,
      "x": int,
      "y": int
   #Followed by the rest of the retrofit nodes
   ...
]
```
If a ship doesn't have a retrofit, this will return None.
<br><br>`class ship.skins` - Returns the ships skins as an array of dictionaries. Example output:
```
[
   {
      "chibi":"URL",
      "description": str,
      "image":"URL",
      "name":str,
      "thumbnail":"URL"
   },
   ...
]
```

### Functions
`class ship.getSkills(lang: Lang=Lang.EN,level:int = 0)` Returns the ship's skills at a level. Level 0 is formatted to look like the Azur Lane Wiki. Level 1-10 are formatted to look like the game.
<br><br>`class ship.getAllOutAssaults(lang: Lang=Lang.EN)` Returns all the ship's all out assaults.
<br><br>`class ship.getFormattedSkills()` Returns all the ship's skills formatted to match the Azur Lane Wiki.


