# What do I need to get started?

1. Setup your project
    - Using eclipse: [[setup|2)-Eclipse-Setup]]
    - Using intellij IDEA: [[setup|2)-IntelliJ-IDEA-Setup]]
2. [[Setup JDA|3)-Getting-Started]]
3. Once you have your project you will need an additional dependency for your [AudioSendHandler](/DV8FromTheWorld/JDA/tree/master/src/main/java/net/dv8tion/jda/core/audio/AudioSendHandler.java)
    - If you don't want to implement it yourself use [LavaPlayer](/sedmelluq/LavaPlayer)

### Connecting to a VoiceChannel

1. Getting a VoiceChannel (`jda` references an instance of `JDA`)
    - By the channel id: [`jda.getVoiceChannelById(CHANNEL_ID)`](http://home.dv8tion.net:8080/job/JDA/javadoc/net/dv8tion/jda/core/JDA.html#getVoiceChannelById-java.lang.String-)
    <br>`VoiceChannel myChannel = jda.getVoiceChannelById(CHANNEL_ID);`
    - By the channel name: [`guild.getVoiceChannelsByName(CHANNEL_NAME, true)`](http://home.dv8tion.net:8080/job/JDA/javadoc/net/dv8tion/jda/core/entities/Guild.html#getVoiceChannelsByName-java.lang.String-boolean-)
    <br>`VoiceChannel myChannel = guild.getVoiceChannelsByName(CHANNEL_NAME, true).get(0);`
2. Retrieve the [`AudioManager`](http://home.dv8tion.net:8080/job/JDA/javadoc/net/dv8tion/jda/core/entities/Guild.html#getAudioManager--) 
    <br>`AudioManager audioManager = guild.getAudioManager();`
3. Open an audio connection [`audioManager.openAudioConnection()`](http://home.dv8tion.net:8080/job/JDA/javadoc/net/dv8tion/jda/core/managers/AudioManager.html#openAudioConnection-net.dv8tion.jda.core.entities.VoiceChannel-) 
    <br>`audioManager.openAudioConnection(myChannel);`

> **Note**: It may be important to do certain permission checks before trying to open an audio connection! It may result in a PermissionException throw otherwise!

### Sending Audio to an Open Audio Connection

1. Retrieve the [`AudioManager`](http://home.dv8tion.net:8080/job/JDA/javadoc/net/dv8tion/jda/core/entities/Guild.html#getAudioManager--) 
   <br>`AudioManager audioManager = guild.getAudioManager();`
2. Create a **new** [AudioSendHandler](http://home.dv8tion.net:8080/job/JDA/javadoc/net/dv8tion/jda/core/audio/AudioSendHandler.html) instance for your implementation. 
   (Note: For LavaPlayer read [[here|4)-Making-a-Music-Bot#using-lavaplayer]])
3. Register your AudioSendHandler: 
  [`audioManager.setSendingHandler(myAudioSendHandler)`](http://home.dv8tion.net:8080/job/JDA/javadoc/net/dv8tion/jda/core/managers/AudioManager.html#setSendingHandler-net.dv8tion.jda.core.audio.AudioSendHandler-)

### A Working Example

```java
public class MusicBot extends ListenerAdapter 
{
    public static void main(String[] args)
    throws IllegalArgumentException, LoginException, RateLimitedException
    {
        new JDABuilder(AccountType.BOT)
            .setToken(args[0]) // Use token provided as JVM argument
            .addListener(new MusicBot()) // Register new MusicBot instance as EventListener
            .buildAsync(); // Build JDA - connect to discord
    }

    @Override
    public void onGuildMessageReceived(GuildMessageReceivedEvent event) 
    {
        // This makes sure we only execute our code when someone sends a message with "!play"
        if (!event.getMessage().getRawContent().startsWith("!play")) return;
        Guild guild = event.getGuild();
        // This will get the first voice channel with the name "music" - matching by voiceChannel.getName().equalsIgnoreCase("music")
        VoiceChannel channel = guild.getVoiceChannelsByName("music", true).get(0);
        AudioManager manager = guild.getAudioManager();

        // MySendHandler should be your AudioSendHandler implementation
        manager.setSendingHandler(new MySendHandler());
        // Here we finally connect to the target voice channel and it will automatically start pulling the audio from the MySendHandler instance
        manager.openAudioConnection(channel);
    }
}
```

## Using LavaPlayer

1. Setup LavaPlayer [guide](/sedmelluq/LavaPlayer#lavaplayer---audio-player-library-for-discord)
2. Implement an AudioSendHandler -> [Example](/sedmelluq/LavaPlayer#jda-integration)
3. Connect to a voice channel [[how?|4)-Making-a-Music-Bot#Connecting-to-a-VoiceChannel]]
4. Register your AudioSendHandler [[how?|4)-Making-a-Music-Bot#Sending-Audio-to-an-Open-Audio-Connection]]
5. Use the LavaPlayer resources [How To Use LavaPlayer](/sedmelluq/LavaPlayer#usage)


### More example implementations can be found in existing bots like:
- Yui by @DV8FromTheWorld [GitHub](/DV8FromTheWorld/Yui) -> [relevant package](/DV8FromTheWorld/Yui/tree/master/src/main/java/net/dv8tion/discord/music)
- Clarity by @jagrosh [GitHub](/jagrosh/MusicBot) [Wiki](/jagrosh/MusicBot/wiki) 
- FredBoat by @Frederikam [GitHub](/Frederikam/FredBoat) -> [relevant package](/Frederikam/FredBoat/tree/master/FredBoat/src/main/java/fredboat/audio)