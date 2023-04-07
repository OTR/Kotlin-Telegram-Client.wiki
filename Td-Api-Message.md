# Class `TdApi.Message`

## Description

## Properties

 * `id` : **Long** - Message identifier; unique for the chat to which the message belongs.
 * `senderId` : **[[TdApi.MessageSender|Td-Api-Message-Sender]]** - Identifier of the sender of the message.
 * `chatId` : **Long** - Chat identifier. _The same as the senderId?_
 * `date` : **Int** - Point in time (Unix timestamp) when the message was sent.
 * `content` : **[[TdApi.MessageContent|Td-Api-Message-Content]]** - Contains the content of a message (abstract base class).

## Example

```kotlin
```

## Reference

 * [Generated docs of `TdApi.Message`](https://tdlight-team.github.io/tdlight-docs/tdlight.api/it/tdlight/jni/TdApi.Message.html)
 * [Generated docs of `TdApi.MessageSender`](https://tdlight-team.github.io/tdlight-docs/tdlight.api/it/tdlight/jni/TdApi.MessageSender.html)
 * [Generated docs of `TdApi.MessageContent`](https://tdlight-team.github.io/tdlight-docs/tdlight.api/it/tdlight/jni/TdApi.MessageContent.html)
