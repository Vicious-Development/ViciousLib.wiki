# JSONFile
This is a simple class that you can extend to save and load data in a JSON file. These are intended to be human readable.

### Example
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
