# Persistence With Aunotamations
Persistence in VL is designed to be usable in any class in any context. This allows for saving data anywhere and loading it at anytime.
## Default Supported Data Types.
* All Primitives (byte,short,int,long,float,double,boolean)
* Strings
* [Any objects extending Map and Collection storing supported data types.](https://github.com/Vicious-MCModding/ViciousLib/wiki/Persistence#saving-maps-and-arrays)
* [Adding Support for Other Types](https://github.com/Vicious-MCModding/ViciousLib/wiki/Persistence#adding-serialization-support-for-other-object-types)

## A Simple Config Object
To get started, create your persistent object and somewhere in it put a String field annotated with [@PersistentPath](https://github.com/Vicious-MCModding/ViciousLib/blob/main/src/main/java/com/vicious/viciouslib/persistence/storage/aunotamations/PersistentPath.java)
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

In the current state, when "new Config()" is called, the Config object will automatically be loaded (if the file exists) and then saved. If you need to save or load the object again you can implement [IPersistent](https://github.com/Vicious-MCModding/ViciousLib/blob/main/src/main/java/com/vicious/viciouslib/persistence/IPersistent.java) which has built in save() and load() methods.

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

## Descriptions and Names
You can give saved fields custom names and descriptions. If a name is not provided then the field name will be used.

```java
@Save(value = "Name", description = "The name of our application")
public static String name = "Vicious";
```
## Persistence Inheritance
If you extend a class that has savable fields, then the child class will also save the fields. This also applies to fields in the static context. If a class. If a super class has an [@PersistentPath](https://github.com/Vicious-MCModding/ViciousLib/blob/main/src/main/java/com/vicious/viciouslib/persistence/storage/aunotamations/PersistentPath.java) field, it will be used unless the child has an [@PersistentPath](https://github.com/Vicious-MCModding/ViciousLib/blob/main/src/main/java/com/vicious/viciouslib/persistence/storage/aunotamations/PersistentPath.java) field of its own.

## Saving Maps and Arrays
Saving maps and arrays can be done in two ways, although both have benefits and caveats.

### Saving interface extenders
Any object extending Map or Collection can be saved with one extra annotation.

```java
@Save
@Typing(int.class)
public List<Integer> nums = new ArrayList<>();

@Save
@Typing(String.class,int.class)
public Map<String,Integer> numMap = new HashMap<>();
```
When loading the data, the handler will use the classes provided in typing to cast. If typing is not provided, casting will fail.
This has the caveat of slowing down loading as **all** the data in the map will need to be parsed during the loading process for casting to happen.
The benefit being that you can hard type the data saved.

### Saving via built in VSONMaps and VSONArrays
The persistence system has built in data structures for maps and arrays that are type-inspecific. 

VSONArray is just an extension of ArrayList, however it stores VSONValues rather than objects.
VSONMap is just an extension of a HashMap, however it maps Strings to VSONValues.
VSONValues store objects and allow casting between types using as(Class) and softAs(Class), With as() requiring the current object stored to be castable to the class provided and softAs() requiring that the object stored either be of the class provided or string representable as the class provided.

Example getting an int from a VSONMap.
```java
@Save
public VSONMap map = new VSONMap();

VSONValue val = map.get("key");
int i = val.softAs(int.class);
```

The benefit of using VSON variants of maps and arrays is that objects will not be casted on load and instead will be casted when softAs() is called the first. This tends to reduce the load time by only parsing the value when necessary. These data structures also don't enforce typing during load, which could cause potential issues post load when a value requires typing.
All you really lose is convenience which is why alternatives are available.

## Nested Persistence
I think this feature can be best explained with an example.
Say we have a class.
```java
class User{
    @Save
    public int name = null;
    @Save
    public int pass = null;
    public User(){
        Aunotamation.processObject(this);
    }
    ...
}
```
As you can tell, this class is missing an @PersistentPath field, which is intentional. User can still be represented as a map of values which means that we can store a list of them in another class.
```java
class UserDatabase{
    @PersistentPath
    public static String path = "users/userdatabase.txt"
    @Typing(User.class)
    @Save
    public static Set<User> users = new HashSet();
    
    static{
        Aunotamamtion.processObject(this);
    }
}
```
Using such an architecture will work, with all the users being converted to maps and then stored in the users list in file.

## Adding serialization support for other Object types.
Serialization takes place in the [SerializationHandler](https://github.com/Vicious-MCModding/ViciousLib/blob/main/src/main/java/com/vicious/viciouslib/persistence/vson/SerializationHandler.java). You can register support for a class by calling [.registerHandler](https://github.com/Vicious-MCModding/ViciousLib/blob/ea79f5310392eac017e5a97129f10478c84ae388/src/main/java/com/vicious/viciouslib/persistence/vson/SerializationHandler.java#L97)
Example of adding support for a 2D Vector
```java
SerializationHandler.registerHandler(Vector2I.class,(str)->{
   //Deserializer
   return Vector2I.fromString(str);
}, vec->{
   //Serializer
   vec.toString();
});
```
## Other Aunotamations
@OnChanged
Putting this on a method will call the method anytime the a saved value is loaded from file.

@LoadOnly
Putting this on a persistent class will not save the class if the file already exists. If it does not exist the file will be created and saved.
## User-Friendliness
To reduce human error, deserialization is designed to be very lenient. This is a list of all measures in place.
* Booleans are True only if the string contains 't' (ignoring case). Anything without is false.
* Numbers such as 1.01.12.323.23 will be converted to valid numbers depending on the data type.
* Strings can be written with or without quotation marks, although they will always be saved with.