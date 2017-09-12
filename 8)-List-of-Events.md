# List of Events
 - [Core Events](#core-events)
   - [JDA Events](#jda-events)
   - [Self Events](#self-events)
   - [User Events](#user-events)
   - [Message Events](#message-events)
     - [Reaction Events](#reaction-events)
   - [Guild Events](#guild-events)
     - [Guild Member Events](#guild-member-events)
     - [Guild Voice Events](#guild-voice-events)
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

- DisconnectEvent
- ExceptionEvent
- ReadyEvent
- ResumedEvent
- ReconnectedEvent
- ShutdownEvent
- StatusChangeEvent

## Self Events

Fires only in relation to the currently logged in account.

- GenericSelfUpdateEvent
  - SelfUpdateAvatarEvent
  - SelfUpdateEmailEvent
  - SelfUpdateMFAEvent
  - SelfUpdateNameEvent
  - SelfUpdateVerifiedEvent

## User Events

- GenericUserEvent
  - UserAvatarUpdateEvent
  - UserGameUpdateEvent
  - UserNameUpdateEvent
  - UserOnlineStatusUpdateEvent
  - UserTypingEvent

## Message Events

- MessageBulkDeleteEvent
- GenericMessageEvent
  - MessageDeleteEvent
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

Continued with [[Group Message Events|8)-List-of-Events#group-message-events]]

### Reaction Events

These all inherit from `GenericMessageEvent`!

- MessageReactionRemoveAllEvent
- PrivateMessageReactionRemoveAllEvent
- GuildMessageReactionRemoveAllEvent
- GenericMessageReactionEvent
  - MessageReactionAddEvent
  - MessageReactionRemoveEvent
  - GenericPrivateMessageReactionEvent
    - PrivateMessageReactionAddEvent
    - PrivateMessageReactionRemoveEvent
  - GenericGuildMessageReactionEvent
    - GuildMessageReactionAddEvent
    - GuildMessageReactionRemoveEvent

Continued with [[Group Message Events|8)-List-of-Events#group-message-events]]

## Guild Events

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

## Channel Events

#### Text Channel Events

- GenericTextChannelEvent
  - TextChannelCreateEvent
  - TextChannelDeleteEvent
  - GenericTextChannelUpdateEvent
    - TextChannelUpdateNameEvent
    - TextChannelUpdateParentEvent
    - TextChannelUpdatePermissionsEvent
    - TextChannelUpdatePositionEvent
    - TextChannelUpdateTopicEvent
    - TextChannelUpdateNSFWEvent

#### Voice Channel Events

- GenericVoiceChannelEvent
  - VoiceChannelCreateEvent
  - VoiceChannelDeleteEvent
  - GenericVoiceChannelUpdateEvent
    - VoiceChannelUpdateBitrateEvent
    - VoiceChannelUpdateNameEvent
    - VoiceChannelUpdateParentEvent
    - VoiceChannelUpdatePermissionsEvent
    - VoiceChannelUpdatePositionEvent
    - VoiceChannelUpdateUserLimitEvent

#### Category Events

- GenericCategoryEvent
  - CategoryCreateEvent
  - CategoryDeleteEvent
  - GenericCategoryUpdateEvent
    - CategoryUpdateNameEvent
    - CategoryUpdatePositionEvent
    - CategoryUpdatePermissionsEvent

#### Private Channel Events

- GenericPrivateChannelEvent
  - PrivateChannelCreateEvent
  - PrivateChannelDeleteEvent
  - GenericPrivateChannelUpdateEvent

## Role Events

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

## Emote Events

- GenericEmoteEvent
  - EmoteAddedEvent
  - EmoteRemovedEvent
  - GenericEmoteUpdateEvent
    - EmoteUpdateNameEvent
    - EmoteUpdateRolesEvent



Client Events
===============

## Relationship Events

- GenericRelationshipEvent
  - GenericRelationshipAddEvent
    - FriendAddedEvent
    - FriendRequestReceivedRequest
    - FriendRequestSentRequest
    - UserBlockedEvent
  - GenericRelationshipRemoveEvent
    - FriendRemovedEvent
    - FriendRequestCanceledEvent
    - FriendRequestIgnoredEvent
    - UserUnblockedEvent

## Group Events

- GenericGroupEvent
  - GroupJoinEvent
  - GroupLeaveEvent
  - GroupUserJoinEvent
  - GroupUserLeaveEvent
  - GenericGroupUpdateEvent
    - GroupUpdateIconEvent
    - GroupUpdateNameEvent
    - GroupUpdateOwnerEvent

### Group Message Events

These events inherit from the core event `GenericMessageEvent`

- GenericGroupMessageEvent
  - GroupMessageEmbedEvent
  - GroupMessageReceivedEvent
  - GroupMessageUpdateEvent
  - GroupMessageDeleteEvent
  - GroupMessageReactionRemoveAllEvent
  - GenericGroupMessageReactionEvent
    - GroupMessageReactionAddEvent
    - GroupMessageReactionRemoveEvent

## Call Events

- GenericCallEvent
  - CallCreateEvent
  - CallDeleteEvent
  - GenericCallUpdateEvent
    - CallUpdateRegionEvent
    - CallUpdateRingingUsersEvent
  - GenericCallVoiceEvents
    - CallVoiceJoinEvent
    - CallVoiceLeaveEvent
    - CallVoiceDeafenEvent
    - CallVoiceMuteEvent