Welcome to the Leikr wiki!

Here is a current quick list of api methods to get started.

`bgColor(float r, float g, float b)`

`sprite(int id, float x, float y)`

`sprite(int id, float x, float y, boolean flipx, boolean flipy)`

`rect(float x, float y, float width, float height, boolean fill)`

`image(String name, float x, float y)`

`loadMap(String mapName)`

`map(float x, float y)`

`mapGet(float x, float y)` this returns the ID of a given tile on the map. Very useful for making map collision detection.

`mapSet(float x, float y, int id)` sets a tile at the given x,y with the given tile ID (1 indexed, sprites are 0 indexed)


`key(String keyName)` examples: [Left, Right, Up, Down, Space, X, Z] 

`button(int buttonId)` this is for single player.

`button(int buttonId, int player) `

### [info]
rect uses software rendering and extraneous usage may cause lag. Especially noticeable on the RPI. Try using a sprite instead.

For generating audio sfx I highly recommend PFXR from this link: https://github.com/mgsx-dev/pfxr


