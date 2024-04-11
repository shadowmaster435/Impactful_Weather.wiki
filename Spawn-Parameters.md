# Basic Parameters

## Spawn Range

The range in block distance in which a particle can spawn around the player.


Example
```
"spawn_range": {
      "min": {
        "x": -4,
        "y": -4,
        "z": -4
      },
      "max": {
        "x": 4,
        "y": 4,
        "z": 4
      }
    }
```



# Conditions

## Is Solid
Only spawn in areas an entity can traverse (like underwater)


```
"is_solid": true
```

## Weather Checks

Both default to false.

* "is_raining"
* "is_thundering"

## Biomes

What biomes a particle can or can't spawn in.

* "is": Biome Whitelist
* "isnt": Biome Blacklist

```
      "biome": {
        "is": [
          "minecraft:plains"
        ],
        "isnt": [
          "minecraft:desert"
        ]
      }
```

## Below

What blocks a particle can or cant spawn below.

* "is": Biome Whitelist
* "isnt": Biome Blacklist

```
     "below": {
        "is": [
          "minecraft:sponge"
        ]
        "isnt": [
          "minecraft:netherrack"
        ]
      }
```





