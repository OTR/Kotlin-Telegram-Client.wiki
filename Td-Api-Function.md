# Class `TdApi.Function<R>`

This class is a base class for all TDLib interface function-classes.

`TdApi.Function` is a class in TDLib Telegram API that represents a function call. Each function in the TDLib API is represented as an instance of `TdApi.Function`. The `TdApi.Function` class has the following attributes:

 * `function_name` - A string that represents the name of the function being called.
 * `input` - A dictionary that contains the input parameters for the function being called.
 * `extra` - An object that represents any additional data that needs to be passed along with the function call.

The TdApi.Function class has the following methods:

 * `to_dict()` - Returns a dictionary representation of the TdApi.Function object.
 * `from_dict(data: dict)` - Creates a `TdApi.Function` object from a dictionary.

To use the TdApi.Function class, developers need to first create an instance of the class and set the appropriate input parameters. For example, to send a message to a Telegram user, developers can create a TdApi.Function object with the function_name `sendMessage` and the input parameters `chat_id` and `text`:

```kotlin
function = TdApi.Function(
    function_name='sendMessage',
    input={'chat_id': 12345, 'text': 'Hello, World!'}
)
```

The `TdApi.Function` object can then be passed to the TDLib client's `send()` method to send the function call to the Telegram server:

```kotlin
client.send(function)
```

When the function call is complete, the TDLib client will receive a response from the Telegram server. The response will be an instance of the `TdApi.Object` class, which contains the result of the function call.

In summary, the `TdApi.Function` class is a key component of the TDLib Telegram API, allowing developers to make function calls to the Telegram server and receive responses from the server. By setting the appropriate input parameters and passing the `TdApi.Function` object to the TDLib client's `send()` method, developers can interact with the Telegram API and build custom Telegram applications.

## Reference

 * [TdApi.Function<R>](https://tdlight-team.github.io/tdlight-docs/tdlight.api/it/tdlight/jni/TdApi.Function.html)
 * [TdApi.Function](https://tdlibx.github.io/td/docs/org/drinkless/td/libcore/telegram/TdApi.Function.html)
 * [Core Telegram ref](https://core.telegram.org/tdlib/docs/classtd_1_1td__api_1_1_function.html)
 * [TD Java Interface](https://core.telegram.org/tdlib/Java_Interface)