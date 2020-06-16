# THIS IS WORK IN PROGRESS

[1]: https://ci.dv8tion.net/job/JDA/javadoc/net/dv8tion/jda/api/requests/GatewayIntent.html
[2]: https://ci.dv8tion.net/job/JDA/javadoc/net/dv8tion/jda/api/JDABuilder.html#createDefault(java.lang.String)
[3]: https://ci.dv8tion.net/job/JDA/javadoc/net/dv8tion/jda/api/JDABuilder.html#createLight(java.lang.String)
[4]: https://ci.dv8tion.net/job/JDA/javadoc/net/dv8tion/jda/api/JDABuilder.html#create(java.lang.String,net.dv8tion.jda.api.requests.GatewayIntent,net.dv8tion.jda.api.requests.GatewayIntent...)
[5]: https://ci.dv8tion.net/job/JDA/javadoc/net/dv8tion/jda/api/utils/cache/CacheFlag.html

# Gateway Intents

In version **4.2.0** we have introduced the [`GatewayIntent`][1] enum. This marks a change in the way bots will work in the future.

Discord now expects the bot to explicitly state which events the bot *intents* to use for its session. We have deprecated the old `JDABuilder` constructors to prompt the user directly with this new opt-in style of using specific features. Instead, we have introduced a number for factory methods which will apply some default settings for you:

- [`createDefault`][2]
- [`createLight`][3]
- [`create`][4]

## What Intents do I need?

The necessary intents directly correlate with the features you *intent* to deploy.
Each [`GatewayIntent`][1] documents which events are enabled by it. Some caches in JDA also depend on these intents so take a close look at the documentation for [`CacheFlag`][5] as well.

For instance, a bot that only responds to messages and sends welcome messages will only need `GUILD_MESSAGES` and `GUILD_MEMBERS`. A bot like this doesn't rely on any members being cached, so the right solution is using `createLight` which will disable all [`CacheFlags`][5] and member caching.

```java
public static void main(String[] args) {
  // createLight disables unused cache flags
  // GUILD_MESSAGES enables events for messages sent in guilds
  // GUILD_MEMBERS gives you access to guild member join events so you can send welcome messages
  // The resulting JDA instance will not cache any members since createLight disables it.
  JDABuilder.createLight(BOT_TOKEN, GatewayIntent.GUILD_MESSAGES, GatewayIntent.GUILD_MEMBERS)
            .addEventListeners(new JoinListener())
            .addEventListeners(new CommandHandler())
            .build();
}
```

Due to `GUILD_MEMBERS` being a **privileged** intent you must also enable it in your developer dashboard:

1. Open the [application dashboard](https://discord.com/developers/applications)
1. Select your bot application
1. Open the **Bot** tab
1. Under the **Privileged Gateway Intents** section, enable **SERVER MEMBERS INTENT**.

If you use these intents you are limited to 100 guilds on your bot. To allow the bot to join more guilds while using this intent you have to [verify your bot](https://blog.discord.com/the-future-of-bots-on-discord-4e6e050ab52e). This will be available in your application dashboard when the bot joins at least 75 guilds.

### Troubleshooting

- [I'm getting CloseCode(4014 / Disallowed intents...)](https://github.com/DV8FromTheWorld/JDA/wiki/19\)-Troubleshooting#im-getting-closecode4014--disallowed-intents)
- [My event listener code is not executed](https://github.com/DV8FromTheWorld/JDA/wiki/19\)-Troubleshooting#my-event-listener-code-is-not-executed)

## CacheFlags

TODO

## MemberCachePolicy

TODO