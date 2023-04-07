# Class `TdApi.MessageContent`

## Description

Contains the content of a message. Abstract base class that have the following subclasses:

## Reference

 * [Generated docs of `TdApi.MessageContent`](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.MessageContent.html)

# Class `TdApi.MessageText`

Represents a text message.

## Properties

 * `text` : **[[TdApi.FormattedText|Td-Api-Formatted-Text]]** - A text of the message with some entities.
 * `webPage` : **[[TdApi.WebPage|Td-Api-Web-Page]]** - A preview of the web page that's mentioned in the text; may be null.

## Reference

[Generated docs for `TdApi.MessageText`](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.MessageText.html)

[Generated docs for `TdApi.FormattedText`](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.FormattedText.html)

## Example

```kotlin
// This class is an abstract base class. Contains the content of a message.
val content: TdApi.MessageContent = message.content
when (content) {
    is TdApi.MessageText -> {
        // A preview of the web page that's mentioned in the text; may be null.
        val webPage: TdApi.WebPage = content.webPage
        // A text with some entities.
        val formattedText: TdApi.FormattedText = content.text
    }
}
```

#### References to other subclasses

 * [TdApi.MessageAnimation](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.MessageAnimation.html)
 * [TdApi.MessageAudio](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.MessageAudio.html)
 * [TdApi.MessageBasicGroupChatCreate](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.MessageBasicGroupChatCreate.html)
 * [TdApi.MessageCall](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.MessageCall.html)
 * [TdApi.MessageChatAddMembers](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.MessageChatAddMembers.html)
 * [TdApi.MessageChatChangePhoto](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.MessageChatChangePhoto.html)
 * [TdApi.MessageChatChangeTitle](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.MessageChatChangeTitle.html)
 * [TdApi.MessageChatDeleteMember](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.MessageChatDeleteMember.html)
 * [TdApi.MessageChatDeletePhoto](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.MessageChatDeletePhoto.html)
 * [TdApi.MessageChatJoinByLink](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.MessageChatJoinByLink.html)
 * [TdApi.MessageChatSetTtl](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.MessageChatSetTtl.html)
 * [TdApi.MessageChatUpgradeFrom](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.MessageChatUpgradeFrom.html)
 * [TdApi.MessageChatUpgradeTo](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.MessageChatUpgradeTo.html)
 * [TdApi.MessageContact](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.MessageContact.html)
 * [TdApi.MessageContactRegistered](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.MessageContactRegistered.html)
 * [TdApi.MessageCustomServiceAction](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.MessageCustomServiceAction.html)
 * [TdApi.MessageDocument](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.MessageDocument.html)
 * [TdApi.MessageExpiredPhoto](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.MessageExpiredPhoto.html)
 * [TdApi.MessageExpiredVideo](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.MessageExpiredVideo.html)
 * [TdApi.MessageGame](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.MessageGame.html)
 * [TdApi.MessageGameScore](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.MessageGameScore.html)
 * [TdApi.MessageInvoice](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.MessageInvoice.html)
 * [TdApi.MessageLocation](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.MessageLocation.html)
 * [TdApi.MessagePassportDataReceived](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.MessagePassportDataReceived.html)
 * [TdApi.MessagePassportDataSent](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.MessagePassportDataSent.html)
 * [TdApi.MessagePaymentSuccessful](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.MessagePaymentSuccessful.html)
 * [TdApi.MessagePaymentSuccessfulBot](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.MessagePaymentSuccessfulBot.html)
 * [TdApi.MessagePhoto](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.MessagePhoto.html)
 * [TdApi.MessagePinMessage](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.MessagePinMessage.html)
 * [TdApi.MessagePoll](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.MessagePoll.html)
 * [TdApi.MessageScreenshotTaken](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.MessageScreenshotTaken.html)
 * [TdApi.MessageSticker](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.MessageSticker.html)
 * [TdApi.MessageSupergroupChatCreate](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.MessageSupergroupChatCreate.html)
 * [TdApi.MessageText](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.MessageText.html)
 * [TdApi.MessageUnsupported](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.MessageUnsupported.html)
 * [TdApi.MessageVenue](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.MessageVenue.html)
 * [TdApi.MessageVideo](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.MessageVideo.html)
 * [TdApi.MessageVideoNote](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.MessageVideoNote.html)
 * [TdApi.MessageVoiceNote](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.MessageVoiceNote.html)
 * [TdApi.MessageWebsiteConnected](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.MessageWebsiteConnected.html)