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

