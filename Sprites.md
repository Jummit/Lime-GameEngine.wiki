# Sprites
Sprites are images with animation (optional) who can be moved, collide with other sprites and can be used in tiles.

## Create a new Sprite
The function to create a sprite is
`<youreGameEngineFileName>.sprite(image, <hasAnimation>, <x>, <y>)`
It returns a sprite. If you don't declare hasAnimation, animations will be turn of for this sprite. X and y are optional too, if they are not declared the pos will be set to 1, 1.
## How to create Sprites with animations
Simply put a table with images instead of the image in the `engine.sprite` function and declare hasAnimation as true.
## Functions of the sprite
There are a few functions which are created with a new sprite:
1. # The draw function
draws the sprite
