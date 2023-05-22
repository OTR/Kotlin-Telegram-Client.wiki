# Class `TdApi.Chat`

## Description

A chat entity. (Can be a private chat, basic group, supergroup, or secret chat.)

## Properties

 * `id` : **Long** - Chat unique identifier.
 * `type` : **[[TdApi.ChatType|Td-Api-Chat-Type]]** - Type of the chat.
 * `title` : **String** - Chat title.
 * `photo` : **[[TdApi.ChatPhotoInfo|Td-Api-Chat-Photo-Info]]** - Chat photo; may be null.
 * `permissions` : **TdApi.ChatPermissions** - Actions that non-administrator chat members are allowed to take in the chat.
 * `lastMessage` : **[[TdApi.Message|Td-Api-Message]]** - Last message in the chat; _**may be null**_.
 * `positions` : **Array<[[TdApi.ChatPosition|Td-Api-Chat-Position]]** - Positions of the chat in chat lists.
 * `messageSenderId` : **[[TdApi.MessageSender|Td-Api-Message-Sender]]** - Identifier of a user or chat that is selected to send messages in the chat; may be null if the user can't change message sender.
 * `hasProtectedContent` : **Boolean** - True, if chat content can't be saved locally, forwarded, or copied.
 * `isMarkedAsUnread` : **Boolean** - True, if the chat is marked as unread.
 * `isBlocked` : **Boolean** - True, if the chat is blocked by the current user and private messages from the chat can't be received.
 * `hasScheduledMessages` : **Boolean** - True, if the chat has scheduled messages.
 * `canBeDeletedOnlyForSelf` : **Boolean** - True, if the chat messages can be deleted only for the current user while other users will continue to see the messages.
 * `canBeDeletedForAllUsers` : **Boolean** - True, if the chat messages can be deleted for all users.
 * `canBeReported` : **Boolean** - True, if the chat can be reported to Telegram moderators through reportChat or reportChatPhoto.
 * `defaultDisableNotification` : **Boolean** - Default value of the disableNotification parameter, used when a message is sent to the chat.
 * `unreadCount` : **Int** - Number of unread messages in the chat.
 * `lastReadInboxMessageId` : **Long** - Identifier of the last read incoming message.
 * `lastReadOutboxMessageId` : **Long** - Identifier of the last read outgoing message.
 * `unreadMentionCount` : **Int** - Number of unread messages with a mention/reply in the chat.
 * `unreadReactionCount` : **Int** - Number of messages with unread reactions in the chat.
 * `notificationSettings` : **TdApi.ChatNotificationSettings** - Notification settings for the chat.
 * `availableReactions` : **TdApi.ChatAvailableReactions** - Types of reaction, available in the chat.
 * `messageTtl` : **Int** - Current message Time To Live setting (self-destruct timer) for the chat; 0 if not defined. TTL is counted from the time message or its content is viewed in secret chats and from the send date in other chats.
 * `themeName` : **String** - If non-empty, name of a theme, set for the chat.
 * `actionBar` : **[[TdApi.ChatActionBar|Td-Api-Chat-Action-Bar]]** - Information about actions which must be possible to do through the chat action bar; may be null.
 * `videoChat` : **TdApi.VideoChat** - Information about video chat of the chat.
 * `pendingJoinRequests` : **TdApi.ChatJoinRequestsInfo** - Information about pending join requests; may be null.
 * `replyMarkupMessageId` : **Long** - Identifier of the message from which reply markup needs to be used; 0 if there is no default custom reply markup in the chat.
 * `draftMessage` : **TdApi.DraftMessage** - A draft of a message in the chat; may be null.
 * `clientData` : **String** - Application-specific data associated with the chat. (For example, the chat scroll position or local chat notification settings can be stored here.) Persistent if the message database is used.
 
## Reference

 * [Generated docs for `TdApi.Chat`](https://tdlight-team.github.io/tdlight-docs/tdlight.api/it/tdlight/jni/TdApi.Chat.html)
 * [TdApi.ChatActionBar](https://tdlight-team.github.io/tdlight-docs/tdlight.api/it/tdlight/jni/TdApi.ChatActionBar.html)
 * [TdApi.ChatAvailableReactions](https://tdlight-team.github.io/tdlight-docs/tdlight.api/it/tdlight/jni/TdApi.ChatAvailableReactions.html)
 * [TdApi.DraftMessage](https://tdlight-team.github.io/tdlight-docs/tdlight.api/it/tdlight/jni/TdApi.DraftMessage.html)
 * [TdApi.Message](https://tdlight-team.github.io/tdlight-docs/tdlight.api/it/tdlight/jni/TdApi.Message.html)
 * [TdApi.MessageSender](https://tdlight-team.github.io/tdlight-docs/tdlight.api/it/tdlight/jni/TdApi.MessageSender.html)
 * [TdApi.ChatNotificationSettings](https://tdlight-team.github.io/tdlight-docs/tdlight.api/it/tdlight/jni/TdApi.ChatNotificationSettings.html)
 * [TdApi.ChatJoinRequestsInfo](https://tdlight-team.github.io/tdlight-docs/tdlight.api/it/tdlight/jni/TdApi.ChatJoinRequestsInfo.html)
 * [TdApi.ChatPermissions](https://tdlight-team.github.io/tdlight-docs/tdlight.api/it/tdlight/jni/TdApi.ChatPermissions.html)
 * [TdApi.ChatPhotoInfo](https://tdlight-team.github.io/tdlight-docs/tdlight.api/it/tdlight/jni/TdApi.ChatPhotoInfo.html)
 * [TdApi.ChatPosition](https://tdlight-team.github.io/tdlight-docs/tdlight.api/it/tdlight/jni/TdApi.ChatPosition.html)[]
 * [TdApi.ChatType](https://tdlight-team.github.io/tdlight-docs/tdlight.api/it/tdlight/jni/TdApi.ChatType.html)
 * [TdApi.VideoChat](https://tdlight-team.github.io/tdlight-docs/tdlight.api/it/tdlight/jni/TdApi.VideoChat.html)

