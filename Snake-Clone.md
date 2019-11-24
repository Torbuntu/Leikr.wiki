# Snake Clone Tutorial

## Leikr Version 0.0.15

#### Prerequisites 

This tutorial assumes you completed the [Simple Platformer](https://github.com/Torbuntu/Leikr/wiki/Simple-Platformer) tutorial.

This is another tutorial translated from the excellent work done in the TIC-80 tutorials, this time following the [Snake Clone Tutorial](https://github.com/nesbox/TIC-80/wiki/Snake-Clone-tutorial)

Start a new game folder with the following structure inside the Programs directory of Leikr:
```
SimplePlat/
../Audio/Sound/eat.wav
../Code/Snake.groovy
../program.properties
```

# Audio
This game will use some audio for the "eating" sound whenever the Snake eats some food. You can be creative with this and make your own eat sound using whichever audio software you'd like, and export to 16-bit wav. Otherwise if you'd like to just find a sound to use, sites like [Open Game Art](https://opengameart.org/art-search-advanced?keys=eat&title=&field_art_tags_tid_op=or&field_art_tags_tid=&name=&field_art_type_tid%5B%5D=13&field_art_licenses_tid%5B%5D=17981&field_art_licenses_tid%5B%5D=2&field_art_licenses_tid%5B%5D=17982&field_art_licenses_tid%5B%5D=3&field_art_licenses_tid%5B%5D=6&field_art_licenses_tid%5B%5D=5&field_art_licenses_tid%5B%5D=10310&field_art_licenses_tid%5B%5D=4&field_art_licenses_tid%5B%5D=8&field_art_licenses_tid%5B%5D=7&sort_by=score&sort_order=DESC&items_per_page=24&Collection=) make it pretty easy to find work people share with the world (watch the licenses)

# Snake.groovy

Firstly we need to set up the [Boilerplate code](https://en.wikipedia.org/wiki/Boilerplate_code) of the game file.
```Groovy
class Snake extends leikr.Engine{

}
```

#### create()

In Leikr, the create() method is optional and can be omitted. Since this game is so simple in design, I will opt to just define my variables right away at beginning. This way when the program gets initializes through the default constructor, the variables will already be ready.

When we first start our program we are going to need to initialize the snake's body, and the initial placement of food. We can use a [Groovy Map](http://groovy-lang.org/syntax.html#_maps) for the player to make thing's very easy later on. We can also use the map for the food's x,y coordinates. 

```Groovy
def snake = [[x: 15, y: 8], [x: 16, y: 8], [x: 17, y: 8]]
def food = [x: 0, y: 0]
def score = 0, time = 0
```

Just like in the TIC-80 version, we are going to use a `dirs` variable to hold the directions we can move the snake. Using the Groovy maps again, this can actually be a little more readable too.

```Groovy
def dirs =[ 
    up:    [x:0,  y:-1], 
    down:  [x:0,  y:1], 
    left:  [x:-1, y:0], 
    right: [x:1,  y:0] 
]
```
What I really like about this is that now when we want to queue a direction using controls, we can call the direction based on the name itself in the map, instead of trying to use indexes. For example our next variable `dir` which is the direction the snake will go.
```Groovy
def dir = dirs.up
```
Yes, now `dir` equals `[x:0, y:-1]`. Pretty slick right?

Now our full initialization should look like this:
```Groovy
def snake = [[x: 15, y: 8], [x: 14, y: 8], [x: 13, y: 8]]
def food = [x: 0, y: 0]
def score=0, time=0
def dirs =[ up: [x: 0, y:-1], down: [x:0, y:1], left: [x:-1, y:0], right: [x:1, y:0] ]
def dir = dirs.up
def lastDir
```

#### update(float delta)

First we need to increment our `time` variable and collect the `head` and `neck` portions of the snake's body.
```Groovy
void update(float delta){
    time++
    def head = snake.getAt(-1)
    def neck = snake.getAt(-2)
}
```
So now we have our `head` which is the very last index of the snake's body and `neck` is a the element right before the head, obviously. We can use the [Groovy collections](http://groovy-lang.org/groovy-dev-kit.html#_working_with_collections) method `getAt(-1)` to get the last element in the list (using negative index. Awesome) 

Before we finish with the core update logic, we will be defining a few methods.
```Groovy
    boolean gotFood(head){
    	head == food
    }
    
    void setFood(){
    	food.x = randInt(0, 29)
    	food.y = randInt(0, 19)
    	snake.each{ i ->
    		if(food == i) setFood()
    	}
    }
```
The `gotFood(head)` method is our helper to check if the snake's head is on the same coordinate as the food. In Groovy we don't always have to explicitly use the `return` keyword. Our method has a return type of `boolean`, which is a [true or false](https://www.w3schools.com/java/java_booleans.asp) value, which means that the final line in the method will return a true or false. In this case, we are checking if the argument passed in, `head`, is equal to `food`. So if they are equal, it is the same as checking
```Groovy
if(head.x == food.x && head.y == food.y) return true
else return false
```
The next method `setFood()` is used to place a food item after the snake has eaten a food item. It starts by randomly assigning the x,y values to the `food` variable, then it checks if the food item is on any part occupied by the snake. If it is, it starts over with [recursion](https://en.wikipedia.org/wiki/Recursion_(computer_science))

Now the rest of our update.

To add a slight delay to the game, we only update the rest of the logic if `time%10==0`. So, essentially checking if `time` is divisible by 10. 
```Groovy
if(time%10 == 0){
    snake.add([x: head.x+dir.x, y: head.y+dir.y])
      
    if(!gotFood(head)) snake.remove(0)
    else {
      	score++
       	playSound("eat")
    	setFood()
    }
}
```

In this we are adding a new body piece to the end of the snake using our dir variable and the head position. Then we check if we got food. If not (note the `!`) then we remove the final piece of the snake. This makes it look like we are moving!

If the snake did pick up food, then we want to increment the score, play our eat sound, and set a new piece of food.

To finish up our update method, we will check for user input. We will simply use the keyboard arrow keys for this tutorial.

```Groovy
	lastDir = dir
        if(key("Up")) dir = dirs.up
        if(key("Down")) dir = dirs.down
        if(key("Left")) dir = dirs.left
        if(key("Right")) dir = dirs.right
        if(head.x+dir.x == neck.x && head.y+dir.y == neck.y) dir = lastDir
```
This is again why using a Groovy map with named members is so convenient. Depending on which key is pressed, we simply set the direction variable `dir` to the direction we want to go from the `dirs` map. At the end we are checking if the player is trying to reverse their direction. If this is the case, we just set it back to the previous direction, meaning no going backwards ;)


#### render()

Render is pretty straight forward since we aren't really doing a whole lot of drawing in this tutorial. We will start by setting the background color to black which clears the screen.

Then, for each element in the snake, we will draw a simple blue filled rectangle. Notice that we are multiplying the x,y coordinates by 8. This is because all of the positional maths have been using simple 1 based arithmetic. If we want this to be positioned correctly using the whole screen, we simply multiply by the scale 8. We do the same for the food item, which we use a filled red rectangle for.

Finally, we draw the score in the top left corner. Groovy has really awesome [String interpolation](https://en.wikipedia.org/wiki/String_interpolation) which means we can embed our variables directly into a String. More on Groovy Strings can be found [here](http://groovy-lang.org/syntax.html#all-strings). This comes in handy with doing the RGB string color methods in Leikr.

```Groovy
    void render(){
    	bgColor(6)
    	snake.each{i ->
    		fillRect(10, i.x*8, i.y*8, 8, 8)
    	}
    	fillRect(8, food.x*8, food.y*8, 8, 8)
    	
    	drawString(1, "$score", 0, 0)
    }
```

#### Final Full Code
```Groovy
class Snake extends leikr.Engine {
    def snake = [[x: 15, y: 8], [x: 14, y: 8], [x: 13, y: 8]]
    def food = [x: 0, y: 0]
    def score=0, time=0
    def dirs =[ up: [x: 0, y:-1], down: [x:0, y:1], left: [x:-1, y:0], right: [x:1, y:0] ]
    def dir = dirs.up
    def lastDir
    void update(float delta){
        time++
        
        def head = snake[(snake.size()-1)]
        def neck = snake[(snake.size()-2)]
        if(time%10 == 0){
            snake.add([x: head.x+dir.x, y: head.y+dir.y])
        	
            if(!gotFood(head)) snake.remove(0)
            else {
                score++
                playSound("eat")
                setFood()
            }
        }
        
        lastDir = dir
        if(key("Up")) dir = dirs.up
        if(key("Down")) dir = dirs.down
        if(key("Left")) dir = dirs.left
        if(key("Right")) dir = dirs.right
        if(head.x+dir.x == neck.x && head.y+dir.y == neck.y) dir = lastDir
    }
    
    void render(){
    	bgColor(6)
    	snake.each{i ->
            fillRect(10, i.x*8, i.y*8, 8, 8)
    	}
    	fillRect(8, food.x*8, food.y*8, 8, 8)
    	
    	drawString(1, "$score", 0, 0)
    }
    
    boolean gotFood(head){
    	head == food
    }
    
    void setFood(){
    	food.x = randInt(0, 29)
    	food.y = randInt(0, 19)
    	snake.each{ i ->
            if(food == i) setFood()
    	}
    }
}

```
Happy Hacking!