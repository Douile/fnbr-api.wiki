# StatItem
_Class for all stat items returned by API_
## Constructor
```StatItem(json)```
* ```json``` (object/dict) - raw json data of item
## Variables
* ```type``` (string) - 
* ```rarity``` (Array of [StatRarity](/Douile/fnbr-api/wiki/class_StatRarity)) - 
---
## Functions
### load
```load(name,json,default)```
#### arguments
* ```name``` (string) - Name of index to lookup
* ```json``` (object/dict) - json of item
* ```default``` (any) - default value to return if key(name) is not found
#### returns
```value``` (any) - Either the value of ```json[name]``` or default if name is not found 
