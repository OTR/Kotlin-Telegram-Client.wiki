# Class `TdApi.Function<R>`

This class is a base class for all TDLib interface function-classes.

`TdApi.Function` is a class in TDLib Telegram API that represents a function call. Each function in the TDLib API is represented as an instance of `TdApi.Function`.

To use the `TdApi.Function` class, developers need to first create an instance of the class and set the appropriate input parameters. For example, to send a message to a Telegram user, developers can create a `TdApi.SendMessage` object with the input parameters `chatId` and `inputMessageContent`:

The `TdApi.Function` object can then be passed to the TDLib client's `send()` method to send the function call to the Telegram server:

```kotlin
val client: TelegramClient = ClientManager.create()
// ...
// configure and initialize the client
// ...
// Build a send message request
val sendMessageQuery: TdApi.SendMessage = TdApi.SendMessage().apply {
    chatId = 42424242L
    inputMessageContent = TdApi.InputMessageText().apply {
        text = TdApi.FormattedText().apply { text = "Hello, World!" }
    }
}
// Call client's send method
client.send(sendMessageQuery, ResultHandler<TdApi.Message> { 
    // ...
    // handle result of the Send Message Function call
})
```

When the function call is complete, the TDLib client will receive a response from the Telegram server. The response will be an instance of the `TdApi.Object` class, which contains the result of the function call.

In summary, the `TdApi.Function` class is a key component of the TDLib Telegram API, allowing developers to make function calls to the Telegram server and receive responses from the server. By setting the appropriate input parameters and passing the `TdApi.Function` object to the TDLib client's `send()` method, developers can interact with the Telegram API and build custom Telegram applications.

## See also

### Defenition of client's `send` method

```kotlin
/**
 * Sends a request to the TDLib.
 *
 * @param query            Object representing a query to the TDLib.
 * @param resultHandler    Result handler with onResult method which will be called with result of the query or with
 *                         TdApi.Error as parameter. If it is null, nothing will be called.
 * @param exceptionHandler Exception handler with onException method which will be called on exception thrown from
 *                         resultHandler. If it is null, then defaultExceptionHandler will be called.
 * @throws NullPointerException if query is null.
 */
<R extends TdApi.Object> void send(TdApi.Function<R> query,
        ResultHandler<R> resultHandler,
        ExceptionHandler exceptionHandler);
```

## Reference

 * [TdApi.Function<R>](https://tdlight-team.github.io/tdlight-docs/tdlight.api/it/tdlight/jni/TdApi.Function.html)
 * [TdApi.Function](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.Function.html)
 * [Core Telegram ref](https://core.telegram.org/tdlib/docs/classtd_1_1td__api_1_1_function.html)
 * [TD Java Interface](https://core.telegram.org/tdlib/Java_Interface)
 * [Generated docs for `TdApi.SendMessage`](https://tdlight-team.github.io/tdlight-docs/tdlight.api/it/tdlight/jni/TdApi.SendMessage.html)
 * [Generated docs for Client's `send` method](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/Client.html#send-org.drinkless.td.libcore.telegram.TdApi.Function-org.drinkless.td.libcore.telegram.Client.ResultHandler-)
 * [Generated docs for Client's `ResultHandler`](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/Client.ResultHandler.html)