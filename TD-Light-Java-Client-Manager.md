# Package

```java
package it.tdlight.tdlight;
```

# Class signature:

_Interface for interaction with TDLight._

```java
public class ClientManager extends CommonClientManager {
    // ...
}
```

## Constructors:

No constructors

## Public methods:

### Create method

_Returns `TelegramClient` instance_

```java
public static TelegramClient create() {
    // ...
}
```

### Create Reactive method

```java
public static ReactiveTelegramClient createReactive() {
    // ...
}
```

# Usage

```kotlin
import it.tdlight.common.TelegramClient
import it.tdlight.tdlight.ClientManager

val client: TelegramClient = ClientManager.create()
```