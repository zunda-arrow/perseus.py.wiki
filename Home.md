### Welcome to the perseus.py wiki!

How to Install:<br>
pepelaugh

How to use:<br>
```
from perseus import Perseus
api = Perseus()
```
All the functions are called from api.<br>
ex. `api.GetAllShips()` returns a ship object for every ship.

### Updating the data while the API is running
```
from perseus import initiate()
initiate()
```
This will automatically update the data but only new classes will be affected by the new data.