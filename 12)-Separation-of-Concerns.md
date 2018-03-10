# Separation of Concerns

In JDA we follow the pattern of [Separation of Concerns](https://en.wikipedia.org/wiki/Separation_of_concerns) (SoC) for our entities.
This means that updating and moderating all happen in dedicated classes rather than on the entities themself (with a few exceptions like deletion)

Each entity that can be updated directly has a [[Manager|#managers]] instance which can be used to update one or more of the entity properties such as its name.

## Managers

The managers in JDA are useful to update entities without much complications, you can update all of the properties in a single [[RestAction|7)-Using-RestAction]] execution (http request).

### Updating an Entity

We will make a small example here on how to update the name and the topic of a [TextChannel](http://home.dv8tion.net:8080/job/JDA/javadoc/net/dv8tion/jda/core/entities/TextChannel.html).

```java
public void updateChannel(TextChannel channel) {
    ChannelManager manager = channel.getManager(); // get the manager
    manager.setName("testing-2").setTopic("This is a testing channel, no memes allowed"); // set the new values
    manager.queue(); // execute update, this updates both name and topic
}
```
> Note: `queue()` is async so the update is not done when this method returns!

### Re-usability of Managers

Every manager in JDA is cached for re-use and can be updated for an interval and then executed upon command, very useful for bots!

```java
public class UpdateStateMachine extends ListenerAdapter {
    private final TextChannel channel;
    private int state = 0;

    public UpdateStateMachine(TextChannel channel) {
        this.channel = channel;
    }

    @Override
    public void onMessageReceived(MessageReceivedEvent event) {
        String content = event.getMessage().getContentRaw();
        if (!content.startsWith("!update ")) return;
        String parts[] = content.split(" ", 2);
        String arguments = parts.length > 1 ? parts[1] : "";
        switch (state) {
        case 0: // setting mode
            if (arguments.equals("done")) {
                state = 2; // enter update mode
                sendStatus().append("\nType `yes` to finish!").queue();
            } else if (arguments.equals("reset")) {
                state = 1; //enter reset mode
                sendStatus().append("\nType `yes` to reset!").queue();
            } else if (arguments.startsWith("topic ")) {
                channel.getManager().setTopic(arguments.split(" ")[1]);
            } else if (arguments.startsWith("name ")) {
                channel.getManager().setName(arguments.split(" ")[1]);
            } else {
            break;
        case 1: // reset mode
            if (arguments.equals("yes")) { // we should reset
                channel.getManager().reset();
            } else {
                state = 0;
                channel.sendMessage("Ok, what do you want to change?").queue();
            }
            break;
        case 2: // update mode
            if (arguments.equals("yes")) { // we should update
                channel.getManager().queue();
            } else { // nevermind, we are not done
                state = 0;
                channel.sendMessage("Ok, what do you want to change?").queue();
            }
            break;
    }
}

## Moderation