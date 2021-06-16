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
<br>`class ship.name` - the ships name in English.
<br>`class ship.name_en` - The ships name in English.
<br>`class ship.name_jp` - The ships name in Japanese. 
<br>`class ship.name_cn` - The ships name in Chinese.
<br>`class ship.id` - The ship's id. Do not set this value, instead create a new object.
<br>`class ship.retrofit_id` - The ship's ID after they get retrofitted. Is only different on certain ships like San Diego or Mogami.
<br>`class ship.limit_break` - The ships limit break as a number between 0 and 3.
<br>`class ship.stats` - Returns the ships stats as a dictionary.
<br>`class ship.retrofit_nodes` - Returns the ship's retrofit nodes as an array of dictionaries.






