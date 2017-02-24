# What do I need to get started?

1. Setup your project
  - Using eclipse: [[setup|Eclipse-Setup]]
  - Using intellij IDEA: [[setup|IntelliJ-IDEA-Setup]]
2. Once you have your project you will need an additional dependency for your [AudioSendHandler](/DV8FromTheWorld/JDA/tree/master/src/main/java/net/dv8tion/jda/core/audio/AudioSendHandler.java)
  - If you don't want to implement it yourself use [LavaPlayer](/sedmelluq/LavaPlayer)

### Connecting to a VoiceChannel

1. Getting a VoiceChannel (`jda` references an instance of `JDA`)
  - By the channel id: [`jda.getVoiceChannelById(CHANNEL_ID)`](http://home.dv8tion.net:8080/job/JDA/javadoc/net/dv8tion/jda/core/JDA.html#getVoiceChannelById-java.lang.String-)
    -> `VoiceChannel myChannel = jda.getVoiceChannelById(CHANNEL_ID);`
  - By the channel name: [`guild.getVoiceChannelsByName(CHANNEL_NAME)`](http://home.dv8tion.net:8080/job/JDA/javadoc/net/dv8tion/jda/core/entities/Guild.html#getVoiceChannelsByName-java.lang.String-)
    -> `VoiceChannel myChannel = guild.getVoiceChannelsByName(CHANNEL_NAME).get(0);`
2. Retrieve the [`AudioManager`](http://home.dv8tion.net:8080/job/JDA/javadoc/net/dv8tion/jda/core/entities/Guild.html#getAudioManager--) 
    -> `AudioManager audioManager = guild.getAudioManager();`
3. Open an audio connection [`audioManager.openAudioConnection()`](http://home.dv8tion.net:8080/job/JDA/javadoc/net/dv8tion/jda/core/managers/AudioManager.html#openAudioConnection-net.dv8tion.jda.core.entities.VoiceChannel-) 
    -> `audioManager.openAudioConnection(myChannel);`

**Note**: It may be important to do certain permission checks before trying to open an audio connection! It may result in a PermissionException throw otherwise!

### Sending Audio to an Open Audio Connection

1. Retrieve the [`AudioManager`](http://home.dv8tion.net:8080/job/JDA/javadoc/net/dv8tion/jda/core/entities/Guild.html#getAudioManager--) 
   -> `AudioManager audioManager = guild.getAudioManager();`
2. Create a **new** [AudioSendHandler](http://home.dv8tion.net:8080/job/JDA/javadoc/net/dv8tion/jda/core/audio/AudioSendHandler.html) instance for your implementation. 
   (Note: For LavaPlayer read [[here|Making-a-Music-Bot#using-lavaplayer]])
3. Register your AudioSendHandler: 
  [`audioManager.setSendingHandler(myAudioSendHandler)`](http://home.dv8tion.net:8080/job/JDA/javadoc/net/dv8tion/jda/core/managers/AudioManager.html#setSendingHandler-net.dv8tion.jda.core.audio.AudioSendHandler-)

## Using LavaPlayer

1. Setup LavaPlayer [guide](https://github.com/sedmelluq/LavaPlayer#lavaplayer---audio-player-library-for-discord)
2. Implement an AudioSendHandler -> [Example](https://github.com/sedmelluq/LavaPlayer#jda-integration)