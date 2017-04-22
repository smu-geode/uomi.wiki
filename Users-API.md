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
    "type":"UnautorizedAccess",
    "details":"You do not have autorization to access this user.",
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
    "data": {}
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
    "isError":false,
    "details":"User updated",
    "data": {}
}
```
- **Case:** Unauthorized Access
```
HTTP/1.1 400 Bad Request
```
```json
{
    "irError":true,
    "type":"UnautorizedAccess",
    "details":"You do not have autorization to access this user.",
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
    "type":"UnautorizedAccess",
    "details":"You do not have autorization to access this user.",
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
        "The email blah2@blah.com is already in use."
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
    "lentSum": 50000,
    "borrowedSum": 60000,
    "loans": [
        {
            "id":12,
            "to_user":3,
            "from_user":12345,
            "amount_cents":12345,
            "category_id":1,
            "payments":[],
            "posted_date":"yyyy-mm-dd hh-mm-ss",
            "accepted_date":"yyyy-mm-dd hh-mm-ss",
            "resolved_date":"yyyy-mm-dd hh-mm-ss"
        },
        {
             "id":13,
             "to_user":12345,
             "from_user":3,
             "amount_cents":12345,
             "category_id":1,
             "payments":[],
             "posted_date":"yyyy-mm-dd hh-mm-ss",
             "accepted_date":"yyyy-mm-dd hh-mm-ss",
             "resolved_date":"yyyy-mm-dd hh-mm-ss"
        }
    ]
}
```
- **Case:** Not authenticated
```
HTTP/1.1 401 Unauthorized
```
```json
{
    "isError":true,
    "type":"UnautorizedAccess",
    "details":"You do not have autorization to access this user.",
    "data": {}
}
```
- **Case:** User not Found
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
    "allNotifications": true,
    "borrowingRequests": true,
    "payBackReminders": true,
    "viewEmail": true
}
```
**Response:**
- **Case:** Not authenticated
```
HTTP/1.1 401 Unauthorized
```
```json
{
    "isError":true,
    "type":"UnautorizedAccess",
    "details":"You do not have autorization to access this user.",
    "data": {}
}
```
**Response:**
- **Case:** User does not exist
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
    "type":"UnautorizedAccess",
    "details":"You do not have autorization to access this user.",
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