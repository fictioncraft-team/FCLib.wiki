FCLib has a few commands. 

* `/fclib reload` Which reloads all configs inside fclib_configs directory.
* `/fclib args` to check all the available arguments
* `/fclib info TYPE OUTPUT-TAG TAGINDEX` outputs given item/block/entity as ObjectProviders for convenience.

Eg: When holding an Iron Ingot, and run `/fclib info Item false 0` will output 
```json
{
  "amount": 1,
  "nbt": "",
  "name": "minecraft:iron_ingot",
  "isTag": false,
  "type": "Item"
}
```
In chat, and in the log.