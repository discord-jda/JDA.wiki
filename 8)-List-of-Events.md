# List of Events

All events mentioned in this list are a sub-type of [Event](https://github.com/DV8FromTheWorld/JDA/tree/master/src/main/java/net/dv8tion/jda/core/events/Event.java)

Core Events
=============

## JDA Events

- ReadyEvent
- ResumedEvent
- ReconnectedEvent
- DisconnectEvent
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
- MessageEmbedEvent
- MessageReceivedEvent
- MessageUpdateEvent
- GenericMessageEvent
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

- MessageReactionRemoveAllEvent
- GenericMessageReactionEvent
  - MessageReactionAddEvent
  - MessageReactionRemoveEvent

Client Events
===============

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