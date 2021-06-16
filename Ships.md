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
name