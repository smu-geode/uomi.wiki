# API Endpoints

## Loans Collection

### `POST /api/loans/`
Create a new loan between two users

**Request:**
- `Content-Type: application/json`

```json
{
    "to_user":12345,
    "from_user":54321,
    "amount_cents":12345,
    "category_id":"1"
}
```
**Response:**
- **Case:** Good Input - Loan created
```
HTTP/1.1 201 Created
```
```json
{
    "id":12,
    "to_user":12345,
    "from_user":54321,
    "amount_cents":12345,
    "category_id":1,
    "payments":[],
    "posted_date":"yyyy-mm-dd hh-mm-ss",
    "accepted_date":"yyyy-mm-dd hh-mm-ss",
    "resolved_date":"yyyy-mm-dd hh-mm-ss"
}
```
- **Case:** Invalid username
```
HTTP/1.1 400 Bad Request
```
```json
{
    "isError": true,
    "type": "ValidationError",
    "details": "Please enter a valid username.",
    "data": {}
}
```
### `GET /api/loans/{loan_id}/`
Retrieve a loan with a particular id

**Parameters:** 
- loan_id

**Response:**
- **Case:** Good Input - Loan returned
```
HTTP/1.1 200 OK
```
```json
{
    "isError": false,
    "data": {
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
            "id": 1,
            "name": "Food",
            "identifier": "food",
            "icon": "food.png",
            "created_at": "yyyy-mm-dd hh-mm-ss",
            "updated_at": "yyyy-mm-dd hh-mm-ss"
        }
    },
    "message": "Loan found",
    "type": null
}
```
- **Case:** Loan not found
```
HTTP/1.1 404 Not Found
```
```json
{
    "isError": true,
    "data": {},
    "message": "Loan with id: is not found",
    "type": "ResourceNotFound"
}
```

### `PUT /api/loans/{loan_id}/`

**Parameters:** 
- loan_id

**Request:**
- `Content-Type: application/json`
```json
{
    "from_user":54321,
    "amount_cents":10000,
    "category_id":2
}
```

**Response:**
- **Case:** Good Input - Loan updated
```
HTTP/1.1 200 OK
```
```json
{
    "isError": false,
    "details":"Loan is found",
    "data": 
    {
        "id":12,
        "to_user":12345,
        "from_user":54321,
        "amount_cents":10000,
        "category_id":2,
        "payments":[],
        "posted_date":"yyyy-mm-dd hh-mm-ss",
        "accepted_date":"yyyy-mm-dd hh-mm-ss",
        "resolved_date":"yyyy-mm-dd hh-mm-ss"
    }
}
```
- **Case:** Loan not found
```
HTTP/1.1 404 Not Found
```
```json
{
    "isError":true,
    "type":"LoanNotFound",
    "details":"Loan is not found",
    "data": {}
}
```

### `DELETE /api/loans/{loan_id}/`

**Parameters:** 
- loan_id

**Request:**
- `Content-Type: application/json`
```json
{
    "from_user":54321
}
```

**Response:**
- **Case:** Good Input - Loan deleted
```
HTTP/1.1 200 OK
```
```json
{
    "isError": false,
    "data": {},
    "message": "Loan deleted",
    "type": null
}
```

- **Case:** Loan not found
```
HTTP/1.1 404 Not Found
```
```json
{
    "isError": true,
    "data": {},
    "message": "Loan with id: is not found",
    "type": "ResourceNotFound"
}
```

## Payments Collection

### `GET /api/loans/{loan_id}/payments/`
Retrieves all payments on a particular loan

**Parameters:** 
- loan_id

**Response:**
- **Case:** Good Input - Payments returned
```
HTTP/1.1 200 OK
```
```json
{
    "isError":false,
    "details":"Payments on loans",
    "data": 
    {
        "payments":
        [
            {
                "id":1,
                "loan_id":12,
                "amount_cents":1000,
                "posted_date":"yyyy-mm-dd hh-mm-ss",
            },
            {
                "id":2,
                "loan_id":12,
                "amount_cents":1525,
                "posted_date":"yyyy-mm-dd hh-mm-ss",
            },
            {
                "id":3,
                "loan_id":12,
                "amount_cents":3527,
                "posted_date":"yyyy-mm-dd hh-mm-ss",
            },
            {
                "id":4,
                "loan_id":12,
                "amount_cents":2284,
                "posted_date":"yyyy-mm-dd hh-mm-ss",
            }
        ]
    }
 }
```

- **Case:** Loan not found
```
HTTP/1.1 404 Not Found
```
```json
{
    "isError":true,
    "type":"LoanNotFound",
    "details":"Loan not found",
    "data": {},
}
```
### `POST /api/loans/{loan_id}/payments/`
Add a payments to a particular loan

**Parameters:** 
- loan_id

**Request:**
- `Content-Type: application/json`
```json
{
    "amount_cents":1575,
}
```

**Response:**
- **Case:** Good Input - Payment created
```
HTTP/1.1 201 Created
```
```json
{
    "isError":false,
    "details":"Payment created",
    "data":
    {
        "id":4,
        "to_user":1,
        "from_user":2,
        "loan_id":12,
        "amount_cents":2284,
        "posted_date":"yyyy-mm-dd hh-mm-ss",
    }
}
```

- **Case:** 
```
HTTP/1.1 406 Not Acceptable
```
```json
{
    "isError":true,
    "type":"Overdraw",
    "details":"Withdrawal amount exceeds balance on loan",
    "data": {}
}
```

- **Case:** Loan not found
```
HTTP/1.1 404 Not Found
```
```json
{
    "isError":true,
    "type":"LoanNotFound",
    "details":"Loan not found",
    "data": {}
}
```

### `GET /loan/{loan_id}/payments/{payment_id}/`
Retrieve a specific payment from a particular loan

**Parameters:** 
- loan_id
- payment_id

**Response:**
- **Case:** Good Input - Payment returned
```
HTTP/1.1 200 OK
```
```json
{
    "isError":false,
    "details":"Payment data",
    "data":
    {
        "id":2,
        "to_user":1,
        "from_user":2,
        "loan_id":12,
        "amount_cents":1525,
        "posted_date":"yyyy-mm-dd hh-mm-ss",
    }
}
```

- **Case:** Payment not found
```
HTTP/1.1 404 Not Found
```
```json
{
    "isError":true,
    "type":"PaymentNotFound",
    "details":"Payment data not found",
    "data":{}
}
```

### `DELETE /loan/{loan_id}/payments/{payment_id}/`
Delete a specific payment from a particular loan

**Parameters:** 
- loan_id
- payment_id

**Response:**

- **Case:** Good input - Payment deleted
```
HTTP/1.1 200 OK
```
```json
{
    "isError":false,
    "details":"Payment deleted",
    "data": {}
}
```

- **Case:** Payment not found
```
HTTP/1.1 404 Not Found
```
```json
{
    "isError":true,
    "type":"PaymentNotFound",
    "details":"Payment data not found",
    "data":{}
}
```

### `GET /api/loans/categories/`
Retrieve all categories

**Response:**
- **Case:** Good Input - Loan returned
```
HTTP/1.1 200 OK
```
```json
{
    "isError": false,
    "data": [
        {
            "id": 1,
            "name": "Food",
            "identifier": "category-food",
            "icon": "fa-cutlery",
            "created_at": "2000-01-01 00:00:00",
            "updated_at": "2000-01-01 00:00:00"
        },
        {
            "id": 2,
            "name": "Bills",
            "identifier": "category-bills",
            "icon": "fa-envelope",
            "created_at": "2000-01-01 00:00:00",
            "updated_at": "2000-01-01 00:00:00"
        },
        {
            "id": 3,
            "name": "Entertainment",
            "identifier": "category-entertainment",
            "icon": "fa-ticket",
            "created_at": "2000-01-01 00:00:00",
            "updated_at": "2000-01-01 00:00:00"
        },
        {
            "id": 4,
            "name": "Other",
            "identifier": "category-other",
            "icon": "fa-tag",
            "created_at": "2000-01-01 00:00:00",
            "updated_at": "2000-01-01 00:00:00"
        },
        {
            "id": 5,
            "name": "Transport",
            "identifier": "category-transport",
            "icon": "fa-rocket",
            "created_at": "2000-01-01 00:00:00",
            "updated_at": "2000-01-01 00:00:00"
        }
    ],
    "message": null,
    "type": null
}
```