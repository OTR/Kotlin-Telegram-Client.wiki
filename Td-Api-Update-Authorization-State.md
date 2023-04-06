# Class `TdApi.UpdateAuthorizationState`

[Td Light Java generated docs](https://tdlight-team.github.io/tdlight-docs/tdlight.api/it/tdlight/jni/TdApi.UpdateAuthorizationState.html)

Represents an incoming update about the authorization state of the user.

## Properties

| Name | Type | Description |
|------|------|-------------|
| `authorizationState` | `TdApi.AuthorizationState` | New authorization state. May be null |

## Possible values of `authorizationState`

| Name | Type | Description |
| --- | --- | --- |
| Closed | `TdApi.AuthorizationStateClosed` | The user is no longer authorized |
| Closing | `TdApi.AuthorizationStateClosing` | The user is closing the session with the server |
| Logging Out | `TdApi.AuthorizationStateLoggingOut` | The user is logging out |
| Ready | `TdApi.AuthorizationStateReady` | The user is authorized and ready to use the application |
| Wait Code | `TdApi.AuthorizationStateWaitCode` | The user is waiting for the authentication code to be delivered via existing Mobile or Desktop Client |
| Wait Encryption Key | `TdApi.AuthorizationStateWaitEncryptionKey` | **DEPRECATED** The user is currently waiting for the first message to be delivered to the secret chat |
| Wait Other Device Confirmation | `TdApi.AuthorizationStateWaitOtherDeviceConfirmation` | The user is waiting for confirmation from another device |
| Wait Password | `TdApi.AuthorizationStateWaitPassword` | The user is waiting for the user's password to be entered |
| Wait Phone Number | `TdApi.AuthorizationStateWaitPhoneNumber` | The user is waiting for the phone number to be confirmed |
| Wait Registration | `TdApi.AuthorizationStateWaitRegistration` | The user is waiting for registration to be completed |

```kotlin
val authorizationState: TdApi.AuthorizationState = TdApi.UpdateAuthorizationState.authorizationState
when (authorizationState) {
    is TdApi.AuthorizationStateWaitCode -> println("Waiting for the user to enter the authentication code.")
    is TdApi.AuthorizationStateReady -> println("The user is authorized.")
    else -> println("Unexpected authorization state: $authorizationState")
}
```

