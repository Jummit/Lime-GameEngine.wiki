# How to start coding with the lime game engine
## 1. Installing the engine and some other stuff
You will need the engine file, its on pastebin here: 
***
5SSWtBTz
***
To run you're games you need the game loader, which is on pastebin here: 
***
m84mxdx5
***
## 2. Creating the game file and start programming
Create a new file, which has the name of you're game if you like. Insert these functions:
`
function load()
end

function update(dt)
end

function draw()
end
`
these are the main functions. You will need them in any lime projekt.
### The load function
it is called once at the beginning
### The update function
it is called every frame. You declare math, sprite updates etc. here. The dt variable is the time between the frames.
### The draw function
it is called next to the update function. Here goes everything that draws stuff. There will be somehting like scenes, which are more flexible. You will add sprites and other things to draw to a main scene and draw the scene in the draw function