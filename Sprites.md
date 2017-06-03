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
1. ### The draw function
`sprite:draw(<x>, <y>)` x and y are optional. The sprite will be drawn at the x and y variables of the sprite if they 
are not declared.

2. ### The update function
`sprite:update(<function(sprite) end>)` this function updates the sprite. It runs the next_frame() function which moves to the next sprite in the animation, draws the sprite and, if a function is declared, it will be called with the sprite as argument.

3. ### The next_frame function
`sprite:next_frame()` will update the animation to the next frame. If it gets to the last frame, it will jump to the first again.

4. ### The set_pos function
`sprite:set_pos(x, y)` x and y are needed. The sprite position will be set to x, y.
