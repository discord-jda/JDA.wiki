# Making a Ping-Pong Bot

## Creating a Discord Bot

1. Go to https://discordapp.com/developers/applications/
2. Create an Application
3. Give the application an awesome name (this will be used as the bots initial username)
    
    ![name](https://i.imgur.com/vBSQJeE.png)

4. Click **Save Changes**
5. Open the **Bot** tab
    
    ![create bot](https://i.imgur.com/nmOR89M.png)

6. Click **Add Bot** and confirm

7. Make sure to make your bot public, this allows others to invite your bot to your server.

    ![public bot](https://i.imgur.com/la0JbJi.png)

> You only want require code grant enabled if you plan to use an oauth2 flow, the general user will not need this.

## Add your Discord Bot to a Server

1. Retrieve your application/client ID from the **General Information** tab
    
    ![client id](https://i.imgur.com/lsygf0X.png)

2. Create an OAuth2 authorization URL (reference [docs](https://discordapp.com/developers/docs/topics/oauth2#bot-authorization-flow))
    **Example**: `https://discordapp.com/api/oauth2/authorize?client_id=492747769036013578&scope=bot`

> Note: This can be done from the **Bot** tab at the very bottom. Here you can select the scope **bot** and some permissions required for your bots functionality (optional).

3. Open the authorization dialogue (click link from step 2)
4. Select your Server (Requires permission to manage server)
5. Click **Authorize**
    
    ![authorize](https://i.imgur.com/BjpCVCo.png)

## Connecting to Discord with a Bot Account

1. Retrieve your **Bot Token** from your application dashboard (https://discordapp.com/developers/applications)
    
    ![get token](https://i.imgur.com/sSIDHu8.png)
    
> Note that it is very important not to show this token to anyone, ever.

2. **[[Setup JDA Project|2)-Setup]]**
    
    [ ![Download](https://api.bintray.com/packages/dv8fromtheworld/maven/JDA/images/download.svg) ](https://bintray.com/dv8fromtheworld/maven/JDA/_latestVersion)

3. Create [`JDABuilder`](/DV8FromTheWorld/JDA/tree/master/src/main/java/net/dv8tion/jda/core/JDABuilder.java) instance with token
4. Build JDA using `JDABuilder.build()`
    
    ```java
    public static void main(String[] arguments) throws Exception
    {
        JDA api = new JDABuilder("[REDACTED]").build();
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
            String content = message.getContentRaw(); 
            // getContentRaw() is an atomic getter
            // getContentDisplay() is a lazy getter which modifies the content for e.g. console view (strip discord formatting)
            if (content.equals("!ping"))
            {
                MessageChannel channel = event.getChannel();
                channel.sendMessage("Pong!").queue(); // Important to call .queue() on the RestAction returned by sendMessage(...)
            }
        }
    }
    ```
> More information about [[RestAction|7)-Using-RestAction]]
3. Register your listener with either `JDABuilder.addEventListener(new MyListener())` or `JDA.addEventListener(new MyListener())` [ct. [[1) Events|1)-Events]]]