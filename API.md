# Leikr Engine API

## Leikr is still in development so API is subject to change. Non final api is as follows.

#### Note: 
|Engine Objects||
|----|----|
|`screen`| This object contains all the screen drawing API methods for drawing shapes, maps, sprites, and images. The use case is typically for passing it into non-main class methods. see A |
|`keyboard`| This object can be passed to non main classes to get the keyboard input methods.|
|`mouse`| This object can be passed to non main classes to get the mouse input methods.|
|`controllerA`, `controllerB`|Controller objects for getting controller input in non main classes.|

A: For example, if you have a `main.groovy` and a `shape.groovy`, and your `shape.groovy` has a `triangle(x1, y1, x2, y2, x3, y3)` method, you can pass `screen` in to use the `screen.line()` method to implement the three lines without having to do it on the main render method. So it would then look like `Shape.triangle(screen, x1, y1, x2, y2, x3, y3)` inside the `render()` method on `main.groovy`


## custom prop functions
`int getUsedSprites() ` returns the current amount of sprites being drawn to the screen. 
   
## Helper methods

`void FPS()` prints the frames per second to the terminal.

|Override methods ||
|----|----|
|`void onPause()` | called when paused. Can be used to do custom logic when a game or program is paused|
|`void onResume()` | called when resumed. Can be used to do custom logic when a game or program resumes from paused state|

## Image methods

#### note: the image `name` parameter auto-assumes `.png` ending. 
| Image API | |
|----|----|
|`void loadImages()`| loads the images from the selected program's `Art` directory to be used.|
|`void image(String name, float x, float y)`| draws the image by name at the x and y coordinates.|
|`void image(String name, float x, float y, float w, float h)`| draws the image by name at the x and y coordinates with the size of the given width and height.|
|`void image(String name, float x, float y, float w, float h, boolean flipv)` |draws the image by name at the x and y coordinates with the size of the given width and height and if flipv is `true` it will flip the image.|

## Map methods
#### note: the `map` parameter auto-assumes a `.tmx` ending.
| Map API | |
|----|----|
|`void loadMap(String map)`| loads the map with the given name.|
|`void map()`| draws the loaded map at the default coordinates of x=0,y=0. |
|`void map(int x, int y)`| draws the loaded map at the given x and y coordinates (in the top left).|
|`void map(int x, int y, int layer)`| draws the loaded map's given layer at the given x and y coordinates (in the top left).|
|`void map(int x, int y, int sx, int sy, int w, int h)`| draws the loaded map at the given x and y cordinates of the screen starting from the given map sx and sy coordinates with the given width and height.|
|`void map(int x, int y, int sx, int sy, int w, int h, int layer)`| draws the loaded map's given layer at the given x and y cordinates of the screen starting from the given map sx and sy coordinates with the given width and height.|
|`int mapGet(int x, int y)`| gets the tile ID at the given x and y coordinates of the map (not the screen! See M)|
|`void mapSet(int x, int y, int id)`| sets a new tile of the given id on the map at the given x and y coordinates of the map (not the screen! See M). |
|`int getMapHeight()`| gets the loaded map's height.|
|`int getMapWidth()`| gets the loaded map's width.|

###### M

mapGet and mapSet use integer coordinates based on the id grid of the map, not the rendered map. So to check the ID if the tile at the top left of the screen, you check for tile 0,0. If you are using 8x8 tiles for the map, then the tile to the right, 8 pixels over in the view, will be 1,0. 

## color methods
#### note: There are a number of predefined color's with int ID's. They are subject to change in later versions.

| ID | Name|
|----|----|
|  0 | BLACK |
|  1 | BLUE |
|  2 | BROWN |
|  3 | CHARTREUSE |
|  4 | CLEAR |
|  5 | CORAL |
|  6 | CYAN |
|  7 | DARK_GRAY |
|  8 | FIREBRICK |
|  9 | FOREST |
| 10 | GOLD |
| 11 | GOLDENROD |
| 12 | GRAY |
| 13 | GREEN |
| 14 | LIGHT_GRAY |
| 15 | LIME |
| 16 | MAGENTA |
| 17 | MAROON |
| 18 | NAVY |
| 19 | OLIVE |
| 20 | ORANGE |
| 21 | PINK |
| 22 | PURPLE |
| 23 | RED |
| 24 | ROYAL |
| 25 | SALMON |
| 26 | SCARLET |
| 27 | SKY |
| 28 | SLATE |
| 29 | TAN |
| 30 | TEAL |
| 31 | VIOLET |
| 32 | WHITE |
| 33 | YELLOW |
|34+ | BLACK |

| Color API | |
|----|----|
|`void drawColor(int color)`| sets the color for the shape drawing methods with the given ID.|
|`void drawColor(float r, float gr, float b)`| sets the color for the shape drawing methods with the given rgb float values.|
|`void bgColor(int color)`| Sets the background color of the screen given the color ID.|
|`void bgColor(float r, float gr, float b)`| Sets the background color of the screen given the rgb color values.|
|`void bgColor(float[] color)`| Sets the background color of the screen given an array of rgb values.|

## text methods

| Text API | |
|----|----|
|`void text(String text, float x, float y, int color)`| Draws a string of text at the given x and y coordinates with the given color ID.|
|`void text(String text, float x, float y, float[] color)`| Draws a string of text to the screen given the x and y coordinates with the given array of rgb values.|
|`void text(String text, float x, float y, float width, int color)`| Draws a string of text to the screen given the x and y coordinates and with a set width (adds line breaks at the width) with the given color ID.|
|`void text(String text, float x, float y, float width, float[] color)`| Draws a string of text to the screen given the x and y coordinates and with a set width (adds line breaks at the width) with the given array of rgb values.|
|`void text(String text, float x, float y, float width, int align, int color)`| Same as above but with a horizontal alignment integer. (see T) |
|`void text(String text, float x, float y, float width, int align, float[] color)`| Same as above but with a float array for colors.|

###### T
```Java
text("hello", 0, 80, 240, 1, 1)
```
This will draw "hello" in the middle of the screen with white text.

## sprites
#### note: params in `[]` are optional. size refers to using either 8|16|32|64 sprite sizes. The values are 0,1,2,3

| Sprite API | |
|----|----|
|`void sprite(int id, float x, float y, [int size])`| |
|`void sprite(int id, float x, float y, float degr, [int size])`| |
|`void sprite(int id, float x, float y, boolean flipX, boolean flipY, [int size])`| |
|`void spriteSc(int id, float x, float y, float scale)` | |
|`void spriteSc(int id, float x, float y, float scaleX, float scaleY)`| |
|`void spriteSc(int id, float x, float y, float scaleX, float scaleY, float degr)`| |
|`void spriteSc(int id, float x, float y, float scaleX, float scaleY, boolean flipX, boolean flipY)`| |
|`Animation makeAnimSprite(int[] spriteIDs, float[] lengths)` | |
|`Animation makeAnimSprite(int[] spriteIDs, float[] lengths, boolean loop)` | |
|`Animation makeAnimSprite(int[] spriteIDs, float[] lengths, int size)` | |
|`Animation makeAnimSprite(int[] spriteIDs, float[] lengths, int size, boolean loop)` | |
|`void spriteAnim(Animation sprite, float x, float y)` | |
|`void spriteAnim(Animation sprite, float x, float y, boolean flipH, boolean flipV)` | |

## shape drawing. 

#### note: These calls can get very heavy on resources if called too many times. 

| Shape Drawing API | |
|----|----|
|`void pixel(int colorID, int x, int y)`| |
|`void rect(int x, int y, int w, int h)`| |
|`void rect(int x, int y, int w, int h, boolean fill)`| |
|`void circle(int x, int y, int r)`| |
|`void circle(int x, int y, int r, boolean fill)`| |
|`void triangle(int x, int y, int x2, int y2, int x3, int y3)` | |
|`void line(int x1, int y1, int x2, int y2)`| |

## Audio handling
#### note: all audio `name` parameters auto-assume a `.wav` ending.

| Audio API | |
|----|----|
|`void sfx(String name)`| Plays a sound fx with the given name.|
|`void sfx(String name, float vol, float pit, float pan)`| Plays a sound fx with the given name, volume, pitch, and pan. (See A) |
|`void music(String name)`| Plays a music file with the given name.|
|`void music(String name, boolean loop)`| Plays a music file with the given name, and boolean for if the music should loop. |
|`void stopAllMusic()`| Stops all playing audio (like looping music).|
|`void stopMusic(String fileName)`| Stops the file of the given fileName from playing.|


###### A

from the libgdx Sound docs:
```
volume - the volume in the range [0,1]
pitch - the pitch multiplier, 1 == default, >1 == faster, <1 == slower, the value has to be between 0.5 and 2.0
pan - panning in the range -1 (full left) to 1 (full right). 0 is center position.
```

## Math Utils
| Math API | |
|----|----|
|`float cos(float radians)`| returns float based on radians.|
|`float cosDeg(float deg)`| returns float based on degress.|
|`float sin(float radians)`| returns sin based on radians.|
|`float sinDeg(float deg)`| returns sin based on degrees.|
|`int ceil(float value)`| returns ceiling given float value.|
|`int floor(float value)`| returns floor given float value.|
|`int randInt(int range)`| returns a random integer based on given integer range.|
|`int randInt(int start, int end)`| returns a random integer based on a start and end integer range.|
|`float randFloat(float range)`| returns a random float based on a float range.|
|`float randFloat(float start, float end)`| returns a random float based on a start and end float range.|

## input handling
#### Note: All input to `key(String key)` method must be a String in the Start Case (initial letter capitalized) otherwise true will be returned regardless. 
#### Button enum for easier reference
```
BTN {
        X,
        A,
        B,
        Y,
        LEFT_BUMPER,
        RIGHT_BUMPER,
        SELECT,
        START,
        UP,
        RIGHT,
        DOWN,
        LEFT
}
```
To use the enum, just pass it into any method asking for an `int` for a button ID:
```Java
if ( button(BTN.UP)) { doSomething() } 
```


| Input API | |
|----|----|
|`boolean button(int button)` |Returns true or false if the given button ID is pressed for a single controller.|
|`boolean button(int button, int player)`| Returns true or false if the given button ID is pressed for the given player (0 or 1).|
|`boolean getButton(int code)` | Returns the state of a button given the controller ID. Not recommended for public games as users can use their own controllers with completely different mappings.| 
|`boolean key(String key)`| Returns true or false if the given keyboard key is pressed. This polls continuously so is good for player controls. Examples: `X, Z, Enter, Space, Left, Right, Up, Down`  |
|`boolean keyPress(String key)`| Returns true or false if the given keyboard key is pressed. Checks one time, best used for menus or non-continuous polling. Examples: `X, Z, Enter, Space, Left, Right, Up, Down`  |
|`boolean mouseClick(int button)`| Returns true or false if a given button is pressed. ID's: Left = 0, Right = 1, Middle = 2|
|`float mouseX()`| Returns the X position of the mouse|
|`float mouseY()`| Returns the Y position of the mouse|
|`@Override public boolean keyDown(int keyCode)` |Override this method to receive an event if a key is pressed down.|
|`@Override public boolean keyUp(int keyCode)` |Override this method to receive an event if a key is released.|
|`@Override public boolean keyTyped(char character)`| Override this method to receive an event of which character is typed on a keyboard.|
|`@Override public boolean touchDown(int screenX, int screenY, int pointer, int button)`||
|`@Override public boolean touchUp(int screenX, int screenY, int pointer, int button)`||
|`@Override public boolean touchDragged(int screenX, int screenY, int pointer)`||
|`@Override public boolean mouseMoved(int screenX, int screenY)`||
|`@Override public boolean scrolled(int amount)` ||




## Experimental 

| Experimental API | |
|----|----|
|`void clip(float x, float y, float w, float h)`| Clips the view to a given x,y coordinate and a given width and height |
|`void clip()` | Removes any set clip |
|`void tint(int color) `| Sets the tint color for all drawing operations.|
|`void tint()` | Removes any tint|
|`boolean collides(float x1, float y1, float w1, float h1, float x2, float y2, float w2, float h2)`|A convenience method for AABB collision detection|
|`boolean collides(float[] a, float[] b)`|Same as above but taking in two arrays of points instead of individual points|
|`boolean point(float x, float y, float x2, float y2, float w2, float h2)`|Point collision detection. Especially helpful for mouse click detection on buttons or other UI elements|
|`Object compile(String path)`|Compiles a given file by path+name. Example: `compile("lib/Helper")` will return an instance of class Helper.groovy |
|`void compile(String path, String out)`|Compiles a directory into an output directory. Example: `compile("lib", "out")` will compile the groovy source files in the `lib` directory into the `out` directory|
|`Object eval(String code)`|Will evaluate code passed in as a String. Example: `int x = eval("2+5")` will evaluate and set `x` to 7|
|`Object eval(String code, int opt)`|opt 0 will do the same as above, opt 1 will attempt to compile a given file|
|`void loadLib(String path)`|Will load a directory of classes into memory. Useful for loading plugins outside of the `Code` directory.|
|`Object newInstance(String name)`|After using `loadLib` you can use this to instantiate an object from a given class name.|