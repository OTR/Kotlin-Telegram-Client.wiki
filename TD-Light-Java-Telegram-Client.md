# Package

```java
package it.tdlight.common;
```

# Interface signature:

```java
public interface TelegramClient {
    // ...
}
```

## Public methods:

### `Initialize` method

#### 

**_Initialize the client synchronously._**

* _@param `updatesHandler`          Handler in which the updates are received_
* _@param `updateExceptionHandler`  Handler in which the errors from updates are received_
* _@param `defaultExceptionHandler` Handler that receives exceptions triggered in a handler_

```java
public interface TelegramClient {
// ...
    void initialize(UpdatesHandler updatesHandler,
                    ExceptionHandler updateExceptionHandler,
                    ExceptionHandler defaultExceptionHandler);
// ...
}
```

#### Default `initialize` method

### `Send` method

#### 

**_Sends a request to the TDLib._**

* _@param `query`            Object representing a query to the TDLib._
* _@param `resultHandler`    Result handler with onResult method which will be called with result of the query or with TdApi.Error as parameter. If it is null, nothing will be called._
* _@param `exceptionHandler` Exception handler with onException method which will be called on exception thrown from resultHandler. If it is null, then defaultExceptionHandler will be called._
* _@throws `NullPointerException` if query is null._

```java
public interface TelegramClient {
// ...
    <R extends TdApi.Object> void send(TdApi.Function<R> query,
                                       ResultHandler<R> resultHandler,
                                       ExceptionHandler exceptionHandler);
// ...
}
```

#### Default `send` method

**_Sends a request to the TDLib with an empty ExceptionHandler._**

```java
public interface TelegramClient {
// ...
    default <R extends TdApi.Object> void send(TdApi.Function<R> query,
                                               ResultHandler<R> resultHandler) {
        send(query, resultHandler, null);
    }
// ...
}
```

### `Execute` method

**_Synchronously executes a TDLib request. Only a few marked accordingly requests can be executed synchronously._**

* _@param `query` Object representing a query to the TDLib._
* _@return request result or `TdApi.Error`._
* _@throws _NullPointerException_ if query is null._

```java
public interface TelegramClient {
// ...
    <R extends TdApi.Object> TdApi.Object execute(TdApi.Function<R> query);
// ...
}
```

# Usage

```kotlin
import it.tdlight.common.TelegramClient
import it.tdlight.tdlight.ClientManager

val client: TelegramClient = ClientManager.create()

client.initialize(onUpdate(authorized), onError, onError)
client.send(TdApi.ImportContacts(arrayOf(contact)))
client.send(TdApi.CreatePrivateChat(userId, false))
client.send(TdApi.SendMessage(chatId, inputMessageContent))
```