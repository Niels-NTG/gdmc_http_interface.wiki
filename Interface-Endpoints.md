## Send commands to the server

`POST http://localhost:9000/command`

request body: 
```
<command>
<command>
…
```

The request body should be formatted as plain text and may contain more command at the time, each on a new line:

```
say start
tp @p 0 70 0
setblock 0 69 0 stone
fill -8 68 -8 8 68 8 oak_planks replace
say end
```

These commands are then executed line by line. The response body of the request contains the return values for each command in separate lines. A return value can either be an integer or an error message. For example the request above might return:

```
1
1
1
289
1
```

And on a subsequent call, two of the commands will fail, so the return text will be:

```
1
1
Could not set the block
No blocks were filled
1
```

For a list of all commands and their return values consult the [Minecraft commands documentation](https://minecraft.fandom.com/wiki/Commands#List_and_summary_of_commands).

Optionally you can add the `dimension` parameter to the URL to set the context commands to be executed in as a specific dimension such as [The Nether](https://minecraft.fandom.com/wiki/The_Nether) or [The End](https://minecraft.fandom.com/wiki/The_End). Unless modded otherwise, Minecraft has the following dimensions: `overworld`, `the_nether`, `the_end`. If omitted, it defaults to the overworld. For example `POST http://localhost:9000/command?dimension=nether` executes commands in the context of The Nether dimension.

## Read a block

`GET http://localhost:9000/blocks?x=<int>&y=<int>&z=<int>`
Parameters:
- Required:
  - `x`: x coordinate
  - `y`: y coordinate
  - `z`: z coordinate
- Optional:
  - `dx`: number of blocks to get on the x-axis from point `x`
  - `dy`: number of blocks to get on the y-axis from point `y`
  - `dz`: number of blocks to get on the z-axis from point `z`
  - `includeState`: if set as `true`, include [block state](https://minecraft.fandom.com/wiki/Block_states) in the response
  - `includeData`: if set as `true`, include [block entity data](https://minecraft.fandom.com/wiki/Chunk_format#Block_entity_format) in the response
  - `dimension`: get block from specific dimension instead of the overworld

This returns the namespaced id of the block at position x, y, z. 

for example

`GET http://localhost:9000/blocks?x=-354&y=48&z=1023`

could return:
 
`-354 48 1023 minecraft:stone`

if you set the `includeState` query parameter to true, like this

`GET http://localhost:9000/blocks?x=-354&y=48&z=1023&includeState=true`

you will get block state information, which could for example look like this:

`-354 48 1023 minecraft:furnace[facing=east,lit=false]`

You can also set the 'Accept' header of your http request to `application/json`. This will return the data in JSON format, which many languages handle well out of the box.

The above example return value would look like this in JSON:

```json
[
    {
        "id": "minecraft:furnace",
        "state": {
            "facing": "east",
            "lit": "false"
        },
        "x": -354,
        "y": 48,
        "z": 1023
    }
]
```

To get blocks in a dimension other than the overworld, you can use the `dimension` query parameter to specify a dimension of the world. For example `GET http://localhost:9000/blocks?x=-354&y=48&z=1023&dimension=nether` gets the block at the given position in The Nether.

## Set a block

`PUT http://localhost:9000/blocks?x=<int>&y=<int>&z=<int>`

request body (plain text): 

`<block>`

for example

`PUT http://localhost:9000/blocks?x=-354&y=67&z=1023`

request body: 
`minecraft:stone`

Sets a block in the Minecraft world, similar to the /setblock command. 

The x, y, z parameters specify the block location. 
The request body specifies the block using Minecraft's <block> argument syntax, it also supports [block states](https://minecraft.fandom.com/wiki/Block_states):

`minecraft:furnace[facing=north]`

as well as [block entity data](https://minecraft.fandom.com/wiki/Chunk_format#Block_entity_format):
```
minecraft:chest[facing=north,type=single]{'Items': [{'id': 'minecraft:dirt', 'Count': 1, 'Slot': 0}, {'id': 'minecraft:acacia_door', 'Count': 13, 'Slot': 1}, {'id': 'minecraft:iron_bars', 'Count': 64, 'Slot': 2}, {'id': 'minecraft:lantern', 'Count': 3, 'Slot': 14}, {'id': 'minecraft:spruce_fence', 'Count': 1, 'Slot': 26}]}
```

Requests to this endpoint return a `1` if the block has been placed successfully and a `0` if a block of the same material and block state already exist at that location.

### Setting blocks in bulk

`PUT http://localhost:9000/blocks?x=<int>&y=<int>&z=<int>`

request body (plain text): 

```
<x> <y> <z> <block>
<x> <y> <z> <block>
<x> <y> <z> <block>
…
```

for example

`PUT http://localhost:9000/blocks?x=-354&y=67&z=1023`

request body: 
```
~0 ~0 ~1 minecraft:stone
~0 ~0 ~2 minecraft:stone
~0 ~0 ~3 minecraft:stone
~0 ~0 ~3 minecraft:stone
~1 ~0 ~3 minecraft:stone
~2 ~0 ~3 minecraft:stone
```

The /blocks endpoint can also contain multiple lines, with each line corresponding to setting one block. The x, y, and z coordinates can be specified in tilde notation (`~1 ~2 ~3`). In that case they are relative to the position specified in the x, y and z query parameters.

It is completely feasible to send hundreds of blocks at once with this endpoint. Minecraft will then place them as quickly as possible and return the request once it has placed all the blocks.

Also note that it's possible to place blocks at locations that haven't been visited by the player yet. The mod will automatically generate the world if a position is requested that wasn't generated yet, even across different dimensions such as The Nether.

To set blocks in a dimension other than the overworld, you can use the `dimension` query parameter to specify a dimension of the world. For example `PUT http://localhost:9000/blocks?dimension=nether` puts the block at the given position in The Nether.

### Controlling block update behavior

In Minecraft destroying or placing a block will cause a 'block update'. A block update tells neighboring blocks to react to the change. An example would be for water to flow in to the newly created space, a torch to pop off after the block it was on has been destroyed or a fence to connect to a newly placed fence post.

If for performance or stability reasons you want to avoid block updates you can set the query parameter `doBlockUpdates` to false. 

`PUT http://localhost:9000/blocks?x=<int>&y=<int>&z=<int>&doBlockUpdates=false`

But be warned, this can cause cosmetic issues such as fences not connecting automatically!

By default blocks placed through the interface will not cause any items to be dropped. In the example of the torch, if a block is destroyed, and attached torch will be destroyed too, but not drop as an item. 

If for some reason you do want items to drop you can set the `spawnDrops` query parameter to true.

`PUT http://localhost:9000/blocks?x=<int>&y=<int>&z=<int>&spawnDrops=true`

Both of these query parameters set certain 'block update flags' internally.

If you know what you are doing you can also set the block update behavior manually. But be careful, because this can cause glitchy behavior!

You can set the block update flags with the query parameter `customFlags`. It is a bit string consisting of 7 bits and it will override the behavior set by `doBlockUpdates` and `spawnDrops`.

`PUT http://localhost:9000/blocks?x=<int>&y=<int>&z=<int>&customFlags=0000010`

The flags are as follows:

| bit string | effect                                                                      |
|------------|-----------------------------------------------------------------------------|
| 0000001    | will cause a block update.                                                  |
| 0000010    | will send the change to clients.                                            |
| 0000100    | will prevent the block from being re-rendered.                              |
| 0001000    | will force any re-renders to run on the main thread instead                 |
| 0010000    | will prevent neighbor reactions (e.g. fences connecting, observers pulsing) |
| 0100000    | will prevent neighbor reactions from spawning drops.                        |
| 1000000    | will signify the block is being moved.                                      |

You can combine these flags as you wish, for example 0100011 will cause a block update _and_ send the change to clients _and_ prevent neighbor reactions. You should always have the 0000010 flag active, otherwise you will get invisible block glitches.

The following list shows which block update flags `doBlockUpdates` and `spawnDrops` get evaluated to internally:

```
doBlockUpdates=False, spawnDrops=False -> 0110010
doBlockUpdates=False, spawnDrops=True  -> 0110010
doBlockUpdates=True,  spawnDrops=False -> 0100011    (default behavior)
doBlockUpdates=True,  spawnDrops=True  -> 0000011
```

## Get biome information

`GET http://localhost:9000/biomes?x=<int>&z=<int>&dx=<int>&dz=<int>`
Parameters:
- Required:
  - `x`: x coordinate
  - `y`: y coordinate
  - `z`: z coordinate
- Optional:
  - `dx`: number of blocks to get on the x-axis from point `x`
  - `dy`: number of blocks to get on the y-axis from point `y`
  - `dz`: number of blocks to get on the z-axis from point `z`
  - `dimension`: get biomes from locations in specific dimension instead of the overworld

Very similar in to the endpoint to get blocks, this endpoint returns biomes instead.

For example, `GET http://localhost:9000/biomes?x=61&y=63&z=62` returns `61 63 62 minecraft:beach`

By setting the 'Accept' header of your http request to `application/json`, it will return a json-array instead:
```json
[
    {
        "id": "minecraft:beach",
	"x": 61,
	"y": 63,
	"z": 62
    }
]
```

## Get chunk data

`GET http://localhost:9000/chunks?x=<int>&z=<int>&dx=<int>&dz=<int>`

for example

`GET http://localhost:9000/chunks?x=0&z=0&dx=2&dz=2`

This returns the chunks as an NBT data structure. [The NBT format](https://minecraft.fandom.com/wiki/NBT_format) is the save format Minecraft uses for most things. There are open source NBT parsers available for different languages including Python and C#.

The query parameters `x` and `z` specify the position of the chuck in 'chunk coordinates'. To get a chunk coordinate from a normal world coordinate, simply divide by 16 and round down to the nearest integer.

The query parameters `dx` and `dz` specify how many chunks to get. So `dx=3` and `dz=4` would get you a 3 by 4 area of chunks, so 12 chunks in total.

The chunks within the returned nbt structure are arranged in z, x order, so the chunk at position (x, z) is in the array at position (x + z * dx).

By default, the request will return raw binary data. This is what you probably want if you are using an NBT parsing library. If the Accept header is set to `text/plain`, you will get a human readable representation, which looks like this:

```
{Chunks:[{Level:{Status:"full",zPos:0,LastUpdate:6560L,Biomes:[I;3,3,3,3,7,7 ...
```
Likewise, setting this header to `application/json` will return chunk information in a JSON format.

This human readable representation of NBT is defined by Minecraft and used in different places, for example when using NBT data in commands. 

The layout of the chunk save data is not completely trivial to process. An example on how to read this data and extract block and heightmap information you can take a look at [this python script](https://github.com/avdstaaij/gdpc/blob/master/gdpc/worldLoader.py).

Note that you can also request chunks from areas of the world that haven't been visited by the player. When requesting a chunk at such a position, this mod will automatically generate that part of the world before returning the chunk data.

To get chunks in a dimension other than the overworld, you can use the `dimension` query parameter to specify a dimension of the world. For example, `GET http://localhost:9000/chunks?x=0&z=0&dx=2&dz=2&dimension=nether` gets the chunks at the given position in The Nether.

## Get the build area

`GET http://localhost:9000/buildarea`

This returns the current specified build area. The build area can be set inside Minecraft using the `setbuildarea` command. This is just a convenience command to specify the area, it has no implications to where blocks can be placed or read on the map.

The syntax for the `setbuildarea` Minecraft command is `/setbuildarea xFrom yFrom zFrom xTo yTo zTo`.

The return value will be in json format, and contain the coordinates for two positions ("from" and "to") for example:

```json
{"xFrom":0,"yFrom":0,"zFrom":0,"xTo":256,"yTo":256,"zTo":256}
```

## Get Minecraft version

`GET http://localhost:9000/version`

Returns the version of Minecraft, eg. "1.19.2".

## Place NBT structure files

`POST http://localhost:9000/structure?x=<int>&y=<int>&z=<int>`

Parameters:
- Required:
  - `x`: x coordinate
  - `y`: y coordinate
  - `z`: z coordinate
- Optional:
  - `mirror`:
    - If set to `x`, it mirrors the front with the back of the structure
    - If set to `y`, it mirrors the left with the right of the structure
  - `rotate`
    - If set to `0`: apply no rotation
    - If set to `1`: rotate structure 90º clockwise
    - if set to `2`: rotate structure 180º
    - if set to `3`: rotate structure 90º counter-clockwise
  - `pivotx`: relative x coordinate to use as pivot for rotation
  - `pivoty`: relative y coordinate to use as pivot for rotation
  - `pivotz`: relative z coordinate to use as pivot for rotation
  - `entities`: if true, also place all entities (mobs, villagers, etc.) saved with the file
  - `dimension`: get block from specific dimension instead of the overworld

## Get NBT structure files

`GET http://localhost:9000/structure?x=<int>&y=<int>&z=<int>&dx=<int>&dy=<int>&dz=<int>`

Parameters:
- Required:
  - `x`: x coordinate
  - `y`: y coordinate
  - `z`: z coordinate
  - `dx`: number of blocks to get on the x-axis from point `x`
  - `dy`: number of blocks to get on the y-axis from point `y`
  - `dz`: number of blocks to get on the z-axis from point `z`
- Optional:
  - `entities`: if true, also save all entities (mobs, villagers, etc.) in the resulting NBT file
  - `dimension`: get block from specific dimension instead of the overworld


## Working with the interface
Since the interface this mod provides uses HTTP, any program or language that has a component capable of doing HTTP requests can be a client. [GDPC](https://github.com/avdstaaij/gdpc) is a Python solution specifically designed for the purpose of generative design in Minecraft and is recommended to beginners, but you can write your own client in any programming language you like. You can find an example on how to provide access to the interface endpoints in your own client [here](https://github.com/avdstaaij/gdpc/blob/master/gdpc/direct_interface.py). For debugging and experimenting without writing your own program an API exploration tool such as [Insomnia](https://insomnia.rest/) or [Postman](https://www.postman.com/) is recommended.