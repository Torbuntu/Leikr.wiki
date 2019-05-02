# Custom Program Properties

In each program in the `Programs/` directory there should be a file called `program.properties`. This is used to set custom properties for the program. 

## Properties
`max_sprites` The default max sprites drawable at a single time is `120`. Overriding this property can extend that number all the way to a maximum of `2048`. Anything above `2048` will be dropped to the maximum number. 

`use_compiled` boolean value to tell the engine to load compiled code instead of compiling at runtime.

`compile_source` boolean value to tell the engine to compile the game code.

## Display Properties

### These properties are displayed on the Leikr Menu Selection screen.

`title` the title of the program

`type` the type of program (Game, Utility, Program, Demo)

`author` the author of the program

`engine` currently this is set by default to groovy, but when other engines are available (Jython, Jruby, Kotlin etc...) then this can be a way to show users the type of code used to make the program.

`players` a numerical value of how many players can use the program.

`about` this is a longer section explaining what it is the program does, or is.

## Experimental 
`use_script` (**Experimental**) boolean value for telling the engine to run from the GroovyScriptEngine instead of parsing the classes with the GroovyClassLoader. If the speed and stability is on par or better this will replace the class loader. [The code base is much cleaner for this method](https://github.com/Torbuntu/Leikr/blob/master/core/src/main/java/leikr/loaders/EngineLoader.java) compare the `getSourceEngine()` with `getScriptedEngine()`
