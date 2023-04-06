# Class `TdApi.UpdateChatLastMessage`

## Description

This update is sent if, for the chat marked as unread, either the last message is not yet known or the last message was changed.

## Properties

 * `chatId` (Int): Identifier of the chat with the changed last message.
 * `lastMessage` (TdApi.Message): The new last message in the chat; may be null.

The last message of a chat was changed. If last_message is null, then the last message in the chat became unknown. Some new unknown messages might be added to the chat in this case.