# Broadcasting
In Vicious Lib any object can be broadcasted as an event by using: ViciousEventBroadcaster.send(object)
When an event is broadcasted in this way, all registered event interceptors will receive it and process it accordingly.

# @GlobalInterceptor
Events sent to the ViciousEventBroadcaster can be received by objects using the [Aunotamation](https://github.com/Vicious-MCModding/ViciousLib/wiki/Annotation-Automations#aunotamations) @GlobalInterceptor.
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

# Local Event Broadcasting
Sometimes you just want to send a notification to a listening object. Commonly this would be done by storing a list of listeners in an object and then cycling through them to notify them all. The only thing wrong with this approach is that having more than one update message requires multiple different lists of listeners to handle them all. This is where Local Broadcasting comes into play.

## InstanceEventBroadcaster
InstanceEventBroadcaster is an interface that automates the tedium of creating these notification methods. Here's an example broadcaster.
```java
public class ViciousEventBroadcaster implements InstanceEventBroadcaster {
    private final InterceptorMap globalInterceptors = new InterceptorMap();
    private static final ViciousEventBroadcaster INSTANCE = new ViciousEventBroadcaster();
    public static ViciousEventBroadcaster get(){
        return INSTANCE;
    }
    private ViciousEventBroadcaster(){}
    @Override
    public InterceptorMap getMap() {
        return globalInterceptors;
    }
}
```
Surprise! Turns out the global broadcaster is actually an InstanceEventBroadcaster. Anyways, Creating one of these is very simple. You just need to implement the getMap() method and store an InterceptorMap. Then sending your events just requires using instance.send(eventObject).

## @LocalInterceptor and @BroadcastTo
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

# Provided Event Classes
## VEvent
Simple. Stores whether or not the event has happened or is about to happen. Pre-events can be cancelled although some events may be unaffected by cancellation.
## VEventReturns
Extension of VEvent. Interceptor methods which receive this event are able to return objects. [@MainEntry](https://github.com/Vicious-MCModding/ViciousLib/wiki/Event-Broadcasting#mainentry-and-viciousjarloader) is actually an extension of GlobalInterceptor which requires an object be returned.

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