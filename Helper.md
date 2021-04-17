# Leikr Helper API

## Version 0.0.17

|API||
|----|----|
|`int getUsedSprites()`|Returns how many sprite draw calls have been made. The maximum is 128.|
|`void loadSpriteSheet(String name)`|Loads a spritesheet from another package in the Programs directory.|
|`void loadProgram(String name)`|Loads another program from the Programs directory, closing the current running program.|
|`void setFont(String path, int spacing, int width, int height)`|Sets a custom font for your program.|
|`String getProgramPath()`|Returns the path to the Programs directory.|
|`String getDataPath()`|Returns the path to the Data directory.|
|`int FPS()`|Returns the current FPS as an integer.|
|`void pause()`|Pauses the game|
|`void pause(boolean shouldPause)`|Pauses running program based on a variable.|