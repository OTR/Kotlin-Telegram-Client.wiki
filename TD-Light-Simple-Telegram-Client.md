# Class `SimpleTelegramClient`

## Description

This class provides a simple way to interact with the Telegram Database Library (TDLib).

## Constructor

```java
public SimpleTelegramClient(TDLibSettings settings)
```

## Class instance Public Properties

### 

```java
@Override
public void getAuthenticationData(Consumer<AuthenticationData> result)
```

## Static Public Properties

### `LOG` field

```java
public static final Logger LOG = LoggerFactory.getLogger(SimpleTelegramClient.class);
```

### `blockingExecutor` field

```java
public static ExecutorService blockingExecutor = Executors.newSingleThreadExecutor();
```

## Example

## Reference

 * [Example of usage SimpleTelegramClient by TD Light Team](https://github.com/tdlight-team/tdlight-java/blob/master/example/src/main/java/it/tdlight/example/Example.java)
 * [Source code of SimpleTelegramClient class](https://github.com/tdlight-team/tdlight-java/blob/master/src/main/java/it/tdlight/client/SimpleTelegramClient.java)