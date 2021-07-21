### Welcome to the perseus.py wiki!

How to Install:<br>
pepelaugh

How to use:<br>
```python
from perseus import Perseus
api = Perseus()
```
All the functions are called from api.<br>
ex. `api.GetAllShips()` returns a ship object for every ship.

#### The Lang Object
Certain functions use the Lang object as a parameter
```python
from perseus import Lang
Lang.EN
Lang.JP
Lang.CN
#TW and KR are currently not supported. Likely will not be until the servers catch up to EN/JP/CN servers.
```
