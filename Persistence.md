# JSONFile
This is a simple class that you can extend to save and load data in a JSON file. These are intended to be human readable.

## Example
Let's create a simple JSON config. To do so we need just one class like this one:
```java
class Config extends JSONFile{
    public Config(){
        super(PATHSTRING);
        Aunotamation.processObject(this);
    }
}
```
You've likely noticed the Aunotamation call. This is essential. To add an attribute all we need now is to declare it as such:
```java
   @Save
   public PersistentAttribute<Boolean> debug = new PersistentAttribute("debug",Boolean.class,true);  
```
Now when the file is saved, a file like this one will be generated:
```
debug = true
```
### Inner Maps
Sometimes creating an inner JSONMap may be necessary, lets assume we want to save an x,y coordinate. Here's how it would be done with an inner map.
```java
@Save
public PersistentAttribute<JSONMap> coords = new PersistentAttribute("coords",JSONMap.class, new JSONMap());

public Config(){
     super(PATHSTRING);
     Aunotamation.processObject(this);
     coords.get().put("x",0);
     coords.get().put("y",0);
}
```
When saved it will look like this:
```
coords = {
   x = 0
   y = 0
}
```

# @Save
@Save is the Aunotamation Annotation provided for Persistence. When a persistent attribute is labelled with it, that attribute will be saved to and loaded from JSON files.

It has two parameters:
description: Adds a comment when written to file.
parent: The name of another PersistentAttribute which this attribute should appear under.

Here's an example with two attributes with some of the @Save parameters filled.
```java
@Save(description = "Should debug logging be enabled.")
public PersistentAttribute<Boolean> debug = new PersistentAttribute("Debug",Boolean.class,true);

@Save(description = "Should 404 errors be logged.", parent = "Debug")
public PersistentAttribute<Boolean> error404 = new PersistentAttribute("Error404",Boolean.class,true);
```
When saved the file will look like this:
```
#Should debug logging be enabled.
Debug = true
    #Should 04 errors be logged.
    Error404 = true
```
This has no effect code wise and is intended to improve readability of user accessible files. This file specifically implies that Error404 will only be active if Error404 and Debug are set to true.

