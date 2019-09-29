# Graphics: Raw Drawing, Images, Sprites, Text and Maps

## Version 0.0.12
#### For Colors API which is also part of the `Screen` object, see [[Colors]]

The Leikr `Screen` Object contains the API for graphics.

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