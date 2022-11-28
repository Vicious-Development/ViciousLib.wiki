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
You've likely noticed the [Aunotamation](https://github.com/Vicious-MCModding/ViciousLib/wiki/Annotation-Automations#aunotamations) call. This is essential. To add an attribute all we need now is to declare it as such:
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
### Cursed Parsing
The JSON parser supports only JSONMaps, Strings, Bytes, Shorts, Integers, Longs, Floats, Doubles, and Booleans. Due to this, we are able to allow some very illegal syntax.

The parser will only ignore illegal syntax if the PersistentValue$softAs(Class<?> desiredType) is called. 
As an example, consider the mistype 'treu'. Any strict parser would consider this as invalid syntax, calling PersistentValue$get() will return a String and calling PersistentValue$as(Boolean.class) will throw a ClassCastException because the parser read it as a String rather than a Boolean. Calling PersistentValue$softAs(Boolean.class) will return true and when the value is saved, it will be saved as "true", the mistype corrected.

What is actually going on here is softAs is reparsing 'treu' with a much more lenient parser. In this case it will return true if a 't' is in the original string. If the user intended to write false, then its really their fault at this point.

This works with all supported values except JSONMaps which must start with { and end with }

Here's some cursed conversions:
```
1.0 softAs(Integer) = 1
1.2032.49340123.43 softAs(Double) = 1.20324934012343
t softAs(Boolean) = true
tf softAs(Boolean) = true
f softAs(Boolean) = false
```

# @Save
@Save is the [Aunotamation](https://github.com/Vicious-MCModding/ViciousLib/wiki/Annotation-Automations#aunotamations) Annotation provided for Persistence. When a persistent attribute is labelled with it, that attribute will be saved to and loaded from JSON files.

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

## SpyableAttribute
This is a type of persistent attribute that sends a SpyableAttribute.Update event when it changes its value. It is an implementation of an [InstanceEventBroadcaster](https://github.com/Vicious-MCModding/ViciousLib/wiki/Event-Broadcasting#instanceeventbroadcaster).