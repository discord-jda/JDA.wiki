# Events

## Registering your Listener

To register your listener, we currently have 2 Systems. Annotated Listeners _(AnnotatedEventManager)_ and Listeners implementing the Interface _EventListener (InterfacedEventManager)_. By default, the Interfaced one is used.

To switch between them, you can either use `JDABuilder#setEventManager(new AnnotatedEventManager())`, or `JDA#setEventManager(new MyEventManager())`.

After that, you just need to call `JDABuilder#addEventListener(Object...)` or `JDA#addEventListener(Object...)` with your Listener implementation.

### Using JDABuilder

```java
// imports {...}
public class Launcher
{
    public static void main(String[] arguments)
    throws LoginException, InterruptedException
    {
        JDA api = new JDABuilder(arguments[0])
                      .addEventListener(new PingPongBot())
                      .build().awaitReady();
    }
}
```

### Using JDA

```java
// imports {...}
public class MyListeners
{
    public static void registerPingPongListener(JDA api)
    {
        api.addEventListener(new PingPongBot());
    }
}
```

## Using the Interfaced System (default)

When using the interfaced system (default), your Listener(s) have to implement the Interface _EventListener_, which only has a single function to implement: `public void onEvent(Event event)`.

For convenience, we also included the class _ListenerAdapter_, which comes with a wide set of predefined functions targeted at specific event-types.

**Example (EventListener)**
```java
public class Test implements EventListener
{
    @Override
    public void onEvent(Event event)
    {
        if(event instanceof MessageReceivedEvent)
            System.out.println(event.getMessage().getContentDisplay());
    }
}
```
**Example (ListenerAdapter)**
```java
public class Test extends ListenerAdapter
{
    @Override
    public void onMessageReceived(MessageReceivedEvent event)
    {
        System.out.println(event.getMessage().getContentDisplay());
    }
}
```
_(don't forget actually registering this listener)_
## Using the Annotated System

When using the annotated system, all listener methods have to have the `@SubscribeEvent` annotation present, and only accept a single parameter, which has to be a instance of _Event_.

**Example**
```java
public class Test
{
    public static void main(String[] args)
    throws LoginException, InterruptedException
    {
        new JDABuilder(TOKEN)
            .setEventManager(new AnnotatedEventManager())
            .addEventListener(new Test())
            .build();
    }

    @SubscribeEvent
    public void ohHeyAMessage(MessageReceivedEvent event)
    {
        System.out.println(event.getMessage().getContentDisplay());
    }
}
```
_(don't forget actually registering this listener)_