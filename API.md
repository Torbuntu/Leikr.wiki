# Leikr Engine API

## custom prop functions
`int getUsedSprites() `

   
## Helper methods
`void FPS()` 


## Image methods
`void loadImages() `

`void image(String name, float x, float y)`

`void image(String name, float x, float y, float w, float h)`

`void image(String name, float x, float y, float w, float h, boolean flipv)`


## Map methods
`void loadMap(String map)`

`void map()`

`void map(int x, int y)`

`void map(int x, int y, int layer)`

`void map(int x, int y, int sx, int sy, int w, int h)`

`void map(int x, int y, int sx, int sy, int w, int h, int layer)`

`int mapGet(float x, float y)`

`void mapSet(float x, float y, int id)`

`int getMapHeight()`

`int getMapWidth()`

## start color methods
`void drawColor(int color)`

`void drawColor(float r, float gr, float b)`

`void bgColor(int color)`

`void bgColor(float r, float gr, float b)`

`void bgColor(float[] color)`

## text methods
`void text(String text, float x, float y, int color)`

`void text(String text, float x, float y, float[] color)`

`void text(String text, float x, float y, float width, int color)`

`void text(String text, float x, float y, float width, float[] color)`

## sprites

#### the |16|32|64| are optional variations of the same methods. Example: sprite(0,0,0) can also be sprite16(0,0,0)
`void sprite|16|32|64|(int id, float x, float y)`

`void sprite|16|32|64|(int id, float x, float y, float degr)`

`void sprite|16|32|64|(int id, float x, float y, boolean clockwise)`

`void sprite|16|32|64|(int id, float x, float y, boolean flipX, boolean flipY)`

## shape drawing 
`void rect(float x, float y, float w, float h)`

`void rect(float x, float y, float w, float h, boolean fill)`

`void circle(float x, float y, float r)`

`void circle(float x, float y, float r, boolean fill)`

`void triangle(float x1, float y1, float x2, float y2, float x3, float y3)`

`void triangle(float x1, float y1, float x2, float y2, float x3, float y3, boolean fill)`

`void line(float x1, float y1, float x2, float y2)`

## Audio handling
`void sfx(String name)`

`void sfx(String name, float vol, float pit, float pan)`

`void music(String name)`

`void music(String name, boolean loop)`

`void stopAllMusic()`

`void stopMusic(String fileName)`


## input handling
`boolean button(int button)`

`boolean button(int button, int player)`

`boolean key(String key)`

`@Override public boolean keyDown(int keyCode)`

`@Override public boolean keyUp(int keyCode)`

`@Override public boolean keyTyped(char character)`

`@Override public boolean touchDown(int screenX, int screenY, int pointer, int button)`

`@Override public boolean touchUp(int screenX, int screenY, int pointer, int button)`

`@Override public boolean touchDragged(int screenX, int screenY, int pointer)`

`@Override public boolean mouseMoved(int screenX, int screenY)`

`@Override public boolean scrolled(int amount)` 
