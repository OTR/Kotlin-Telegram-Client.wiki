# Class `TdApi.TextEntityType`

## Description

Represents entities contained in the text. Entities can be nested, but must not mutually intersect with each other. `Pre`, `Code` and `PreCode` entities can't contain other entities. `Bold`, `Italic`, `Underline` and `Strikethrough` entities can contain and to be contained in all other entities. All other entities can't contain each other.

Only `*MentionName`, `*PreCode` and `*TextUrl` has public properties, other subclasses are just empty classes.

# Class `TdApi.TextEntityTypeMentionName`


## Property

## Reference

# Class `TdApi.TextEntityTypeMentionName`

## Property

## Reference

# Class `TdApi.TextEntityTypeMentionName`

## Property

## Reference

## Other subclasses are:

 * ``

 * ``

 * ``

 * ``

 * ``

 * ``

 * ``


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