# Preface
When people say that "Reflection is powerful" they really never touch the full extent of its power. Accessing private Fields is good and all but why would you not talk more about a hidden secret in the java language:

## Annotations
In Java, annotations are usually used to label the purpose of certain Methods, you've likely seen your IDE apply the @Override annotation which denotes an instance of a method being overridden in a child class or have used @FunctionalInterface on one of your lambda interfaces. Ultimately these annotations do nothing but make your code more legible and the highlight the purpose of what you have written.

But using Reflection it is possible to find AnnotatedElements and apply code on them. If you've ever touched Sponge Mixins you should be familiar with the @Mixin annotation. What the annotation allows the Mixin framework to do is figure out what class you'd like to apply your Mixin class to and then use ASM to apply your Mixin class to it. The convenience of the Mixin framework cannot be understated here. It has made ASM a human understandable language using the power of Java's annotation system. So I thought I'd create a framework for annotations. Introducing:

# Aunotamations
(The name is a combination of Automation and Annotation if you're wondering)

The purpose of Aunotamations is simple: provide a framework whereby annotation processors can be created and executed during runtime.

## Applying Aunotamations

Whenever you create an object with annotated elements that you intend to be processed you need to inform Aunotamations of your intent to process them.
To do so you need to call 
```java
Aunotamation.processObject(Object o).
```
Currently this is the only way to do so. Its very important that you understand that the Annotation Processors you create will only be ran if you call this method on your objects manually.

It is important you understand what can be provided to the processor.
1. Class objects: providing Class<?> objects will process the class itself. Any static elements will have their annotations fully processed.
2. Instance objects: providing instance objects will process the instance's elements. Any non-static elements will have their annotations fully processed.

## Benefits
1. Legibility: Annotations make code more legible.
2. Avoiding mistakes: Annotation Processors provide consistency in programming. Being explicit with your intent allows your intents to be achieved more often.
## Downsides
1. Complexity: Creating annotation processors requires an understanding of how Reflection works. You should be prepared to write bulky looking processors for otherwise simple things. I.E. initializing this value normally VS initializing it with an annotation processor.
```
public int i = 0;

@Initialize(0)
public int i;

Aunotamation.registerProcessor(new AnnotationProcessor<>(Initialize.class,Object.class) {
            @Override
            public void process(Object instance, AnnotatedElement anno) {
                if(anno instanceof Field f){
                    f.set(instance,f.getAnnotation(Initialize.class).value())
                }
            }
        });
```
Going overboard for simple processes is a rabbit hole many of us go down. Before writing a processor to do something very simple, consider whether the time to write it is worth it.

# Creating an Annotation Processor
## The Annotation itself
The first step to creating your annotation processor is to think, obviously. Figure out what your intent is and then write the processor to match your intent should be the order of operations you're going for. Of course what better way to state your intent than with an @interface?

In this example, our intent is to create an annotation that will automatically add an Annotated Element's value to a HashMap in its declaring instance. Lets call it:
```java
public interface @Add{
}
```
Now that we have the annotation, we need to insure it persists during runtime.
```java
@Retention(RetentionPolicy.RUNTIME)
public interface @Add{
}
```
Now, lets refer back to our intent, we want to automatically add an Annotated Element's value to a HashMap in its declaring instance, the only class Member capable of storing a value is a Field. So...
```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.FIELD)
public interface @Add{
}
```
Ok, so at the very least we've now guaranteed that our annotation will be where it needs to be during runtime. But we still aren't done with it. As stated before we need to be able to access the field in an instantiated object and it needs to be initialized. This is where the Aunotamation annotations come into play. 
```java
//For accessibility we add:
@ModifiedWith(Modifier.PUBLIC)
//and
@NotModifiedWith(Modifier.STATIC)
//Ensures the Field is initialized.
@RequireInitialized

@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.FIELD)
public interface @Add{
}
```
ModifiedWith and NotModified with are examples of "[Annotation Augmentations](https://github.com/Vicious-MCModding/ViciousLib/wiki/Annotation-Automations#annotation-augmentations)". Any annotation class annotated with @AnnotationAugmentation will be treated as such. There's still more we need to do here before we make the processor. We'll need an interface that can provide the HashMap to add our annotated. Field's value to. To do this simply create an interface like this one:
```java
public interface Mappable<K,V>{
    HashMap<K,V> getMap();
}
```
Now, lets add another augmentation so that @Add is only usable in classes implementing the interface:
```java
@ModifiedWith(Modifier.PUBLIC)
@NotModifiedWith(Modifier.STATIC)
@RequireInitialized
//Prohibits use outside of classes not implementing the interface.
@AllowedIn(Mappable.class)

@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.FIELD)
public interface @Add{
}
```
At this point the annotation creation process is complete. All that's left to do is create the processor and register it to the Aunotamation processor map.
```java
//The first class is the Annotation class, the second is the class type it is going to be ran on.
Aunotamation.registerProcessor(new AnnotationProcessor<>(Add.class,Mappable.class) {
            @Override
            public void process(Mappable mappable, AnnotatedElement anno) {
                //A cast also works since we know it will always be a Field being processed. This is just more legible.
                if(anno instanceof Field f){
                    //For the sake of this tutorial I will use the field name as a key. There are many different ways we could go about this though.
                    mappable.getMap().put(f.getName(),f.get(mappable))
                }
            }
        });
```
Now, once Aunotamation.processObject(mappable) is called on a mappable, any Fields annotated with @Add will be processed and added to the map!

# Annotation Augmentations
Aunotamation comes with many built-in annotation augmentations in the form of annotations. These annotations can only be applied to annotation classes themselves, and will be processed when the annotation is processed. They are:
* @AllowedIn({Class<?>}) - Annotations augmented with this annotation will only be permitted in subclasses of the class provided.
* @AnnotatedWith({Class<? extends Annotation>}) - Annotations augmented with this one will only be permitted on elements annotated with the provided annotation classes.
* @Conflicts({Class<? extends Annotation>}) - Basically the reverse of above.
* @ModifiedWith({int}) - Annotations augmented with this one will only be permitted on elements modified with the provided modifier integers.
* @NotModifiedWith({int}) - Basically the reverse of above.
* @Parameters({Class<?>}) - Annotations augmented with this one will only be permitted on elements who accept the parameter classes in order.
* @RequiredType(Class<?>) - Annotations augmented with this one will only be permitted on elements whose type/return type is of the type provided.

## @Extends
This is a special Annotation Augmentation that takes in other Annotation classes as its value. Functionally, this annotation acts like "extends" but for annotation processors. If an Annotation is processed and it has an @Extends, its extension annotation processor will be ran first before the child annotation is processed. The child annotation will also be augmented with the parent annotation's augmentations.