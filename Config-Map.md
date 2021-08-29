The Config file itself is made up with a Map (Keys + Values).
The keys in this case are strings, and values are lists of config objects.

```js
{
  "configs": {    //The start of the map
    "test": [  //"test" is the key, the [] array is the value
      {
        "target": { // target, indicating the target of this recipe, target is an Object Provider
          "hasTE": true,
          "nbt": "",
          "name": "minecraft:chest[facing=north,type=single,waterlogged=false]",
          "isTag": false,
          "type": "Block"
        }
      }
    ]
  }
}
```