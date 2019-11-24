# Leikr System API

## Version 0.0.15

The Leikr System object `lSystem` contains an advanced system API as well as methods for maths operations.

|Maths Utils | |
|----|----|
|`float cos(radians)`||
|`float cosDeg(degrees)`||
|`float sin(radians)`||
|`float sinDeg(degrees)`||
|`float ceil(val)`||
|`float floor(val)`||
|`int randInt(range)`||
|`int randInt(start, end)`||
|`float randFloat(range)`||
|`float randFloat(start, end)`||
|`int round(number)`||

|System||
|----|----|
|`void loadProgram(String name)`|Loads a program by the given name|
|`void setFont(String path, int spacing, int width, int height)`| Sets the Leikr font to a custom font.|


|Experimental||
|----|----|
|`void loadSpriteSheet(sheetName)`||
|`boolean collides(x1, y1, w1, h1, x2, y2, w2, h2`||
|`boolean collides(a[], b[])`||
|`boolean point(x, y, x2, y2, w, h)`||
|`Object compile(path)`||
|`void compile(path, output)`||
|`Object eval(code)`||
|`Object parse(code)`||
|`void loadLib(path)`||
|`Object newInstance(name)`||