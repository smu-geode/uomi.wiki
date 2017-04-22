# API Endpoints

## Payments Collection

### `POST /api/loans/{loan_id}/payments`
Create a new payment on a loan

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
HTTP/1.1 201 OK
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

- **Case:** Payment amount exceeds loan balance
```
HTTP/1.1 406 Not Acceptable
```
```json
{
    "isError":true,
    "type":"LoanNotFound",
    "details":"Loan not found",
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
    "error":true,
    "type":"LoanNotFound",
    "details":"Loan not found",
    "data": {}
}
```