```kotlin
package com.example.telegram

import it.tdlight.common.ExceptionHandler
import it.tdlight.common.Init
import it.tdlight.common.ResultHandler
import it.tdlight.jni.TdApi
import it.tdlight.tdlight.ClientManager
import kotlin.io.path.Path
import kotlin.io.path.absolutePathString

class Example {
    val client = ClientManager.create()

    val updateHandler = object : ResultHandler<TdApi.Update> {

        override fun onResult(result: TdApi.Object?) {
            // handle result
            when (result) {
                is TdApi.AuthorizationStateWaitTdlibParameters -> {
                    client.send(TdApi.SetTdlibParameters().apply {
//                        apiId = System.getenv("TelegramApiId").toInt()
//                        apiHash = System.getenv("TelegramApiHash")
                        databaseDirectory = Path("").resolve("tdlib").absolutePathString()
                    }, {
                        println(it.toString())
                    })
                }
                else -> println(result)
            }

        }
    }

    val updateExceptionHandler = object : ExceptionHandler {
        override fun onException(e: Throwable) {
            // handle exception
            throw e
        }
    }

    val defaultExceptionHandler = object : ExceptionHandler {
        override fun onException(e: Throwable) {
            // handle exception
            throw e
        }
    }

    fun main() {
        // Start the client
        client.initialize(updateHandler, updateExceptionHandler, defaultExceptionHandler)
        //.blockUntilClientIsReady()

        // Send a message to a Telegram chat
        val chatId: Long = 667900586 // Replace with a valid chat ID
        val message = TdApi.InputMessageText(
            TdApi.FormattedText("Hello, world!", null),
            false,
            true
        )

        client.execute(TdApi.SendMessage(
            chatId, // long chatId
            0, // long messageThreadId
            0, // long replyToMessageId
            null, // MessageSendOptions options
            null, //  ReplyMarkup replyMarkup
            message // InputMessageContent inputMessageContent
        ))

        // Close the client
        client.execute(TdApi.Close())
    }

}

fun main() {
    Init.start()
    Example().main()
}
```