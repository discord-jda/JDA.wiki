# Events

## Registering your Listener

To register your listener, we currently have 2 Systems. Annotated Listeners _(AnnotatedEventManager)_ and Listeners implementing the Interface _EventListener (InterfacedEventManager)_. By default, the Interfaced one is used.

To switch between them, you can either use `JDABuilder#setEventManager(new AnnotatedEventManager())`, or `JDA#setEventManager(new MyEventManager())`.

After that, you just need to call `JDABuilder#addListener(Object...)` or `JDA#addEventListener(Object...)` with your Listener implementation.

### Using JDABuilder

```java
// imports {...}
public class Launcher
{
    public static void main(String[] arguments)
    throws LoginException, RateLimitedException, InterruptedException
    {
        JDA api = new JDABuilder(AccountType.BOT)
                      .setToken(arguments[0])
                      .addListener(new PingPongBot())
                      .buildBlocking();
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
            System.out.println(event.getMessage().getContent());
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
        System.out.println(event.getMessage().getContent());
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
    @SubscribeEvent
    public void ohHeyAMessage(MessageReceivedEvent event)
    {
        System.out.println(event.getMessage().getContent());
    }
}
```
_(don't forget actually registering this listener)_

# List of Events

All events mentioned in this list are a sub-type of [Event](https://github.com/DV8FromTheWorld/JDA/tree/master/src/main/java/net/dv8tion/jda/core/events/Event.java)

### JDA Events

- ReadyEvent
- ResumedEvent
- ReconnectedEvent
- DisconnectEvent
- ShutdownEvent
- StatusChangeEvent

### Self Events

Fires only in relation to the currently logged in account.

- GenericSelfUpdateEvent
  - SelfUpdateAvatarEvent
  - SelfUpdateEmailEvent
  - SelfUpdateMFAEvent
  - SelfUpdateNameEvent
  - SelfUpdateVerifiedEvent

### User Events

- GenericUserEvent
  - UserAvatarUpdateEvent
  - UserGameUpdateEvent
  - UserNameUpdateEvent
  - UserOnlineStatusUpdateEvent
  - UserTypingEvent

### Guild Events

- UnavailableGuildJoinedEvent
- GenericGuildEvent
  - GuildAvailableEvent
  - GuildUnavailableEvent
  - GuildBanEvent
  - GuildUnbanEvent
  - GuildJoinEvent
  - GuildLeaveEvent
  - GenericGuildUpdateEvent
    - GuildUpdateIconEvent
    - GuildUpdateAfkChannelEvent
    - GuildUpdateAfkTimeoutEvent
    - GuildUpdateMFALevelEvent
    - GuildUpdateNameEvent
    - GuildUpdateNotificationLevelEvent
    - GuildUpdateOwnerEvent
    - GuildUpdateRegionEvent
    - GuildUpdateSplashEvent
    - GuildUpdateVerificationLevelEvent

#### Guild Member Events

- GenericGuildMemberEvent
  - GuildMemberJoinEvent
  - GuildMemberLeaveEvent
  - GuildMemberNickChangeEvent
  - GuildMemberRoleAddEvent
  - GuildMemberRoleRemoveEvent

#### Guild Voice Events

- GenericGuildVoiceEvent
  - GuildVoiceDeafenEvent
  - GuildVoiceMuteEvent
  - GuildVoiceGuildDeafenEvent
  - GuildVoiceGuildMuteEvent
  - GuildVoiceSelfDeafenEvent
  - GuildVoiceSelfMuteEvent
  - GuildVoiceSuppressEvent
  - GuildVoiceJoinEvent
  - GuildVoiceLeaveEvent
  - GuildVoiceMoveEvent

### Role Events

- GenericRoleEvent
  - RoleCreateEvent
  - RoleDeleteEvent
  - GenericRoleUpdateEvent
    - RoleUpdateColorEvent
    - RoleUpdateHoistedEvent
    - RoleUpdateMentionableEvent
    - RoleUpdateNameEvent
    - RoleUpdatePermissionsEvent
    - RoleUpdatePositionEvent

### Channel Events

#### Voice Channel Events

- GenericVoiceChannelEvent
  - VoiceChannelCreateEvent
  - VoiceChannelDeleteEvent
  - GenericVoiceChannelUpdateEvent
    - VoiceChannelUpdateBitrateEvent
    - VoiceChannelUpdateNameEvent
    - VoiceChannelUpdatePermissionsEvent
    - VoiceChannelUpdatePositionEvent
    - VoiceChannelUpdateUserLimitEvent

#### Text Channel Events

- GenericTextChannelEvent
  - TextChannelCreateEvent
  - TextChannelDeleteEvent
  - GenericTextChannelUpdateEvent
    - TextChannelUpdateNameEvent
    - TextChannelUpdatePermissionsEvent
    - TextChannelUpdatePositionEvent
    - TextChannelUpdateTopicEvent

#### Private Channel Events

- GenericPrivateChannelEvent
  - PrivateChannelCreateEvent
  - PrivateChannelDeleteEvent
  - GenericPrivateChannelUpdateEvent

## Message Events

- MessageDeleteEvent
- MessageBulkDeleteEvent
- GenericMessageEvent
  - MessageEmbedEvent
  - MessageReceivedEvent
  - MessageUpdateEvent
  - GenericGuildMessageEvent
    - GuildMessageEmbedEvent
    - GuildMessageReceivedEvent
    - GuildMessageUpdateEvent
    - GuildMessageDeleteEvent
  - GenericPrivateMessageEvent
    - PrivateMessageEmbedEvent
    - PrivateMessageReceivedEvent
    - PrivateMessageUpdateEvent
    - PrivateMessageDeleteEvent

### Reaction Events

- MessageReactionRemoveAllEvent
- GenericMessageReactionEvent
  - MessageReactionAddEvent
  - MessageReactionRemoveEvent