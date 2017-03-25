# Making a Ping-Pong Bot

## Creating a Discord Bot

1. Go to https://discordapp.com/developers/applications/me
2. Create an Application
3. Give the application an awesome name (this will be used as the bots initial username)

  ![name](http://i.imgur.com/HJemdq4.png)

4. Click **Create App**
5. Once you are in your application review page, click **Create Bot User** (Confirm pop-up)

 ![create bot](http://i.imgur.com/XlIHCij.png)

6. `[OPTIONAL]` If you want your bot to be invited to servers by other discord users check **Public Bot** (DO NOT CHECK **Require OAuth2 Code Grant** unless you know what you're doing!)

## Add your Discord Bot to a Server

1. Retrieve your application/client ID

  ![client id](http://i.imgur.com/tz01kpH.png)

2. Create an OAuth2 authorization URL (reference [docs](https://discordapp.com/developers/docs/topics/oauth2#adding-bots-to-guilds))
    **Example**: `https://discordapp.com/api/oauth2/authorize?client_id=287329057639497740&scope=bot`
3. Open the authorization dialogue (click link from step 2)
4. Select your Server (Requires permission to manage server)
5. Click **Authorize**

  ![authorize](http://i.imgur.com/BjpCVCo.png)

## Connecting to Discord with a Bot Account

1. Retrieve your **Bot Token** from your application dashboard (https://discordapp.com/developers/applications/me)

  ![get token](http://i.imgur.com/FUgeps1.png)

2. Setup JDA Project [ ![Download](https://api.bintray.com/packages/dv8fromtheworld/maven/JDA/images/download.svg) ](https://bintray.com/dv8fromtheworld/maven/JDA/_latestVersion)
  - [[Eclipse|2)-Eclipse-Setup]]
  - [[IntelliJ IDEA|2)-IntelliJ-IDEA-Setup]]

3. Create [`JDABuilder`](/DV8FromTheWorld/JDA/tree/master/src/main/java/net/dv8tion/jda/core/JDABuilder.java) instance with token type `AccountType.BOT`
4. Set your token
5. Build JDA using either `JDABuilder.buildBlocking()` or `JDABuilder.buildAsync()` depending on your needs

    ```java
    public static void main(String[] arguments)
    {
        JDA api = new JDABuilder(AccountType.BOT).setToken("[REDACTED]").buildAsync();
    }
    ```

## Making a Ping-Pong Protocol

1. Setup your JDA instance (see [[Connecting To Discord|3)-Getting-Started#Connecting-to-Discord-with-a-Bot-Account]])
2. Implement an `EventListener` or extend `ListenerAdapter`

    ```java
    public class MyListener extends ListenerAdapter 
    {
        @Override
        public void onMessageReceived(MessageReceivedEvent event)
        {
            if (event.getAuthor().isBot()) return;
            // We don't want to respond to other bot accounts, including ourself
            Message message = event.getMessage();
            String content = message.getRawContent(); 
            // getRawContent() is an atomic getter
            // getContent() is a lazy getter which modifies the content for e.g. console view (strip discord formatting)
            if (content.equals("!ping"))
            {
                MessageChannel channel = event.getChannel();
                channel.sendMessage("Pong!").queue(); // Important to call .queue() on the RestAction returned by sendMessage(...)
            }
        }
    }
    ```
> More information about [RestAction](http://home.dv8tion.net:8080/job/JDA/lastSuccessfulBuild/javadoc/net/dv8tion/jda/core/requests/RestAction.html)
3. Register your listener with either `JDABuilder.addListener(new MyListener())` or `JDA.addEventListener(new MyListener())` [ct. [[1) Events|1)-Events]]]