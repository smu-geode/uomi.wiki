# API Endpoints

## Users Group

### `GET /api/users/{user_id}`
Returns a JSON object containing information for the user requested.

**Parameters:**
- user_id

**Response:**
- **Case:** Good Input
```
HTTP/1.1 200 OK
```
```json
{
    "userId": 3,
    "userName": "John Smith",
    "userEmail": "john@smith.com",
    "created":"yyyy-mm-dd hh-mm-ss",
    "lentSum": 500.00,
    "borrowedSum": 600.00,
    "loans": [
        {
            "id":12,
            "to_user":3,
            "from_user":54321,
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
    "error":true,
    "type":"UnautorizedAccess",
    "details":"You do not have autorization to access this user.",
    "data": {},
}
```
- **Case:** User does not exist
```
HTTP/1.1 404 Not Found
```
```json
{
    "error":true,
    "type":"UserNotFound",
    "details":"User not found",
    "data": {},
}
```

### `PUT /api/users/{user_id}`
Updates the user with user_id with new password.

**Request:**
- `Content-Type: application/json`

```json
{
    "userId": 5,
    "oldPassword": "secure-password",
    "newPassword": "way-b3tt3r-p@ssw0rd-kingpin"
}
```

**Response:**
- **Case:** Good Input
```
HTTP/1.1 201
```
```json
{
    "error":false,
    "details":"User updated",
    "data": {},
}
```
- **Case:** Unauthorized Access
```
HTTP/1.1 400 Unauthorized
```
```json
{
    "error":true,
    "type":"UnautorizedAccess",
    "details":"You do not have autorization to access this user.",
    "data": {},
}
```
- **Case:** User not found
```
HTTP/1.1 404 Not Found
```
```json
{
    "error":true,
    "type":"UserNotFound",
    "details":"User not found",
    "data": {},
}
```

### `POST /api/users/`
Create a user on the backend

**Request:**
- `Content-Type: application/json`

**Response:**
- **Case:** Good Input
```
HTTP/1.1 200 OK
```
```json

```json
{
    "userId": 5,
    "oldPassword": "secure-password",
    "newPassword": "way-b3tt3r-p@ssw0rd-kingpin"
}
```