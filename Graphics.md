# Graphics: Raw Drawing, Images, Sprites, Text and Maps

## Version 0.0.13

The Leikr display resolution is limited to 240x160. While the system provides 34 indexed palette colors, there is no actual restriction on colors that Leikr can display either via loaded images or by supplying an RGB value to a drawing method.

#### For Colors API which is also part of the `Screen` object, see [[Colors]]

The Leikr `lScreen` Object contains the API for graphics.

#### params in [] are optional

|Raw Drawing||
|----|----|
|`void drawPixel(color, x, y)`||
|`void drawRect(x, y, w, h)`||
|`void fillRect(x, y, w, h)`||
|`void drawLineSegment(x1, y1, x2, y2)`||

|Images||
|----|----|
|`void loadImages()`||
|`void drawTexture(name, x, y)`||
|`void drawTexture(name, x, y, w, y)`||
|`void drawTexture(name, x, y, w, y, flipv)`||

|Sprites||
|----|----|
|`void sprite(id, x, y, [size])`||
|`void sprite(id, rotation, x, y, [size])`||
|`void sprite(id, x, y, flipX, flipY, [size])`||
|`void spriteSc(id, x, y, scale)`||
|`void spriteSc(id, x, y, scaleX, scaleY`||
|`void spriteSc(id, x, y, scaleX, scaleY, flipX, flipY`||

|Text||
|----|----|
|`void drawString( text,  x,  y, int color)`||
|`void drawString( text,  x,  y, String color)`||
|`void drawString( text,  x,  y,  width, int color)`||
|`void drawString( text,  x,  y,  width, String color)`||
|`void drawString( text,  x,  y,  width, int align, int color)`||
|`void drawString( text,  x,  y,  width, int align, String color)`||

|Maps | |
|----|----|
|`void loadMap(map)`||
|`void drawMap()`||
|`void drawMap(x, y)`||
|`void drawMap(x, y, int layer)`||
|`void drawMap(x, y, sx, sy, w, h)`||
|`void drawMap(x, y, sx, sy, w, h, int layer)`||
|`int getMapTileId(x, y)`||
|`void setMapTile(x, y, int id)`||
|`void removeMapTile(x, y)`||
|`int getMapHeight()`||
|`int getMapWidth()`||

|Other||
|----|----|
|`void setClip( x,  y,  w,  h)`||
|`void removeClip()`||