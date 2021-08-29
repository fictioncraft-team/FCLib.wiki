**So Jsons are made out of keys, and values. This is not a json syntax tutorial. If you don't know how json works, google that first.**

In FCLib Json config, we have Object Providers. Similar to IItemStack for ItemStack in Crafttweaker. Object Providers are used to represent Java Objects in Minecraft in JSON. 

For example. By default, We have SimpleItemProvider to represent ItemStack. It would look something like this in JSON
```json
{
    "amount": 1,
    "nbt": "",
    "name": "minecraft:bow",
    "isTag": false,
    "type": "Item"
}
```