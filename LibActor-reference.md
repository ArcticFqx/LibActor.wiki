# Notes
Lua files will be referred to as a package in this function reference.  
Package `lua.main` refers to `lua/main.lua` in your chart folder.


# Lua reference

## [libactor.Require('path')](#libactorrequire--string-path-)
Loads and executes the package given by the path.  
It uses the chart folder as the root path.  
The format can be in either `folder.file` or `folder/file`, both works.  
The result of the execution is cached, any subsequent calls to `libactor.Require` will return the cached results.  
```lua
libactor.Require("library")
local results = libactor.Require("somefolder.otherlibrary")
```

# XML reference

## [libactor](#libactor)
Available as a convenience function.  
Hides the actor and puts the actor to sleep forever.  
You want to do this to keep all other actors in your XML alive throughout the duration of your modded chart.
```xml
<!-- "I may be sleeping, but I preserve the world." ~TaroNuke -->
<Layer InitCommand="%libactor" />
```

## [libactor.Init](#libactorinit)
Runs the `Init` function in the package referred to by the `Name` parameter.  
Unless you return `false`, it will also auto enable `UpdateCommand` if an `Update` function is available.
```xml
<Layer 
    Name="lua.main" 
    InitCommand="%libactor.Init" 
/>
```

## [libactor.Update](#libactorupdate)
Runs the Update function in the package referred to by the `Name` parameter.  
It will keep running UpdateCommand indefinitely. Please note that you can also stop the command earlier by returning *false* inside it.  
```xml
<Layer 
    Name="lua.main" 
    OnUpdate="%libactor.Update" 
/>
```

## [libactor.On*Anything*](#libactoronanything)
Will run the function given by your own `On<Anything>` command.  
For example, if you give the command `OnHello`, it will run the function `Hello` in the current package.  
This works for both Commands and Messages.
```xml
<!-- Notice how we can call OnInit without the side effects of libactor.Init -->
<Layer 
    Name="lua.main"
    InitCommand="%libactor.OnInit"
    WalkCommand="%libactor.OnWalk"
    SignalMessageCommand="%libactor.OnSignal"
/>
```

## [libactor.On.*Anything*['path']](#libactoronanythingpath)
Same as the above, but with a redirect to another package, even if the actor Name is different.  
For example, `libactor.On.Hello['lua.other']` will run function `Hello` in package `lua.other`.  
```xml
<Layer 
    Name="Steve"
    HelloCommand="%libactor.On.Hello['lua.other']"
/>
```

## [libactor.Check('path')](#libactorcheckpath)
Intended for the `Condition` parameter.  
Will load and run the function `Check` in the package given by the path.  
The function must return either true or false.  
```xml
<Layer Condition="libactor.Check('lua.main')" />
```

## [libactor.DevMode](#libactordevmode)
Enables DevMode.  
Intended for the `Condition` parameter of the main `ActorFrame`.  

It works internally by wrapping all its own functions inside an xpcall, which should prevent in most cases the game from crashing and just notify you that an error has happened. This will allow you to correct your error and just restart the song instead of having to restart the entire game. Look in the console/log to see what the error is.  

Remember to remove this flag once you release your chart.
```xml
<ActorFrame Condition="libactor.DevMode" >
    <!-- Your mods here -->
</ActorFrame>
```

## [libactor.Refresh](#libactorrefresh)
Intended for the `Condition` parameter of the main `ActorFrame`.  
Clears all libactor's internal caches.  
If you have just loaded libactor, you don't have to do this.  
```xml
<ActorFrame Condition="libactor.Refresh" >
    <!-- Your mods here -->
</ActorFrame>
```