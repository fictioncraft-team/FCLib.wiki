**So Jsons are made out of keys, and values. This is not a json syntax tutorial. If you don't know how json works, google that first.**

In FCLib Json config, we have Object Providers. Similar to IItemStack for ItemStack in Crafttweaker. Object Providers are used to represent Java Objects in Minecraft in JSON. 


***

* For example. By default, We have **SimpleItemProvider** to represent ItemStack. It would look something like this in JSON
```json
{
    "amount": 1,
    "nbt": "",
    "name": "minecraft:bow",
    "isTag": false,
    "type": "Item"
}
```
It will tell the mod that this is an Item with the registry name of "minecraft:bow" and it does not have any NBT.

All ObjectProviders contain a String property named `name`, used to determine the registry name of given object. An String property named `type`, to determine the type of object the given object is. Lastly a boolean property named `isTag` to determine if the giving name is a #tag or a registry name.

Other than SimpleItemProvider, In FCLib (without any other mod's expansion), there is a few Object Providers.

***

* **SimpleBlockProvider**: 
```json
{
    "hasTE": false,
    "nbt": "",
    "name": "minecraft:diamond_ore",
    "isTag": false,
    "type": "Block"
}
```

***

* **SimpleEntityProvider**:
```json
{
    "name": "minecraft:enderman",
    "isTag": false,
    "type": "Entity"
}
```

***

* **SimpleFluidProvider**:
```json
{
    "amount": 1000,
    "nbt": "",
    "name": "minecraft:lava",
    "isTag": false,
    "type": "Fluid"
}
```

***

* Tip
Tip: You can use `*modid` for the name property to include all the objects from the given modid. eg:
```json
{
    "amount": 1000,
    "nbt": "",
    "name": "*minecraft",
    "isTag": false,
    "type": "Fluid"
}
```
will select all the fluids in minecraft