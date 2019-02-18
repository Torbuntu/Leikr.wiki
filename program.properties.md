# Custom Program Properties

In each program in the `Programs/` directory there should be a file called `program.properties`. This is used to set custom properties for the program. 

## Properties
`max_sprites` The default max sprites drawable at a single time is `120`. Overriding this property can extend that number all the way to a maximum of `2048`. Anything above `2048` will be dropped to the maximum number. 

`compile_source` boolean value to tell the engine to compile the game code.

`use_compiled` boolean value to tell the engine to load compiled code instead of compiling at runtime.