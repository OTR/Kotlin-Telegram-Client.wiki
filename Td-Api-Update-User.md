# Class `TdApi.UpdateUser`

## Description

Some data of a user has changed. This update is guaranteed to come before the user identifier is returned to the client.
This update is sent whenever the user profile information is updated.

## Property

 * `user`: **[[TdApi.User|Td-Api-User]]** - New data about the user.

## Example

```kotlin
// Assume 'update' is an instance of UpdateUser
if (update.isSelf) {
    // Update about the current user
    val user = update.user
    // Do something with the updated user information
} else {
    // Update about another user
    val user = update.user
    // Do something with the updated user information
}
```

In this example, we use an if statement to check whether the UpdateUser is about the current user or another user. If it's about the current user, we retrieve the updated user information using the user field of the UpdateUser object. Otherwise, we retrieve the updated user information and do something with it.

## Reference

 * [Generated docs for `TdApi.UpdateUser`](https://tdlight-team.github.io/tdlight-docs/tdlight.api/it/tdlight/jni/TdApi.UpdateUser.html)
 * [Generated docs for `TdApi.User`](https://tdlight-team.github.io/tdlight-docs/tdlight.api/it/tdlight/jni/TdApi.User.html)