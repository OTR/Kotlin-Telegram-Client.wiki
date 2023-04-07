# Class `TdApi.TextEntityType`

## Description

Represents entities contained in the text. Entities can be nested, but must not mutually intersect with each other. `Pre`, `Code` and `PreCode` entities can't contain other entities. `Bold`, `Italic`, `Underline` and `Strikethrough` entities can contain and to be contained in all other entities. All other entities can't contain each other.

Only `*MentionName`, `*PreCode` and `*TextUrl` has public properties, other subclasses are just empty classes.

# Class `TdApi.TextEntityTypeMentionName`


## Property

 * `userId` : **Long** - 

## Reference

[TdApi.TextEntityTypeMentionName](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.TextEntityTypeMentionName.html)

# Class `TdApi.TextEntityTypePreCode`

## Property

 * `language` : **String** - 

## Reference

# Class `TdApi.TextEntityTypeTextUrl`

## Property

 * `url` : **String** - 

## Reference

## Other subclasses are:

 * [`TdApi.TextEntityTypeBold`](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.TextEntityTypeBold.html) - represents ...

 * [`TdApi.TextEntityTypeBotCommand`](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.TextEntityTypeBotCommand.html) - represents

 * [`TdApi.TextEntityTypeCashtag`](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.TextEntityTypeCashtag.html) - represents

 * [`TdApi.TextEntityTypeCode`](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.TextEntityTypeCode.html) - represents

 * [`TdApi.TextEntityTypeEmailAddress`](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.TextEntityTypeEmailAddress.html) - represents

 * [`TdApi.TextEntityTypeHashtag`](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.TextEntityTypeHashtag.html) - represents

 * [`TdApi.TextEntityTypeItalic`](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.TextEntityTypeItalic.html) - represents

 * [`TdApi.TextEntityTypeMention`](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.TextEntityTypeMention.html) - represents

 * [`TdApi.TextEntityTypePhoneNumber`](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.TextEntityTypePhoneNumber.html) - represents

 * [`TdApi.TextEntityTypePre`](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.TextEntityTypePre.html) - represents

 * [`TdApi.TextEntityTypeStrikethrough`](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.TextEntityTypeStrikethrough.html) - represents

 * [`TdApi.TextEntityTypeUnderline`](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.TextEntityTypeUnderline.html) - represents

 * [`TdApi.TextEntityTypeUrl`](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.TextEntityTypeUrl.html) - represents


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