# Persistence With Aunotamations
Persistence in VL is designed to be usable in any class in any context. This allows for saving data anywhere and loading it at anytime.
## A Simple Config Object
To get started, create your persistent object and somewhere in it put a String field annotated with @PersistentPath
```java
@PersistentPath
public String path = "mypath.cfg";
```
Next, add the fields you'd like to save. In this example I will save a String.
```java
@Save
public String name = "Vicious";
```
Next, in the constructor, call Aunotamation.processObject(this).
```java
public Config(){
    Aunotamation.processObject(this);
}
```

In the current state, when "new Config()" is called, the Config object will automatically be loaded (if the file exists) and then saved. If you need to save or load the object again you can implement IPersistent which has built in save() and load() methods.

## A Simple Config Class

The Persistence system is much more flexible than just supporting object instances. You can also have Persistence objects for the .class object. Here is
the Config above saved as the .class instance rather than the object instance.

```java
@PersistentPath
public static String path = "mypath.cfg";

@Save
public static String name = "Vicious";

static {
    Aunotamation.processObject(Config.class);
}
```