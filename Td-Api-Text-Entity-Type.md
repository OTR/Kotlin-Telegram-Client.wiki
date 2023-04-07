# Class `TdApi.TextEntityType`

## Description

Represents entities contained in the text. Entities can be nested, but must not mutually intersect with each other. `Pre`, `Code` and `PreCode` entities can't contain other entities. `Bold`, `Italic`, `Underline` and `Strikethrough` entities can contain and to be contained in all other entities. All other entities can't contain each other.

Only `*MentionName`, `*PreCode` and `*TextUrl` has public properties, other subclasses are just empty classes.

# Class `TdApi.TextEntityTypeMentionName`

A text shows instead of a raw mention of the user (e.g., when the user has no username).

### Property

 * `userId` : **Long** - Identifier of the mentioned user.

### Reference

[TdApi.TextEntityTypeMentionName](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.TextEntityTypeMentionName.html)

# Class `TdApi.TextEntityTypePreCode`

Text that must be formatted as if inside pre, and code HTML tags.

### Property

 * `language` : **String** - Programming language of the code; as defined by the sender.

### Reference

[TdApi.TextEntityTypePreCode](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.TextEntityTypePreCode.html)

# Class `TdApi.TextEntityTypeTextUrl`

A text description shown instead of a raw URL.

### Property

 * `url` : **String** - HTTP or tg:// URL to be opened when the link is clicked.

### Reference

[TdApi.TextEntityTypeTextUrl](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.TextEntityTypeTextUrl.html)

## Other subclasses are:

 * [`TdApi.TextEntityTypeBold`](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.TextEntityTypeBold.html) - represents a bold text.

 * [`TdApi.TextEntityTypeBotCommand`](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.TextEntityTypeBotCommand.html) - represents a bot command, beginning with "/". This shouldn't be highlighted if there are no bots in the chat.

 * [`TdApi.TextEntityTypeCashtag`](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.TextEntityTypeCashtag.html) - represents a cashtag text, beginning with "$" and consisting of capital english letters (i.e. "$USD").

 * [`TdApi.TextEntityTypeCode`](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.TextEntityTypeCode.html) - represents a text that must be formatted as if inside a code HTML tag.

 * [`TdApi.TextEntityTypeEmailAddress`](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.TextEntityTypeEmailAddress.html) - represents an email address.

 * [`TdApi.TextEntityTypeHashtag`](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.TextEntityTypeHashtag.html) - represents a hashtag text, beginning with "#".

 * [`TdApi.TextEntityTypeItalic`](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.TextEntityTypeItalic.html) - represents an italic text.

 * [`TdApi.TextEntityTypeMention`](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.TextEntityTypeMention.html) - represents a mention of a user by their username.

 * [`TdApi.TextEntityTypePhoneNumber`](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.TextEntityTypePhoneNumber.html) - represents a phone number.

 * [`TdApi.TextEntityTypePre`](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.TextEntityTypePre.html) - represents a text that must be formatted as if inside a pre HTML tag.

 * [`TdApi.TextEntityTypeStrikethrough`](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.TextEntityTypeStrikethrough.html) - represents a strikethrough text.

 * [`TdApi.TextEntityTypeUnderline`](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.TextEntityTypeUnderline.html) - represents an underlined text.

 * [`TdApi.TextEntityTypeUrl`](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.TextEntityTypeUrl.html) - represents an HTTP URL.

## Example

```kotlin

/**
 * Entities contained in the text.
 * Entities can be nested, but must not mutually intersect with each other.
 * Pre, Code and PreCode entities can't contain other entities.
 * Bold, Italic, Underline and Strikethrough entities can contain
 * and to be contained in all other entities.
 * All other entities can't contain each other.
 */
fun someFunThatGetsFormattedText(formattedText: TdApi.FormattedText) {
    val entities: Array<TdApi.TextEntity> = formattedText.entities

    for (entity in entities) {
        // Length of the entity, in UTF-16 code units.
        val entityLength: Int = entity.length
        // Offset of the entity in UTF-16 code units.
        val entityOffset: Int = entity.offset
        // Type of the entity.
        val entityType: TdApi.TextEntityType = entity.type
        when (entityType) {

            is TdApi.TextEntityTypeMentionName -> {
                val userId: Long = entityType.userId
            }
            is TdApi.TextEntityTypePreCode -> {
                val language: String = entityType.language
            }
            is TdApi.TextEntityTypeTextUrl -> {
                val url: String = entityType.url
            }
            // Other types such as Italic, Bold, Underline, Strikethrough
            // has no public properties, so at least you could get their class name
            is TdApi.TextEntityTypeBold -> {
                val typeName: String = entityType.javaClass.simpleName
                    .removePrefix("TextEntityType")
                println("This text entity has $typeName style")
            }
        }
    }
}
```

## Reference

[TdApi.TextEntityType](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.TextEntityType.html)