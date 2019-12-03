# Simple Collision Detection Tutorial

## Leikr Version 0.0.15

#### Prerequisites 
A project with similar structure to this:
```
Collider/
..Code/Collider.groovy
```

Leikr makes [AABB](https://developer.mozilla.org/en-US/docs/Games/Techniques/2D_collision_detection) collision pretty simple with a built in method [collides](https://github.com/Torbuntu/Leikr/wiki/System)

It simply takes 8 parameters, the x,y coordinate value of two objects, and their width and height.

Let's start by creating our class and adding two objects to test this with. I'll simply call them `p1` and `p2`.

```Groovy
class Collider extends leikr.Engine{
    def p1, p2
}
```

Now lets make them a Groovy map so that we can store x,y,w,h values in each one of them.

```Groovy
    void create(){
        p1 = [x: 10, y:10, w:20, h:20]
        p2 = [x: 40, y:70, w:10, h:10]
    }
```

To be able to test if the `collides` method is working or not, it will be easiest to add some input so we can move one of our objects over the other. So in our update we will do that.

```Groovy
    void update(float delta){
    	if(key("Left")) p1.x--
    	if(key("Right")) p1.x++
    	if(key("Up")) p1.y--
    	if(key("Down")) p1.y++
    }
```

Pretty basic this time. Depending on an arrow key, our `p1` will move around the screen.

Now we can do our drawing, as well as use our `collides` method.

```Groovy
    void render(){	
    	
    	if(collides(p1.x, p1.y, p1.w, p1.h, p2.x, p2.y, p2.w, p2.h))fillRect(8, p1.x, p1.y, p1.w, p1.h)
    	else fillRect(10, p1.x, p1.y, p1.w, p1.h)
    	
    	fillRect(20, p2.x, p2.y, p2.w, p2.h)
    }
```

I put the `collides` inside of an if statement. This way, if `collides` returns `true` then we draw a filled rectangle that is red (using the color ID 8). Otherwise we draw the blue rectangle.

We then draw the other rectangle with a light blue. 

Now when you move the first box over the second, or even touch it, then the bigger blue box with turn red! 

That's about as basic as it can be.

`collides` is a pretty simple function and help reduce the need to write the AABB collision detection method manually for every game. Though, one still needs to write their own custom collision logic for more complex games than simple rectangles. But hopefully this can help get a start.

Final full code
```Groovy
class Collider extends leikr.Engine {

    def p1, p2
	
    void create(){
        p1 = [x: 10, y:10, w:20, h:20]
        p2 = [x: 40, y:70, w:10, h:10]
    }
    
    void update(float delta){
    	if(key("Left")) p1.x--
    	if(key("Right")) p1.x++
    	if(key("Up")) p1.y--
    	if(key("Down")) p1.y++
    }

    void render(){	
    	
    	if(collides(p1.x, p1.y, p1.w, p1.h, p2.x, p2.y, p2.w, p2.h))fillRect(8, p1.x, p1.y, p1.w, p1.h)
    	else fillRect(10, p1.x, p1.y, p1.w, p1.h)
    	
    	fillRect(20, p2.x, p2.y, p2.w, p2.h)
    }
}

```

Happy Hacking!