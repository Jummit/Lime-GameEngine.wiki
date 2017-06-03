# Tiles and Tilesets
## How to start
Warning: You will need ARRT for this! Draw some simple tiles like grass, stone or watter. It will become handy!
First, you will need some code in the load function:
1. the sprites

```lua
-- create some sprites
sprites = {grass=grassSprite, stone=stoneSprite}
```
Wiki is [here](https://github.com/Jummit/Lime-GameEngine/wiki/Sprites)

2. the tileset

```lua
--create new tileset with tiles in it with sprites in the tiles. 8)
tileset = engine.tileset(
  {
    grass = engine.tile(sprites.grass),
    stone = engine.tile(sprites.stone)
  },
  4, --width of the tile image
  5  --height of the tile image
)
```

3. the tilemap

```lua
tilemap = engine.tilemap(
  tileset, --the tileset from the second code
  {
    {"grass", "grass"}
    {"grass", "stone"}
    {"stone", "grass"}
    {"grass", "grass"}
  }
  -- the tilemap. The strings are keys from the tileset
)
```
### How to use the tilemap
1. in the update function:
```lua
function update(dt)
  tilemap:update()
end
```
this will update all sprites in the tilmap. The animations of the tiles will be played and other stuff will happen to the tilemap, like collisions.
2. in the draw function:
```lua
function draw()
  tilemap:draw(4, 4) -- the x and y where the map is drawn
end
```
this will draw the tilemap at 4, 4.
### Which functions do tilmaps have?
1. the get_tile function
`tilemap:get_tile(4, 4)` will return the tile of the tilemap which is in the tile table on 4, 4.
2. the set_tile function
`tilemap:set_tile(4, 4, tilename)` will set the tile at 4, 4 in the tile table to tilename. Tilename is a string, not a tile. It has to be in the tileset of the tilemap.
3. update and draw
these function were explained before