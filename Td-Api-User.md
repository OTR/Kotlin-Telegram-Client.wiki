# Class `TdApi.User`

## Description

Represents a user.

## Property

| Field          | Type       | Description                                                       |
| -------------- | ---------- | ----------------------------------------------------------------- |
| `user`         | `User`     | New user profile information.                                     |
| `isSelf`       | `Boolean`  | Whether the update is about the current user.                     |
| `isContact`    | `Boolean`  | Whether the user is a contact of the current user.                 |
| `isMutualContact` | `Boolean`  | Whether the user is a mutual contact of the current user.          |
| `isDeleted`    | `Boolean`  | Whether the user is deleted.                                      |
| `isBot`        | `Boolean`  | Whether the user is a bot.                                        |
| `isVerified`   | `Boolean`  | Whether the user is verified.                                     |
| `restrictionReason` | `String` | If non-empty, contains a human-readable description of the reason why access to this user must be restricted. |

## Fields

- `user`: A `User` object representing the new user profile information.
- `isSelf`: A `Boolean` value indicating whether the update is about the current user.
- `isContact`: A `Boolean` value indicating whether the user is a contact of the current user.
- `isMutualContact`: A `Boolean` value indicating whether the user is a mutual contact of the current user.
- `isDeleted`: A `Boolean` value indicating whether the user is deleted.
- `isBot`: A `Boolean` value indicating whether the user is a bot.
- `isVerified`: A `Boolean` value indicating whether the user is verified.
- `restrictionReason`: A `String` value containing a human-readable description of the reason why access to this user must be restricted, if applicable.

## Example

## Reference

 * [Generated docs for `TdApi.User`](https://tdlight-team.github.io/tdlight-docs/tdlight.api/it/tdlight/jni/TdApi.User.html)