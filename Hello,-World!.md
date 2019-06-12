# Hello, World! A first program for Leikr.

On first boot, if your `Programs` directory is empty, you will be greeted with a pretty bare Menu Screen with only a single option (in the purple box).
![](https://github.com/Torbuntu/Leikr/blob/master/GuideAssets/new_game.png?raw=true)

The information window on the bottom displays some helpful info about the hilighted item:

* Title - The name of the selected program
* Author - Who wrote the program
* Type - What type of program, This is user selected but recommendations include `Game`, `Utility` or `Program` which is the default on a new template.
* Players - The number of players the program supports.
* Version - The version of the current program.

if you press the left or right arrow (or buttons if you have a [[controllers]] set up) the information window will slide to an `about` screen displaying more information describing the selected program.

![](https://github.com/Torbuntu/Leikr/blob/master/GuideAssets/about.png?raw=true)

The large image in the window on the right is just a graphic to show what the selected program looks like when run. In this case a simple giant `+` sign to get started.

Pressing `ENTER` will generate a new program, so lets do that and get started.

![](https://github.com/Torbuntu/Leikr/blob/master/GuideAssets/template_generated.png?raw=true)

Currently this screen displays a success message and the path to the newly generated program template. Typically on the path `/Programs/NewProgram/` (which will be inside of your Leikr directory wherever you have put that on your host machine). 

![](https://github.com/Torbuntu/Leikr/blob/master/GuideAssets/menu_populated.png?raw=true)

We now have a program! (hurray!) but if you run it, you'll only get a blank screen. Have no fear, this is because we haven't built anything yet! Just the scaffolding of a program. 
Navigating to `Programs/NewProgram/` we will see the newly crated directory structure with some starter files to get going. Lets just skip to the `Code` directory and find the file ending in `.groovy`. It is best to name this the same as the project you're working in, as well as the name of the class. So we will call it `NewProgram.groovy` and open it in the editor of your choice.
It should look like this:

![](https://github.com/Torbuntu/Leikr/blob/master/GuideAssets/main_groovy.png?raw=true)

Lets break this down. The first line is the initial creation of the program. 

```java
class NewProgram extends leikr.Engine {
...
}
```

This is what Leikr first reads when it tries to pull in the program. `class` is like an outer casing for the entire program. If you haven't learnt Object Oriented Programming yet then I recommend looking into that for better definitions on what a `class` is and does. For now, just know that it is the container of your program.

`extends leikr.Engine` This line is saying that your class is a part of the `leikr.Engine`, this is how Leikr knows that your program has access to the `leikr.Engine`'s API (methods for interacting with the system). 

```java
void create(){}
void update(float delta){}
void render(){}
```

These 3 methods are the main part of the Leikr engine. Everything you do that you want to interact with the Engine will go through these 3 methods (pretty much). 
`void` just means that these methods do not return a value. They just do their business and move on. So we will skip talking about that.

## `create()` 
This method runs one time at the start of your program. This is where you'll initialize variables and activate features (like [[pixel drawing]]) 

## `update(float delta)` 
This method  is used to update business logic and do complex algorithmic work. You typically don't want to do that sort of thing on the screen, because that'll tend to be slow. `float delta` the delta variable, a float value (meaning it has a decimal place) is used almost as a timer. We will get into that more later)

## `render()` 
This, as the name implies, renders everything to the screen. Since this is a Hello, World! tutorial, we will start here.
A handful of the API will only work when run in the `render()` method. This is because they interact with the internal Leikr Graphics system. 

## Finally, lets print Hello to the world!

Inside your render method, to print text simply use the `text()` method as such:

```java
void render() {
    text("Hello, World!", 60, 80, 1)
}
```
Once this is in your code, save, and then in Leikr select your `NewProgram` and press `ENTER` after loading everything up (the first time always takes a little longer) you should see our beautiful program.

![](https://github.com/Torbuntu/Leikr/blob/master/GuideAssets/hello_world.png?raw=true)

To find the full list of methods you should head to the [[API]] page. Or check out the other guides to learn more about using Leikr!

