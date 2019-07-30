# Leikr supports Keyboard, Mouse and USB Gamepad Controllers

|Input System Objects||
|----|----|
|`keyboard`| This object can be passed to non main classes to get the keyboard input methods.|
|`mouse`| This object can be passed to non main classes to get the mouse input methods.|
|`controllerA`, `controllerB`|Controller objects for getting controller input in non main classes.|


## input handling
#### Note: All input to `key(String key)` method must be a String in the Start Case (initial letter capitalized) otherwise true will be returned regardless. 

To use the button names, just pass it into any method asking for a String for a button ID:
```Java
if ( button("UP")) { doSomething() } 
```


Setting a controller on a non-main program page is not highly recommended, but it is possible! 
```Java
import com.badlogic.gdx.controllers.*//top of file

//best inside create()
void create(){
    controllerA.setController(new ControllerAdapter(){
        @Override public boolean buttonDown(Controller button, int btnId){
            println ("button $btnId pressed")
        }
    })
}
```

| Input API | |
|----|----|
|`boolean button(int button)` |Returns true or false if the given button ID is pressed for a single controller.|
|`boolean button(int button, int player)`| Returns true or false if the given button ID is pressed for the given player (0 or 1).|
|`int btnCode(String button)`|Returns the integer ID of the button passed in as String: `btnCode("A")` |
|`String btnName(int id)`|Returns the String name of the button given the ID value.|
|`void setController(ControllerAdapter adap)`|For finer control of the gamepads, this can be used to set a global listener to override methods such as buttonDown and buttonUp of the Mini2Dx system. Similar to the overrides for the keyboard below. |
|`int horizontalAxis()`|Returns the integer ID of the horizontal axis of the d-pad mapping|
|`int verticalAxis()`| Returns the integer ID of the vertical axis of the d-pad mapping|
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
|`public boolean buttonDown(Controller controller, int buttonIndex)` ||
|`public boolean buttonUp(Controller controller, int buttonIndex) `||
|`public boolean axisMoved(Controller controller, int axisIndex, float value) `||