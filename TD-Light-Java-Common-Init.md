# Package

```java
package it.tdlight.common;
```

# Class signature:

Init class to successfully initialize Tdlib

```java
public final class Init {
    /// ...
}
```

## Constructors:

No constructors

## Pubic class methods:

### Start method

Initialize Tdlib

Throws `CantLoadLibrary` An exception that is thrown when the LoadLibrary class fails to load the library.	

```java
public static void start() throws CantLoadLibrary {
    // ... 
}
```

# Usage:

```kotlin
import it.tdlight.common.Init

Init.start()
```

