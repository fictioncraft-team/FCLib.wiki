An `Argument Provider` is very similar to `Object Provider`. You could say that this is an wrapper for the `Object Providers`

Each `Argument Provider` is basically just a POJO that stores information for mods that uses FCLib to pull out and use.
This is an example of the `SimpleGiveItemArg`

```javascript
{
    "argumentType": "E_ItemStack",
    "item": {
        "name": "minecraft:iron_ingot",
        "amount": 1,
        "nbt": "",
        "isTag": false
    },
    "chance": 100,
    "dropToGround": true
}
```

As you can see there, this argument wraps around the SimpleItemObjectProvider, gives it a meaning.
`argumentType` is the type of this argument (string) 

Note, The ones starting with E_ means it is an `effect argument`. The ones that starts with a C_ is a `conditional argument`

In this case, `item` is an `SimpleItemProvider` indicates the item to give. `chance` is the chance of giving the item (int). `dropToGround` indicates whether the item should drop on the ground, or directly into the player's inventory.
