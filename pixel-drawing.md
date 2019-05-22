# Drawing with Pixels!

Leikr offers a really easy way to get going with drawing with pixels and shapes. This can be very fun for making doodles or abstract animations, particle fx, or even for outlining sprites and objects in the code for debugging! 

#### Note

Firstly, be aware that pixel drawing is an opt-in feature in Leikr. This is not activated by default. Simply because we don't need to have the infrastructure that runs these methods active if we aren't going to use them.

To opt-in to pixel and shape drawing simply run the `usePixels()` method in your main program's `create()` method.

```java
class MyGame extends leikr.Engine{
...
    void create(){
        usePixels()
    }
...
}
```

Once active, you now have access to using all of the [shape and pixel drawing methods.](https://github.com/Torbuntu/Leikr/wiki/API#shape-drawing)

The easiest method to use to get started drawing is the simple `pixel(int x, int y)` method. Doing exactly as you'd expect. It draws a single pixel at the given x and y coordinates. But before doing that, we need to select a color to draw with! That is where the `drawColor(int color)` method comes in. So lets first start by setting our [color](https://github.com/Torbuntu/Leikr/wiki/API#note-there-are-a-number-of-predefined-colors-with-int-ids-they-are-subject-to-change-in-later-versions)

```java
void render(){
    drawColor(2)
    pixel(120, 80)
}
```

I chose the color 2, which is red, then drew the pixel at around the middle of the screen. If we run this program, we should have results!

![](https://github.com/Torbuntu/Leikr/blob/master/GuideAssets/pixel_red.png?raw=true)

As exciting as this is, it literally isn't much to look at is it... Lets make it better. Firstly, there is an extended pixel method which takes a color int! So lets clean up and use that instead of the two separate methods. For brevity. 

```java
class MyGame extends leikr.Engine {

    void create(){
        usePixels()
    }
    void update(float delta){
        
    }
    void render(){	
        pixel(120, 80, 2)
    }	
}
```

So nice. Now, we should try some of the other methods! We have at our disposal rect, circle, triangle and line. Lets use each one and see what happens!

```java
class MyGame extends leikr.Engine {

    void create(){
        usePixels()
    }
    void update(float delta){        
    }
    void render(){	
	pixel(120, 80, 2)
		
	drawColor(2) //only pixel takes a color, so we set red for the following
	rect(10, 100, 45, 45)
	rect(60, 100, 45, 45, true) // full rect
		
	drawColor(9)
	circle(45, 20, 5)
	circle(60, 20, 5, true)
		
	drawColor(5)
	triangle(5, 5, 5, 35, 20, 5)
		
	drawColor(1)
	line(5, 50, 120, 55)
    }	
}
```

Running this gives some really fun results!

![](https://github.com/Torbuntu/Leikr/blob/master/GuideAssets/artwork.png?raw=true)

But this is still just drawing pictures. Lets try and make some movement! Lets make one of those two circle bounce a little. To do that, lets just make a y variable and a sy variable (for speed), and adjust them with some if statements.

```java
class MyGame extends leikr.Engine {

    int y, sy

    void create(){
    	y = 20
    	sy = 1
        usePixels()
    }
    void update(float delta){
        if(y >= 30 && sy == 1) sy = -1
        if(y <= 5 && sy == -1) sy = 1
        y += sy
    }
    void render(){	
	pixel(120, 80, 2)
		
	drawColor(2) //only pixel takes a color, so we set red for the following
	rect(10, 100, 45, 45)
	rect(60, 100, 45, 45, true) // full rect
		
	drawColor(9)
	circle(45, y, 5)
	circle(60, 20, 5, true)
		
	drawColor(5)
	triangle(5, 5, 5, 35, 20, 5)
		
	drawColor(1)
	line(5, 50, 120, 55)
    }	
}
```

Using the if statements, it should make the ball appear to go back and forth. Like bouncing!

![](https://github.com/Torbuntu/Leikr/blob/master/GuideAssets/smudge_circle.png?raw=true)

hm... That doesn't look right. But then again, it is doing what we said. The problem is that the screen isn't being cleaned every frame, so the circle keeps printing more and more! Thankfully we have a method to deal with this, called `clpx()` Dropping that at the beginning of our `render()` method will make sure the screen cleans up before new drawing each frame.

```java
class MyGame extends leikr.Engine {

    int y, sy

    void create(){
    	y = 20
    	sy = 1
        usePixels()
    }
    void update(float delta){
        if(y >= 30 && sy == 1) sy = -1
        if(y <= 5 && sy == -1) sy = 1
        y += sy
    }
    void render(){	
        clpx()
	pixel(120, 80, 2)
		
	drawColor(2) //only pixel takes a color, so we set red for the following
	rect(10, 100, 45, 45)
	rect(60, 100, 45, 45, true) // full rect
		
	drawColor(9)
	circle(45, y, 5)
	circle(60, 20, 5, true)
		
	drawColor(5)
	triangle(5, 5, 5, 35, 20, 5)
		
	drawColor(1)
	line(5, 50, 120, 55)
    }	
}
```

Now the circle bounces cleanly! 

![](https://github.com/Torbuntu/Leikr/blob/master/GuideAssets/bouncing_circle.gif?raw=true)

