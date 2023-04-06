# Class `TdApi.UpdateChatPosition`

## Description

Represents an update about the new position of a chat in a chat list.

## Properties

 * `chatId`: the identifier of the chat which position has been changed.
 * `position`: the new chat position in the list of chats.

The position field is an object of the `TdApi.ChatPosition` class, which contains the following properties:

 * `list`: the chat list in which the chat was moved.
 * `order`: the new order of the chat in the chat list.
 * `isPinned`: a Boolean flag indicating whether the chat is pinned in the chat list. If true, the chat will be displayed at the top of the list.

This update is sent by the TDLib whenever the position of a chat is changed in one of the chat lists. The client can use this update to update the display order of chats in the user interface.