# Snake Clone Tutorial

## Leikr Version 0.0.15

#### Prerequisites 

This tutorial assumes you completed the [Simple Platformer](https://github.com/Torbuntu/Leikr/wiki/Simple-Platformer) tutorial.

Start a new game folder with the following structure inside the Programs directory of Leikr:
```
SimplePlat/
../Audio/Sound/eat.wav
../Code/Snake.groovy
../Sprites/Sprites.png
../program.properties
```

Let's jump right into the code with this project.

Firstly we need to set up the [Boilerplate code](https://en.wikipedia.org/wiki/Boilerplate_code) of the game file.
```Groovy
class Snake extends leikr.Engine{

}
```