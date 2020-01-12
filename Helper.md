# Leikr Helper API

## Version 0.0.17

|API||
|----|----|
|`int getUsedSprites()`|Returns how many sprites have been used. Useful for determining how many sprite calls are left if you limit the number. The maximum calls to any sprite render method is 128.|
|`int FPS()`|Returns the current FPS as an integer.|
|`void pause()`|pauses the game|