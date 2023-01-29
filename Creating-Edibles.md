This page walks through the schema to create edibles in JSON. For code, use the builder API and its accompanying documentation. It is also highly recommended to read the [Concepts](Concepts) page before this one.

**You must put edible files in the `edibles` folder of your data pack!**

## Destinations

You can specify the location type with `location`. Valid locations are `world_spawn`, `player_spawn`, `mirror`, and `position`. If you're using `position`, however, you don't need to specify it under the `location` key, as this will be automatically inferred from specifying coordinates.

You can specify position coordinates with the `x`, `y`, and `z` keys or with a single `pos` key, a list of integers in `[x, y, z]` format.

You must specify a world to teleport to under the `world` key. This is a string identifier of the world; for example, the overworld is `minecraft:overworld`. These are not validated upon loading, but rather upon triggering edibles. If the world does not exist, the teleportation will fail and the error will be output to the log.

You can specify a message to be sent to the player using the `message` key. If this key is not included, no message will be sent. This can either be a string of the message "type" or a [JSON text component](https://minecraft.fandom.com/wiki/Raw_JSON_text_format). 

If a message type is specified, the message becomes a translatable text component with a key of `ended.type.<namespace>.<path>.<type>` with another translatable component passed in with the key `ended.destination.<namespace>.<path>.<destination_name>`. Additionally, it will be italicized and gray. For example, if the file path is `data/example/edible/funny.json`, the message type is `coast`, and the destination name is `funny_coast`, the lang file would include:

```json
"ended.type.example.funny.coast": "You've landed upon the coast of %s.",
"ended.destination.example.funny.funny_coast": "Funny"
```

The message type system is specifically designed for preset destination types that put emphasis on the lang file rather than the edible file.

### Examples

```json
{
  "pos": [0, 100, 0],
  "world": "minecraft:the_end"
}
```

```json
{
  "location": "world_spawn",
  "world": "minecraft:overworld",
  "message": {
    "text": "Looks like you're back at spawn."
  }
}
```

## Rules

You can specify the world sources with a list of string identifiers under the `from` key. You can invert a source by prepending it with `!`. Just like destination worlds, these strings are not validated at runtime, but no errors are reported if the world is invalid.

You must specify the destinations with a `destinations` object wherein the key is the destination name and the value is a destination object.

You can also specify a default destination under the `default` key. This is a normal destination object with more relaxed requirements; you can specify only the keys whose values should be defaulted to if they do not exist on objects in the `destinations` map.

### Examples

```json5
{
  "from": [
    "!minecraft:the_end"
  ],
  "destinations": {
     // ...
  }
}
```

```json
{
  "default": {
    "world": "minecraft:overworld"
  },
  "destinations": {
    "alpha": {
      "pos": [1000, 100, 1000]
    },
    "beta": {
      "pos": [-1000, 100, -1000]
    }
  }
}
```

## Edibles

Putting it all together now. You can optionally specify an `edible` key as an `Ingredient` object. You must specify a `rules` list of rule objects.

```json
{
  "edible": {
    "item": "minecraft:potato"
  },
  "rules": [
    {
      "from": [
        "!minecraft:the_end"
      ],
      "default": {
        "world": "minecraft:the_end"
      },
      "destinations": {
        "fountain": {
          "pos": [0, 100, 0],
          "message": "center"
        },
        "islands": {
          "pos": [1234, 60, 1234],
          "message": "outer"
        }
      }
    },
    {
      "from": [
        "minecraft:the_end"
      ],
      "destinations": {
        "overworld": {
          "world": "minecraft:overworld",
          "location": "player_spawn"
        }
      }
    }
  ]
}
```

After eating a potato, a player will be teleported to one of two preset locations in the End and be sent a message depending on where they ended up. If they're already in the End, they'll be teleported back to their spawn point in the Overworld or the world spawn if they don't have one.