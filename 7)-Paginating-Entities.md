# PaginationAction

In some scenarios the Discord API allows to _paginate_ endpoints to retrieve entities in bulks.
<br>Such an endpoint is especially often used for retrieving past messages in the client by scrolling up.

In JDA we allow iterating such endpoints with the [Iterable](https://docs.oracle.com/javase/8/docs/api/java/lang/Iterable.html) `PaginationAction` implementations.

### Example Messages

```java
/**
 * Retrieves up to 1000 messages from the provided MessageChannel
 */
public List<Message> get1000(MessageChannel channel)
{
    List<Message> messages = new ArrayList<>(1000);
    int i = 1000;
    for (Message message : channel.getIterableHistory().cache(false))
    {
        if (i-- <= 0) break;
        messages.add(message);
    }
    return messages;
}
```

## Entity Cache

Every PaginationAction has a cache of already retrieved entities.
<br>This cache is enabled by default but can be disabled via `PaginationAction.cache(false)`. 
Doing so is recommended if the cache is not needed.

To retrieve all cached entities use `PaginationAction.getCached()`. This returns
an immutable List representing all cached entities (thread-safe but expanding).
<br>You may also get the first/last entity with `getLast()` and `getFirst()` for convenience.
The `getLast()` method will always work even if cache is not enabled.

By default the PaginationAction will retrieve the maximum amount of entities per request (complete/queue).
<br>It is advised to lower this limit if only a small number of entities is required. (See `limit(int)`).

> Note: PaginationActions support the Stream api which was introduced in Java 1.8

## Usage Examples

```java
public class PaginationUtil
{
    public static boolean hasReacted(MessageReaction reaction, User user)
    {
        return reaction.getUsers().cache(false).stream()
                .anyMatch(it -> it.equals(user));
    }

    public static List<Message> forEachMessage(int limit, MessageChannel channel, Consumer<Message> action)
    {
        MessagePaginationAction paginator = channel.getIterableHistory();
        for (Message message : paginator)
        {
            if (limit-- <= 0) break;
            action.apply(message);
        }
        return paginator.getCached();
    }
}
```