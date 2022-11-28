# Broadcasting
In Vicious Lib any object can be broadcasted as an event by using: ViciousEventBroadcaster.send(object)
When an event is broadcasted in this way, all registered event interceptors will receive it and process it accordingly.

# @GlobalInterceptor
Events sent to the ViciousEventBroadcaster can be received by objects using the annotation @GlobalInterceptor.
```java
class MyInterceptor{
      @GlobalInterceptor
      public static void onExample(ExampleEvent e){
           //do something
      }
}
//In an initializer method:
Aunotamation.processObject(MyInterceptor.class)
```
If your method is not static, the event interceptor object can be registered using Aunotamation.processObject(new MyInterceptor())

# @LocalInterceptor

There is also another type of interceptor @LocalInterceptor which acts differently from the global one. LocalInterceptors take in a string representing the name of a Field which is an InstanceEventBroadcaster. These event broadcasters are intended to only be used to broadcast local events to local interceptors. Here's an example

```java
class Broadcaster implements InstanceEventBroadcaster{
      InterceptorMap map = new InterceptorMap();
      public InterceptorMap getMap(){
            return map;
      }
      public void changeSomething(){
            send(new ChangeSomethingEvent())
      }
}

class BroadcasterListener{
      Broadcaster broadcaster = new Broadcaster();

      public BroadcasterListener(){
            Aunotamation.processObject(this)
      }
      @LocalInterceptor("broadcaster")
      public void onSomethingChanged(ChangeSomethingEvent event){
           //do something
      }
}
```
There is also a reverse annotation @BroadcastTo which can be placed on the InstanceEventBroadcaster Field and takes in strings of methods that should be called when the broadcaster dispatches an event of that method's type. In the example above the field Broadcaster broadcaster would be annotated with @BroadcastTo("onSomethingChanged") onSomethingChanged will not be annotated any more.

The real value of this is that you can create local interceptors for many different types of events. This lessens the amount of code required to make very simple classes which broadcast multiple types of changes to listeners. 

# MainEntry and ViciousJarLoader
MainEntry is a special type of GlobalInterceptor which allows VJL to instantiate Main class instances.
```java
class ModMain{
      @MainEntry
      public ModMain(InitializationEvent ev){
           //Do stuff.
      }
}
```
In order for VJL to locate a MainEntry class, a mainentry.info file must be present in the jar and must contain one line with the canonical class name of the main class.

To attempt loading ViciousJars (just a .jar with a mainentry.info file in it) simply provide the directory path of where you expect jars will be. A good example being the mods folder in a minecraft folder.