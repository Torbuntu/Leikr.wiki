# Leikr Overrides

## Version 0.0.17

Leikr contains a number of methods that are meant to be Overridden in order to provide the custom functionality desired for the game or program.

|Core Game Overrides || 
|----|----|
|`void create()`| Run once at the beginning of the games construction. Good for loading images and initializing game variables.|
|`void create(String[] args)`| Same as above but accepts arguments passed from the Terminal.|
|`void update()`|Updates game logic outside of rendering.|
|`void update(float delta)`| Same as above but has the game's delta value.|
|`void render()`| The point for rendering to the screen| 
|`void onPause()` |When the game is paused, this can be used to detect that event and do an action.|
|`void onResume()`|Called when a user returns to the game after a pause event.|

#### Input overrides see [[input]]