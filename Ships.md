### Getting a ship object

```
from perseus import Perseus()
api = Perseus()
ship = api.Ship("Perseus")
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
The stats/information for each ship is stored as attributes. Here what all of them are.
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
<br><br>`class ship.limit_break` - The ships limit break as a number between 0 and 3.
<br><br>`class ship.stats` - Returns the ships stats as a dictionary. Example output:
```
{'hp': 5257, 'fp': 178, 'trp': 0, 'aa': 365, 'avi': 0, 'rld': 156, 'acc': 157, 'eva': 97, 'spd': 33, 'luk': 0, 'asw': 154, 'oil': 12}
```
Subs will also have oxy. Hunting Range is not considered part of stats. Instead it is a separate attribute. 
<br><br>`class ship.retrofit_nodes` - Returns the ship's retrofit nodes as an array of dictionaries. Example output:
```
[
   {
      "node":3601,
      "x":0,
      "y":1,
      "recurrence":1,
      "icon":"https://raw.githubusercontent.com/Drakomire/perseus-data/master/AzurLaneImages/assets/artresource/atlas/modicon/hp_1.png",
      "next_nodes":[
         3602,
         3603
      ],
      "required_nodes":[
         
      ],
      "letter":"A"
   },
   #Followed by the rest of the retrofit nodes
   ...
]
```
If a ship doesn't have a retrofit, this will return None.
<br><br>`class ship.skins` - Returns the ships skins as an array of dictionaries. Example output:
```
[
   {
      "thumbnail":"https://raw.githubusercontent.com/Drakomire/perseus-data/master/AzurLaneImages/assets/artresource/atlas/squareicon/changmen.png"
   },
   {
      "thumbnail":"https://raw.githubusercontent.com/Drakomire/perseus-data/master/AzurLaneImages/assets/artresource/atlas/squareicon/changmen_2.png"
   },
   ...
]
```


