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
    "category":"Food"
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
    "details":"loan found",
    "data": 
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
}
```
- **Case:** Loan not found
```
HTTP/1.1 404 Not Found
```
```json
{
    "isError": true,
    "type": "LoanNotFound",
    "details": "Loan not found",
    "data": {}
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
    "details":"Loan is deleted",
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
    "details":"Loan is not found",
    "data": {}
}
```