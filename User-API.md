# users

> Version 1.0

## Path Table

| Method | Path | Description |
| --- | --- | --- |
| GET | [/users](#getusers) |  |
| POST | [/users](#postusers) | Create New User |
| DELETE | [/users/{userId}](#deleteusersuserid) |  |
| GET | [/users/{userId}](#getusersuserid) |  |
| PUT | [/users/{userId}](#putusersuserid) |  |
| GET | [/users/{userId}/avatar](#getusersuseridavatar) | getUserAvatar |
| DELETE | [/users/{userId}/avatar](#deleteusersuseridavatar) |  |
| POST | [/users/{userId}/avatar](#postusersuseridavatar) |  |
| POST | [/users/{userId}/active-status](#postusersuseridactive-status) |  |
| POST | [/users/{userId}/deactivate-idle](#postusersuseriddeactivate-idle) | deactivateIdleUsers |
| GET | [/users/{userId}/presence](#getusersuseridpresence) | getUserPresence |
| POST | [/users/register](#postusersregister) | registerUser |
| GET | [/users/{userId}/status](#getusersuseridstatus) | getUserStatus |
| POST | [/users/{userId}/status](#postusersuseridstatus) | setUserStatus |
| POST | [/users/basic-info](#postusersbasic-info) | updateOwnBasicInfo |
| POST | [/users/{userId}/create-token](#postusersuseridcreate-token) |  |
| GET | [/users/preferences](#getuserspreferences) | getUserPreference |
| POST | [/users/preferences](#postuserspreferences) | setUserPreferences |
| POST | [/users/forgot-password](#postusersforgot-password) | forgetUserPassword |
| GET | [/users/username-suggestion](#getusersusername-suggestion) | getUsernameSuggestion |
| POST | [/users/personal-access-token](#postuserspersonal-access-token) | generatePersonalAccessToken |
| GET | [/users/personal-access-token](#getuserspersonal-access-token) | getAccessToken |
| DELETE | [/users/personal-access-token](#deleteuserspersonal-access-token) | deletePersonalAccessToken |
| POST | [/users/regenerate-personal-access-token](#postusersregenerate-personal-access-token) | regeneratePersonalAccessToken |
| POST | [/users/2fa-enable-email](#postusers2fa-enable-email) | enable2faEmail |
| POST | [/users/2fa-send-email-code](#postusers2fa-send-email-code) | send2faEmailCode |
| POST | [/users/2fa-disable-email](#postusers2fa-disable-email) | disable2faEmail |
| GET | [/users/request-data-download](#getusersrequest-data-download) | requestDataDownload |
| POST | [/users/logout-other-clients](#postuserslogout-other-clients) | logoutOtherClients |
| GET | [/users/autocomplete](#getusersautocomplete) | userAutocomplete |
| POST | [/users/remove-other-tokens](#postusersremove-other-tokens) | removeOtherTokens |
| POST | [/users/{userId}/reset-e2e-key](#postusersuseridreset-e2e-key) | resetE2EKey |
| POST | [/users/{userId}/reset-totp](#postusersuseridreset-totp) | resetTOTP |
| GET | [/users/{userId}/teams](#getusersuseridteams) | getUserTeams |
| POST | [/users/{userId}/logout](#postusersuseridlogout) | logoutUser |

## Reference Table

| Name | Path | Description |
| --- | --- | --- |
| User | [#/components/schemas/User](#componentsschemasuser) |  |

## Path Details

***

### [GET]/users

- Description  
Returns list of all user accounts.  


#### Responses

- 200 OK

`application/json`

```ts
{
  user: {
    _id: string
    createdAt: string
    services: {
      password: {
        bcrypt: string
      }
      email2fa: {
        enabled: boolean
        changedAt: string
      }
      email: {
[]
      }
      resume: {
[]
      }
    }
[]
    type: string
    status: string
    active: boolean
[]
    name: string
    lastLogin: string
    statusConnection: string
    utcOffset: number
    username: string
    canViewAllInfo: boolean
  }
  success: boolean
}[]
```

***

### [POST]/users

- Summary  
Create New User

- Description  
Create a new user.

#### RequestBody

- application/json

```ts
{
  email: string
  name: string
  password: string
  username: string
  active: boolean
  bio: string
  nickname: string
  statusText: string
[]
  joinDefaultChannels: boolean
  requirePasswordChange: boolean
  setRandomPassword: boolean
  sendWelcomeEmail: boolean
  verified: boolean
  customFields: boolean
}
```

- application/xml

```ts
{
}
```

- multipart/form-data

```ts
{
  email: string
  name: string
  password: string
  username: string
  active: boolean
  bio: string
  nickname: string
  statusText: string
[]
  joinDefaultChannels: boolean
  requirePasswordChange: boolean
  setRandomPassword: boolean
  sendWelcomeEmail: boolean
  verified: boolean
  customFields: {
  }
}
```

#### Responses

- 200 User Created

`application/json`

```ts
{
  user: {
    email: string
    name: string
    password: string
    username: string
    active: boolean
    bio: string
    nickname: string
    statusText: string
    roles: {
    }[]
    joinDefaultChannels: boolean
    requirePasswordChange: boolean
    setRandomPassword: boolean
    sendWelcomeEmail: boolean
    verified: boolean
    customFields: {
    }
  }
  success: boolean
}
```

- Examples

  - New User Bob Fellow

```json
{
  "value": {
    "id": 12,
    "firstName": "Bob",
    "lastName": "Fellow",
    "email": "bob.fellow@gmail.com",
    "dateOfBirth": "1996-08-24",
    "emailVerified": false,
    "createDate": "2020-11-18"
  }
}
```

***

### [DELETE]/users/{userId}

- Description  
Deletes user with the specified `userId`

#### Parameters(Query)

```ts
userId?: string
```

```ts
username?: string
```

#### Responses

- 200 OK

`application/json`

```ts
{
  success: boolean
}
```

***

### [GET]/users/{userId}

- Description  
Returns user with specified `userId`.

#### Responses

- 200 OK

`application/json`

```ts
{
  user: {
    _id: string
    createdAt: string
    services: {
      password: {
        bcrypt: string
      }
      email2fa: {
        enabled: boolean
        changedAt: string
      }
      email: {
[]
      }
      resume: {
[]
      }
    }
[]
    type: string
    status: string
    active: boolean
[]
    name: string
    lastLogin: string
    statusConnection: string
    utcOffset: number
    username: string
    canViewAllInfo: boolean
  }
  success: boolean
}
```

- Examples

  - Example

```json
{
  "value": {
    "id": 142,
    "firstName": "Alice",
    "lastName": "Smith",
    "email": "alice.smith@gmail.com",
    "dateOfBirth": "1997-10-31",
    "emailVerified": true,
    "signUpDate": "2019-08-24"
  }
}
```

***

### [PUT]/users/{userId}

- Description  
Updates user with the specified `userId`

#### RequestBody

- application/json

```ts
{
  data: {
    user: {
      _id: string
      createdAt: string
      services: {
        password: {
          bcrypt: string
        }
        email2fa: {
          enabled: boolean
          changedAt: string
        }
        email: {
[]
        }
        resume: {
[]
        }
      }
[]
      type: string
      status: string
      active: boolean
[]
      name: string
      lastLogin: string
      statusConnection: string
      utcOffset: number
      username: string
      canViewAllInfo: boolean
    }
    success: boolean
  }
}
```

#### Responses

- 200 OK

`application/json`

```ts
{
  user: {
    user: {
      _id: string
      createdAt: string
      services: {
        password: {
          bcrypt: string
        }
        email2fa: {
          enabled: boolean
          changedAt: string
        }
        email: {
[]
        }
        resume: {
[]
        }
      }
[]
      type: string
      status: string
      active: boolean
[]
      name: string
      lastLogin: string
      statusConnection: string
      utcOffset: number
      username: string
      canViewAllInfo: boolean
    }
    success: boolean
  }
  success: boolean
}
```

***

### [GET]/users/{userId}/avatar

- Summary  
getUserAvatar

#### Responses

- 200 OK

`application/json`

```ts
{
  statusCode: number
  body: string
}
```

- Examples

  - Example

```json
{
  "value": {
    "statusCode": 307,
    "body": "avatar-url.png"
  }
}
```

***

### [DELETE]/users/{userId}/avatar

- Description  
Resets avatar of user with specified `userId` / `username`. If specified `userId` is not the callers and the caller does not have permissions to reset other users' avatar, access is denied.

#### Parameters(Query)

```ts
userId / username: string
```

#### Responses

- 200 OK

`application/json`

```ts
{
  success: boolean
}
```

`application/xml`

```ts
{
}
```

- 401 Unauthorized

`application/json`

```ts
{
  success: boolean
}
```

***

### [POST]/users/{userId}/avatar

- Description  
Sets avatar picture for user with specified `userId` / `username`. If no user is specified, sets avatar for caller.

#### RequestBody

- application/json

```ts
{
  userId?: string
  username?: string
  avatarUrl: string
}
```

#### Responses

- 200 OK

`application/json`

```ts
{
  success: boolean
}
```

- 400 Bad Request

`application/json`

```ts
{
  success: boolean
  error: string
}
```

- Examples

  - No image

```json
{
  "value": {
    "success": true,
    "error": "string"
  }
}
```

  - No user with id

```json
{
  "value": {
    "success": true,
    "error": "The optional `userId` or `username` param provided does not match any users"
  }
}
```

- 405 Method Not Allowed

`application/json`

```ts
{
  success: boolean
  error: string
}
```

- Examples

  - Example

```json
{
  "value": {
    "success": false,
    "error": "Change avatar is not allowed."
  }
}
```

***

### [POST]/users/{userId}/active-status

- Description  
Sets the active status of the user.

#### RequestBody

- application/json

```ts
{
  activeStatus: boolean
  confirmRelinquish: boolean
}
```

#### Responses

- 200 OK

`application/json`

```ts
{
  user: {
    user: {
      _id: string
      createdAt: string
      services: {
        password: {
          bcrypt: string
        }
        email2fa: {
          enabled: boolean
          changedAt: string
        }
        email: {
[]
        }
        resume: {
[]
        }
      }
[]
      type: string
      status: string
      active: boolean
[]
      name: string
      lastLogin: string
      statusConnection: string
      utcOffset: number
      username: string
      canViewAllInfo: boolean
    }
    success: boolean
  }
  success: boolean
}
```

- 401 Unauthorized

`application/json`

```ts
{
  success: boolean
}
```

***

### [POST]/users/{userId}/deactivate-idle

- Summary  
deactivateIdleUsers

- Description  
Deactivates user accounts that have been idle the the specified amount of days.   
  
Optional: Deactivate user accounts with a specified `role`.  
  
Returns: Count of deactivated accounts.

#### RequestBody

- application/json

```ts
{
  daysIdle: number
  role: string
}
```

#### Responses

- 200 OK

`application/json`

```ts
{
  count: number
  success: boolean
}
```

- 401 Unauthorized

`application/json`

```ts
{
  success: boolean
}
```

***

### [GET]/users/{userId}/presence

- Summary  
getUserPresence

- Description  
Returns presence of user with specified `userId` / `username`. If no user is specified, returns all users' presence.

#### Parameters(Query)

```ts
from?: string
```

#### RequestBody

- application/json

```ts
{
  presence: string
  connectionStatus: string
  lastLogin: string
  success: boolean
}
```

#### Responses

***

### [POST]/users/register

- Summary  
registerUser

- Description  
Registers new user with `username`, `email`, `password` and `name`.

#### RequestBody

- application/json

```ts
{
  username: string
  email: string
  pass: string
  name: string
}
```

#### Responses

- 200 OK

`application/json`

```ts
{
  user: {
    _id: string
    type: string
    status: string
    active: boolean
    name: string
    utcOffset: number
    username: string
  }
  success: boolean
}
```

- 400 Bad Request

`application/json`

```ts
{
  success: boolean
  error: string
}
```

- Examples

  - Logged in user calls registration.

```json
{
  "value": {
    "success": false,
    "error": "Logged in users can not register again."
  }
}
```

  - Username already exists

```json
{
  "value": {
    "success": false,
    "error": "Username is already in use."
  }
}
```

***

### [GET]/users/{userId}/status

- Summary  
getUserStatus

- Description  
Returns status of user with the specified `userId`. If no `userId` exists, returns stauts or caller.

#### Responses

- 200 OK

`application/json`

```ts
{
  message: string
  connectionStatus: string
  status: string
  success: boolean
}
```

- Examples

  - Example

```json
{
  "value": {
    "message": "",
    "connectionStatus": "online",
    "status": "away",
    "success": true
  }
}
```

***

### [POST]/users/{userId}/status

- Summary  
setUserStatus

- Description  
Sets status of user with specified `userId` / `username`.

#### Parameters(Query)

```ts
userId / username?: string
```

#### RequestBody

- application/json

```ts
{
  message: string
  status?: string
}
```

#### Responses

- 200 OK

`application/json`

```ts
{
  success: boolean
}
```

- 401 Unauthorized

`application/json`

```ts
{
  success: boolean
}
```

***

### [POST]/users/basic-info

- Summary  
updateOwnBasicInfo

- Description  
Updates caller's basic info and returns updated User.

#### RequestBody

- application/json

```ts
{
  data: {
    email: string
    newPassword: string
    // Needs to be encrypted in SHA256
    currentPassword: string
    username: string
    name: string
  }
}
```

#### Responses

- 200 OK

`application/json`

```ts
{
  user: {
    user: {
      _id: string
      createdAt: string
      services: {
        password: {
          bcrypt: string
        }
        email2fa: {
          enabled: boolean
          changedAt: string
        }
        email: {
[]
        }
        resume: {
[]
        }
      }
[]
      type: string
      status: string
      active: boolean
[]
      name: string
      lastLogin: string
      statusConnection: string
      utcOffset: number
      username: string
      canViewAllInfo: boolean
    }
    success: boolean
  }
  success: boolean
}
```

- Examples

  - Example

```json
{
  "value": {
    "user": {
      "id": 142,
      "firstName": "Alice",
      "lastName": "Smith",
      "email": "alice.smith@gmail.com",
      "dateOfBirth": "1997-10-31",
      "emailVerified": true,
      "signUpDate": "2019-08-24"
    },
    "success": true
  }
}
```

***

### [POST]/users/{userId}/create-token

- Description  
To be able to use this endpoint you must set the `ENV VAR (CREATE_TOKENS_FOR_USERS=true)`.

#### Responses

- 200 OK

***

### [GET]/users/preferences

- Summary  
getUserPreference

- Description  
Returns user preferences of the caller.

#### Responses

- 200 OK

`application/json`

```ts
{
  preferences: {
    newRoomNotification: string
    newMessageNotification: string
    muteFocusedConversations: boolean
    useEmojis: boolean
    convertAsciiEmoji: boolean
    saveMobileBandwidth: boolean
    collapseMediaByDefault: boolean
    autoImageLoad: boolean
    emailNotificationMode: string
    roomsListExhibitionMode: string
    unreadAlert: boolean
    notificationsSoundVolume: number
    desktopNotifications: string
    mobileNotifications: string
    enableAutoAway: boolean
[]
    desktopNotificationDuration: number
    viewMode: number
    hideUsernames: boolean
    hideRoles: boolean
    hideAvatars: boolean
    hideFlexTab: boolean
    sendOnEnter: string
    roomCounterSidebar: boolean
  }
  success: boolean
}
```

- Examples

  - Example

```json
{
  "value": {
    "preferences": {
      "newRoomNotification": "door",
      "newMessageNotification": "chime",
      "muteFocusedConversations": true,
      "useEmojis": true,
      "convertAsciiEmoji": true,
      "saveMobileBandwidth": true,
      "collapseMediaByDefault": false,
      "autoImageLoad": true,
      "emailNotificationMode": "all",
      "roomsListExhibitionMode": "category",
      "unreadAlert": true,
      "notificationsSoundVolume": 100,
      "desktopNotifications": "default",
      "mobileNotifications": "default",
      "enableAutoAway": true,
      "highlights": [],
      "desktopNotificationDuration": 0,
      "viewMode": 0,
      "hideUsernames": false,
      "hideRoles": false,
      "hideAvatars": false,
      "hideFlexTab": false,
      "sendOnEnter": "normal",
      "roomCounterSidebar": false
    },
    "success": true
  }
}
```

***

### [POST]/users/preferences

- Summary  
setUserPreferences

- Description  
Sets user preferences of user with specified `userId`.

#### RequestBody

- application/json

```ts
{
  userId: string
  data: {
    newRoomNotification: string
    newMessageNotification: string
    muteFocusedConversations: boolean
    useEmojis: boolean
    convertAsciiEmoji: boolean
    saveMobileBandwidth: boolean
    collapseMediaByDefault: boolean
    autoImageLoad: boolean
    emailNotificationMode: string
    roomsListExhibitionMode: string
    unreadAlert: boolean
    notificationsSoundVolume: number
    desktopNotifications: string
    mobileNotifications: string
    enableAutoAway: boolean
[]
    desktopNotificationDuration: number
    desktopNotificationRequireInteraction: boolean
    viewMode: number
    hideUsernames: boolean
    hideRoles: boolean
    hideAvatars: boolean
    hideFlexTab: boolean
    sendOnEnter: string
    roomCounterSidebar: boolean
  }
}
```

#### Responses

- 200 OK

`application/json`

```ts
{
  success: boolean
  user: {
    _id: string
    settings: {
      preferences: {
        newRoomNotification: string
        newMessageNotification: string
        muteFocusedConversations: boolean
        useEmojis: boolean
        convertAsciiEmoji: boolean
        saveMobileBandwidth: boolean
        collapseMediaByDefault: boolean
        autoImageLoad: boolean
        emailNotificationMode: string
        roomsListExhibitionMode: string
        unreadAlert: boolean
        notificationsSoundVolume: number
        desktopNotifications: string
        mobileNotifications: string
        enableAutoAway: boolean
[]
        desktopNotificationDuration: number
        desktopNotificationRequireInteraction: boolean
        viewMode: number
        hideUsernames: boolean
        hideRoles: boolean
        hideAvatars: boolean
        hideFlexTab: boolean
        sendOnEnter: string
        roomCounterSidebar: boolean
      }
    }
  }
}
```

- Examples

  - Example

```json
{
  "value": {
    "success": true,
    "user": {
      "_id": "rocketchat.internal.admin.test",
      "settings": {
        "preferences": {
          "newRoomNotification": "door",
          "newMessageNotification": "chime",
          "muteFocusedConversations": true,
          "useEmojis": true,
          "convertAsciiEmoji": true,
          "saveMobileBandwidth": true,
          "collapseMediaByDefault": false,
          "autoImageLoad": true,
          "emailNotificationMode": "all",
          "roomsListExhibitionMode": "category",
          "unreadAlert": true,
          "notificationsSoundVolume": 100,
          "desktopNotifications": "default",
          "mobileNotifications": "default",
          "enableAutoAway": true,
          "highlights": [],
          "desktopNotificationDuration": 0,
          "desktopNotificationRequireInteraction": false,
          "viewMode": 0,
          "hideUsernames": false,
          "hideRoles": false,
          "hideAvatars": false,
          "hideFlexTab": false,
          "sendOnEnter": "normal",
          "roomCounterSidebar": false
        }
      }
    }
  }
}
```

***

### [POST]/users/forgot-password

- Summary  
forgetUserPassword

- Description  
Sends email to the specified `email` for password recovery.

#### RequestBody

- application/json

```ts
{
  email: string
}
```

#### Responses

- 200 OK

`application/json`

```ts
{
  success: boolean
}
```

***

### [GET]/users/username-suggestion

- Summary  
getUsernameSuggestion

- Description  
Returns a username suggestion for the caller.

#### Responses

- 200 OK

`application/json`

```ts
{
  result: string
  success: boolean
}
```

***

### [POST]/users/personal-access-token

- Summary  
generatePersonalAccessToken

- Description  
Generates personal access token for the caller.

#### RequestBody

- application/json

```ts
{
  tokenName: string
  bypassTwoFactor: boolean
}
```

#### Responses

- 200 OK

`application/json`

```ts
{
  token: string
  success: boolean
}
```

- Examples

  - Example

```json
{
  "value": {
    "token": "string",
    "success": true
  }
}
```

- 400 Bad Request

`application/json`

```ts
{
  success: boolean
  error: string
}
```

- Examples

  - Example

```json
{
  "value": {
    "success": false,
    "error": "The 'tokenName' is required"
  }
}
```

***

### [GET]/users/personal-access-token

- Summary  
getAccessToken

- Description  
Returns caller's access tokens

#### Responses

- 200 OK

`application/json`

```ts
{
[]
  success: boolean
}
```

- Examples

  - Example

```json
{
  "value": {
    "tokens": [
      {
        "name": "myToken",
        "createdAt": "2018-08-01T17:17:48.068Z",
        "lastTokenPart": "R8Agh3"
      }
    ],
    "success": true
  }
}
```

***

### [DELETE]/users/personal-access-token

- Summary  
deletePersonalAccessToken

- Description  
Deletes caller's token with the specified `tokenName`

#### RequestBody

- application/json

```ts
{
  tokenName: string
}
```

#### Responses

- 200 OK

`application/json`

```ts
{
  success: boolean
}
```

- Examples

  - Example

```json
{
  "value": {
    "success": true
  }
}
```

- 400 Bad Request

`application/json`

```ts
{
  success: boolean
  error: string
}
```

- Examples

  - Example

```json
{
  "value": {
    "success": false,
    "error": "The 'tokenName' is required"
  }
}
```

***

### [POST]/users/regenerate-personal-access-token

- Summary  
regeneratePersonalAccessToken

- Description  
Regenerates personal access token for the caller.

#### RequestBody

- application/json

```ts
{
  tokenName: string
}
```

#### Responses

***

### [POST]/users/2fa-enable-email

- Summary  
enable2faEmail

#### Responses

- 200 OK

`application/json`

```ts
{
  success: boolean
}
```

***

### [POST]/users/2fa-send-email-code

- Summary  
send2faEmailCode

- Description  
Sends email code to the specified email, or takes email from specified user. [Bad format, may need to change]

#### RequestBody

- application/json

```ts
{
}
```

#### Responses

- 200 OK

`application/json`

```ts
{
  success: boolean
}
```

-  undefined

`application/json`

```ts
{
  success: boolean
}
```

***

### [POST]/users/2fa-disable-email

- Summary  
disable2faEmail

#### Responses

- 200 OK

`application/json`

```ts
{
  success: boolean
}
```

***

### [GET]/users/request-data-download

- Summary  
requestDataDownload

#### Parameters(Query)

```ts
fullExport?: boolean
```

#### Responses

- 200 OK

`application/json`

```ts
{
  requested: boolean
  exportOperation: {
    _id: string
    createdAt: string
    userId: string
[]
    status: string
    exportPath: string
    assetsPath: string
[]
    generatedFile: string
    fullExport: boolean
    _updatedAt: string
  }
  success: boolean
}
```

- Examples

  - Example

```json
{
  "value": {
    "requested": false,
    "exportOperation": {
      "_id": "uDSuaW7vGd9B7j8qD",
      "createdAt": "2019-06-07T23:02:13.359Z",
      "userId": "hjwGZafNqExtFNmN7",
      "roomList": [
        {
          "roomId": "GENERAL",
          "roomName": "general",
          "userId": null,
          "exportedCount": 8,
          "status": "completed",
          "targetFile": "general.html",
          "type": "c"
        }
      ],
      "status": "uploading",
      "exportPath": "/tmp/userData/hjwGZafNqExtFNmN7/partial",
      "assetsPath": "/tmp/userData/hjwGZafNqExtFNmN7/partial/assets",
      "fileList": [],
      "generatedFile": "/tmp/zipFiles/hjwGZafNqExtFNmN7.zip",
      "fullExport": false,
      "_updatedAt": "2019-06-07T23:15:00.326Z"
    },
    "success": true
  }
}
```

***

### [POST]/users/logout-other-clients

- Summary  
logoutOtherClients

#### Headers

```ts
X-User-Id?: string
```

```ts
X-Auth-Token?: string
```

#### Responses

- 200 OK

`application/json`

```ts
{
  token: string
  tokenExpires: string
  success: boolean
}
```

- Examples

  - Example

```json
{
  "value": {
    "token": "SnS70r0VkngGFrSbxVK-pdwFMEzhefcjQgdnXaPeAaq",
    "tokenExpires": "2021-12-27T14:33:09.851Z",
    "success": true
  }
}
```

- 400 Bad Request

`application/json`

```ts
{
  status: string
  message: string
}
```

- Examples

  - example-1

```json
{
  "value": {
    "status": "error",
    "message": "You must be logged in to do this."
  }
}
```

***

### [GET]/users/autocomplete

- Summary  
userAutocomplete

- Description  
List of users whose names match a given pattern.

#### Parameters(Query)

```ts
selector: string
```

#### Responses

- 200 OK

`application/json`

```ts
{
[]
  success: boolean
}
```

- Examples

  - Example

```json
{
  "value": {
    "items": [
      {
        "_id": "gxcJTYapi5mPxuAme",
        "username": "JohnD",
        "status": "offline",
        "name": "John Doe",
        "nickname": "JohnD"
      }
    ],
    "success": true
  }
}
```

***

### [POST]/users/remove-other-tokens

- Summary  
removeOtherTokens

#### Responses

- 200 OK

`application/json`

```ts
{
  success: boolean
}
```

***

### [POST]/users/{userId}/reset-e2e-key

- Summary  
resetE2EKey

#### Responses

- 200 OK

`application/json`

```ts
{
  success: boolean
}
```

***

### [POST]/users/{userId}/reset-totp

- Summary  
resetTOTP

#### Responses

- 200 OK

`application/json`

```ts
{
  success: boolean
}
```

***

### [GET]/users/{userId}/teams

- Summary  
getUserTeams

- Description  
Returns a list of the teams the user with the specified `userId` is in.

#### RequestBody

- application/json

```ts
{
  userId: string
}
```

#### Responses

- 200 OK

`application/json`

```ts
{
[]
  success: boolean
}
```

- Examples

  - example-1

```json
{
  "value": {
    "teams": [
      {
        "_id": "612b8ae982d286c3",
        "name": "documentation-team",
        "type": 0,
        "createdAt": "2021-08-29T13:26:01.750Z",
        "createdBy": {
          "_id": "JxemcN9PDCdfzJe",
          "username": "renato.b"
        },
        "_updatedAt": "2021-08-29T13:26:01.762Z",
        "roomId": "GwktYAajqw4RiWiBK",
        "isOwner": true
      }
    ],
    "success": true
  }
}
```

***

### [POST]/users/{userId}/logout

- Summary  
logoutUser

- Description  
Logout user with the specified `userId`. If no `userId`, logout caller. 

#### RequestBody

- application/json

```ts
{
  userId: string
}
```

#### Responses

- 200 OK

`application/json`

```ts
{
  success: boolean
  message: string
}
```

- Examples

  - Example

```json
{
  "value": {
    "success": true,
    "message": "User `userId` has been logged out!"
  }
}
```

## References

### #/components/schemas/User

```ts
{
  user: {
    _id: string
    createdAt: string
    services: {
      password: {
        bcrypt: string
      }
      email2fa: {
        enabled: boolean
        changedAt: string
      }
      email: {
[]
      }
      resume: {
[]
      }
    }
[]
    type: string
    status: string
    active: boolean
[]
    name: string
    lastLogin: string
    statusConnection: string
    utcOffset: number
    username: string
    canViewAllInfo: boolean
  }
  success: boolean
}
```