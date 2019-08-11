# List of Events

> This list is currently outdated for v4 since some events were changed and I haven't had the time to update it

 - [Core Events](#core-events)
   - [JDA Events](#jda-events)
   - [Self Events](#self-events)
   - [User Events](#user-events)
   - [Message Events](#message-events)
      - [Private Message Events](#private-message-events)
   - [Guild Events](#guild-events)
   - [Channel Events](#channel-events)
     - [TextChannel Events](#text-channel-events)
     - [VoiceChannel Events](#voice-channel-events)
     - [Category Events](#category-events)
     - [PrivateChannel Events](#private-channel-events)
   - [Role Events](#role-events)
   - [Emote Events](#emote-events)
 - [Client Specific Events](#client-events)
   - [Relationship Events](#relationship-events)
   - [Group Events](#group-events)
     - [Group Message Events](#group-message-events)
   - [Call Events](#call-events)

All events mentioned in this list are a sub-type of [Event](https://github.com/DV8FromTheWorld/JDA/tree/master/src/main/java/net/dv8tion/jda/core/events/Event.java)

Core Events
=============

## JDA Events

```
Event
├── DisconnectEvent
├── ExceptionEvent
├── ReadyEvent
├── ResumedEvent
├── ReconnectedEvent
├── ShutdownEvent
├── StatusChangeEvent (*)
├── HttpRequestEvent
└── UpdateEvent
```

## Self Events

Fires only in relation to the currently logged in account.

```
GenericSelfUpdateEvent (*)
├── SelfUpdateAvatarEvent
├── SelfUpdateDiscriminatorEvent
├── SelfUpdateEmailEvent
├── SelfUpdateMFAEvent
├── SelfUpdateMobileEvent
├── SelfUpdateNameEvent
├── SelfUpdateNitroEvent
├── SelfUpdatePhoneNumberEvent
└── SelfUpdateVerifiedEvent
```


## User Events

```
GenericUserEvent
├── GenericUserUpdateEvent (*)
│   ├── GenericUserPresenceEvent
│   │   ├── UserUpdateGameEvent
│   │   └── UserUpdateOnlineStatusEvent
│   ├── UserUpdateAvatarEvent
│   ├── UserUpdateDiscriminatorEvent
│   └── UserUpdateNameEvent
└── UserTypingEvent
```

## Message Events

```
GenericMessageEvent
├── MessageDeleteEvent
├── MessageEmbedEvent
├── MessageReceivedEvent
├── MessageUpdateEvent
└── GenericMessageReactionEvent
    ├── MessageReactionAddEvent
    ├── MessageReactionRemoveAllEvent
    └── MessageReactionRemoveEvent
```

- **MessageBulkDeleteEvent** is a special event and does not extend `GenericMessageEvent`!

### Private Message Events

```
GenericPrivateMessageEvent
├── PrivateMessageDeleteEvent
├── PrivateMessageEmbedEvent
├── PrivateMessageReceivedEvent
├── PrivateMessageUpdateEvent
└── GenericPrivateMessageReactionEvent
    ├── PrivateMessageReactionAddEvent
    └── PrivateMessageReactionRemoveEvent
```

## Guild Events

```
GenericGuildEvent
├── GuildReadyEvent
├── GuildAvailableEvent
├── GuildBanEvent
├── GuildJoinEvent
├── GuildLeaveEvent
├── GuildUnavailableEvent
├── GuildUnbanEvent
├── GenericGuildMessageEvent
│   ├── GuildMessageDeleteEvent
│   ├── GuildMessageEmbedEvent
│   ├── GuildMessageReceivedEvent
│   ├── GuildMessageUpdateEvent
│   ├── GuildMessageReactionRemoveAllEvent
│   └── GenericGuildMessageReactionEvent
│       ├── GuildMessageReactionAddEvent
│       └── GuildMessageReactionRemoveEvent
├── GenericGuildUpdateEvent (*)
│   ├── GuildUpdateAfkChannelEvent
│   ├── GuildUpdateAfkTimeoutEvent
│   ├── GuildUpdateExplicitContentLevelEvent
│   ├── GuildUpdateFeaturesEvent
│   ├── GuildUpdateIconEvent
│   ├── GuildUpdateMFALevelEvent
│   ├── GuildUpdateNameEvent
│   ├── GuildUpdateNotificationLevelEvent
│   ├── GuildUpdateOwnerEvent
│   ├── GuildUpdateRegionEvent
│   ├── GuildUpdateSplashEvent
│   ├── GuildUpdateSystemChannelEvent
│   └── GuildUpdateVerificationLevelEvent
├── GenericGuildMemberEvent
│   ├── GuildMemberJoinEvent
│   ├── GuildMemberLeaveEvent
│   ├── GuildMemberNickChangeEvent
│   ├── GuildMemberRoleAddEvent
│   └── GuildMemberRoleRemoveEvent
└── GenericGuildVoiceEvent
    ├── GuildVoiceDeafenEvent
    ├── GuildVoiceGuildDeafenEvent
    ├── GuildVoiceGuildMuteEvent
    ├── GuildVoiceJoinEvent
    ├── GuildVoiceMuteEvent
    ├── GuildVoiceSelfDeafenEvent
    ├── GuildVoiceSelfMuteEvent
    ├── GuildVoiceSuppressEvent
    └── GuildVoiceUpdateEvent
        ├── GuildVoiceLeaveEvent
        └── GuildVoiceMoveEvent
```

- **UnavailableGuildJoinedEvent** is a special event and does not extend `GenericGuildEvent`!

## Channel Events

#### Text Channel Events

```
GenericTextChannelEvent
├── TextChannelCreateEvent
├── TextChannelDeleteEvent
├── TextChannelUpdatePermissionsEvent
└── GenericTextChannelUpdateEvent (*)
    ├── TextChannelUpdateNameEvent
    ├── TextChannelUpdateNSFWEvent
    ├── TextChannelUpdateParentEvent
    ├── TextChannelUpdatePositionEvent
    └── TextChannelUpdateTopicEvent
```

#### Voice Channel Events

```
GenericVoiceChannelEvent
├── VoiceChannelCreateEvent
├── VoiceChannelDeleteEvent
├── VoiceChannelUpdatePermissionsEvent
└── GenericVoiceChannelUpdateEvent (*)
    ├── VoiceChannelUpdateBitrateEvent
    ├── VoiceChannelUpdateNameEvent
    ├── VoiceChannelUpdateParentEvent
    ├── VoiceChannelUpdatePositionEvent
    └── VoiceChannelUpdateUserLimitEvent

```

#### Category Events

```
GenericCategoryEvent
├── CategoryCreateEvent
├── CategoryDeleteEvent
├── CategoryUpdatePermissionsEvent
└── GenericCategoryUpdateEvent (*)
    ├── CategoryUpdateNameEvent
    └── CategoryUpdatePositionEvent
```


#### Private Channel Events

Note: We don't use a generic event here because there are only 2 events.

```
PrivateChannelCreateEvent
PrivateChannelDeleteEvent
```

## Role Events

```
GenericRoleEvent
├── RoleCreateEvent
├── RoleDeleteEvent
└── GenericRoleUpdateEvent (*)
    ├── RoleUpdateColorEvent
    ├── RoleUpdateHoistedEvent
    ├── RoleUpdateMentionableEvent
    ├── RoleUpdateNameEvent
    ├── RoleUpdatePermissionsEvent
    └── RoleUpdatePositionEvent
```

## Emote Events

```
GenericEmoteEvent
├── EmoteAddedEvent
├── EmoteRemovedEvent
└── GenericEmoteUpdateEvent (*)
    ├── EmoteUpdateNameEvent
    └── EmoteUpdateRolesEvent
```


Client Events
===============

## Relationship Events

```
GenericRelationshipEvent
├── GenericRelationshipAddEvent
│   ├── FriendAddedEvent
│   ├── FriendRequestSentEvent
│   ├── FriendRequestReceivedEvent
│   └── UserBlockedEvent
└── GenericRelationshipRemoveEvent
    ├── FriendRemovedEvent
    ├── FriendRequestCanceledEvent
    ├── FriendRequestIgnoredEvent
    └── UserUnblockedEvent
```

## Group Events

```
GenericGroupEvent
├── GroupJoinEvent
├── GroupLeaveEvent
├── GroupUserJoinEvent
├── GroupUserLeaveEvent
└── GenericGroupUpdateEvent
    ├── GroupUpdateIconEvent
    ├── GroupUpdateNameEvent
    └── GroupUpdateOwnerEvent
```

### Group Message Events

These events inherit from the core event `GenericGroupEvent`

```
GenericGroupMessageEvent
├── GroupMessageDeleteEvent
├── GroupMessageEmbedEvent
├── GroupMessageReceivedEvent
├── GroupMessageUpdateEvent
├── GroupMessageReactionRemoveAllEvent
└── GenericGroupMessageReactionEvent
    ├── GroupMessageReactionAddEvent
    └── GroupMessageReactionRemoveEvent
```

## Call Events

```
GenericCallEvent
├── CallCreateEvent
├── CallDeleteEvent
├── GenericCallUpdateEvent
│   ├── CallUpdateRegionEvent
│   └── CallUpdateRingingUsersEvent
└── GenericCallVoiceEvent
    ├── CallVoiceJoinEvent
    ├── CallVoiceLeaveEvent
    ├── CallVoiceSelfDeafenEvent
    └── CallVoiceSelfMuteEvent
```

> (*) This extends UpdateEvent