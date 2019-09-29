# Leikr Overrides

## Version 0.0.12

Leikr contains a number of methods that are meant to be Overridden in order to provide the custom functionality desired for the game or program.

Some of these methods are for Input handling, and others are for core functionality relating to the game-loop.

|Core Game Overrides || 
|----|----|
|`void create()`| Run once at the beginning of the games construction. Good for loading images and initializing game variables.|
|`void update(float delta)`| Useful for updating variables outside of the render loop. |
|`void render()`| The point for rendering to the screen| 
|`void onPause()` |When the game is paused, this can be used to detect that event and do an action.|
|`void onResume()`|Called when a user returns to the game after a pause event.|

#### Input overrides see [[Input: Controller, Keyboard and Mouse]]