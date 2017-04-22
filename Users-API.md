# API Endpoints

## Users Group

### `GET /api/users/{user_id}/`
Returns a JSON object containing information for the user requested.

**Parameters:**
- user_id

**Response:**
- **Case:** Good Input - User returned
```
HTTP/1.1 200 OK
```
```json
{
    "isError":false,
    "data":{
        "id": 3,
        "name": "John Smith",
        "email": "john@smith.com",
        "created_at":"yyyy-mm-dd hh-mm-ss",
        "updated_at":"yyyy-mm-dd hh-mm-ss"
    },
    "message": null,
    "type": null
}
```
~~- **Case:** Not authenticated~~ Not implemented.
```
HTTP/1.1 401 Unauthorized
```
```json
{
    "isError":true,
    "type":"UnauthorizedAccess",
    "details":"You do not have authorization to access this user.",
    "data": {}
}
```
- **Case:** User does not exist
```
HTTP/1.1 404 Not Found
```
```json
{
    "isError":true,
    "data": {},
    "message": "Please make sure user is valid",
    "type": "InvalidUser"
}
```

### `PUT /api/users/{user_id}/`
Updates the user with user_id with new password.

**Request:**
- `Content-Type: application/json`

```json
{
    "email":"test@test.com",
    "oldPassword": "secure-password",
    "newPassword": "way-b3tt3r-p@ssw0rd-kingpin"
}
```

**Response:**
- **Case:** Good input - User updated
```
HTTP/1.1 200 OK
```
```json
{
    "isError": false,
    "data": {
        "id": 1,
        "email": "test@test.com",
        "name": null,
        "created_at": "yyyy-mm-dd hh-mm-ss"",
        "updated_at": "yyyy-mm-dd hh-mm-ss""
    },
    "message": "User updated",
    "type": null
}
```
- **Case:** Unauthorized Access
```
HTTP/1.1 400 Bad Request
```
```json
{
    "irError":true,
    "type":"UnauthorizedAccess",
    "details":"You do not have authorization to access this user.",
    "data": {}
}
```
- **Case:** User not found
```
HTTP/1.1 404 Not Found
```
```json
{
    "idError":true,
    "type":"UserNotFound",
    "details":"User not found",
    "data": {}
}
```

### `POST /api/users/`
Create a user on the backend

**Request:**
- `Content-Type: application/json`
```json
{
    "email": "newuser@email.com",
    "password": "new-password-3330"
}
```

**Response:**
- **Case:** Good Input - User created
```
HTTP/1.1 201 Created
```
```json
{
    "isError": false,
    "data": {
        "email": "newuser@email.com",
        "updated_at": "2017-04-22 00:03:57",
        "created_at": "2017-04-22 00:03:57",
        "id": 2
    },
    "message": "User successfully created.",
    "type": null
}
```
~~- **Case:**~~ ~~Unauthorized Access~~ Not implemented
```
HTTP/1.1 400 Bad Request
```
```json
{
    "irError":true,
    "type":"UnauthorizedAccess",
    "details":"You do not have authorization to access this user.",
    "data": {}
}
```
- **Case:** Duplicate user
```
HTTP/1.1 409 Conflict
```
```json
{
    "isError": true,
    "data": {
      "errors": [
        "The email newuser@email.com is already in use."
      ]
    },
    "message": "There was an error in registering the user.",
    "type": "BadUserRegistration"
}
```

## Loans for a User

### `GET /api/users/{user_id}/loans/`
Get all loans for a specific user
**Parameters:** 
- user_id

**Response**
- **Case:** Good input - Loans returned
```
HTTP/1.1 200 OK
```
```json
{
    "isError": false,
    "data": {
      "from_me": [],
      "to_me": [
        {
          "id": 1,
          "confirmed": true,
          "details": "blah",
          "amount_cents": 1234,
          "created_at": "yyyy-mm-dd hh-mm-ss",
          "updated_at": "yyyy-mm-dd hh-mm-ss",
          "confirmed_at": "yyyy-mm-dd hh-mm-ss",
          "completed_at": "yyyy-mm-dd hh-mm-ss",
          "from": {
            "id": 2,
            "email": "blah2@blah.com",
            "name": "My",
            "created_at": "yyyy-mm-dd hh-mm-ss",
            "updated_at": "yyyy-mm-dd hh-mm-ss"
          },
          "to": {
            "id": 1,
            "email": "blah@blah.com",
            "name": "Name Is. Jeff",
            "created_at": "yyyy-mm-dd hh-mm-ss",
            "updated_at": "yyyy-mm-dd hh-mm-ss"
          },
          "category": {
            "id": 0,
            "name": "Food",
            "identifier": "food",
            "icon": "food.png",
            "created_at": "yyyy-mm-dd hh-mm-ss",
            "updated_at": "yyyy-mm-dd hh-mm-ss"
          }
        }
      ]
    },
    "message": null,
    "type": null
}
```
~~- **Case:** Not authenticated~~ Not implemented
```
HTTP/1.1 401 Unauthorized
```
```json
{
    "isError":true,
    "type":"UnauthorizedAccess",
    "details":"You do not have authorization to access this user.",
    "data": {}
}
```
- **Case:** User not Found
```
HTTP/1.1 404 Not Found
```
```json
{
    "isError": true,
    "data": {},
    "message": "Please make sure user is valid",
    "type": "InvalidUser"
}
```

## Settings for a User
### `/api/users/{user_id}/settings/`
Returns settings for a specific user

**Parameters:**
- user_id

**Response:**
- **Case:** Good Input - Settings returned
```
HTTP/1.1 200 OK
```
```json
{
    "isError": false,
    "data": {
        "id": 1,
        "allow_notifications": "0",
        "borrow_requests": "0",
        "payback_reminders": "0",
        "view_email": "0"
    },
    "message": "Got settings.",
    "type": null
}
```
**Response:**
~~- **Case:** Not authenticated~~ Not implemented
```
HTTP/1.1 401 Unauthorized
```
```json
{
    "isError":true,
    "type":"UnauthorizedAccess",
    "details":"You do not have authorization to access this user.",
    "data": {}
}
```
**Response:**
- **Case:** User does not exist
```
~~HTTP/1.1 404 Not Found~~ Returns successful even if user exists.
```
```json
{
    "isError":true,
    "type":"UserNotFound",
    "details":"User not found",
    "data": {}
}
```

### `PUT /api/users/{user_id}/settings/`
Updates settings for a specific user

**Request:**
- `Content-Type: application/json`

**Response:**
- **Case:** Good Input - Settings updated
```
HTTP/1.1 200 OK
```
```json
{
    "isError":false,
    "details":"User settings changed",
    "data":
    {
        "allNotifications": true,
        "borrowingRequests": false,
        "payBackReminders": true,
        "allowEmailUseBySearch": false
    }
}
```
- **Case:** Not authenticated 
```
HTTP/1.1 401 Unauthorized
```
```json
{
    "isError":true,
    "type":"UnauthorizedAccess",
    "details":"You do not have authorization to access this user.",
    "data": {}
}
```
- **Case:** User not found 
```
HTTP/1.1 404 Not Found
```
```json
{
    "isError":true,
    "type":"UserNotFound",
    "details":"User not found",
    "data": {}
}
```