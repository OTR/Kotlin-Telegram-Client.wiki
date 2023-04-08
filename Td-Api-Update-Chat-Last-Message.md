# Class `TdApi.UpdateChatLastMessage`

## Description

Represents an incoming update about the last message in a chat. This update is sent when the last message changes in the chat or when the chat is opened.

This update is sent if, for the chat marked as unread, either the last message is not yet known or the last message was changed.

This update is only applicable to chats with the `canBeReported` flag set to `true`, which indicates that the chat is not a private chat and the user is able to report spam in it.

## Properties

 * `chatId`: **Long** - Identifier of the chat with the changed last message.
 * `lastMessage`: **[[TdApi.Message|Td-Api-Message]]** - The new last message in the chat; may be `null`.
 * `positions`: **Array<[[TdApi.ChatPosition|Td-Api-Chat-Position]]>** - The new positions of the chat in the chat list.

The last message of a chat was changed. If `lastMessage` is `null`, then the last message in the chat became unknown. Some new unknown messages might be added to the chat in this case.

## Examples

```kotlin
```

## Reference

[TD Lib generated docs](https://core.telegram.org/tdlib/docs/classtd_1_1td__api_1_1update_chat_last_message.html)

[TD Light Java generated docs](https://tdlight-team.github.io/tdlight-docs/tdlight.api/it/tdlight/jni/TdApi.UpdateChatLastMessage.html)