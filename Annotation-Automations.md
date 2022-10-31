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
## 
