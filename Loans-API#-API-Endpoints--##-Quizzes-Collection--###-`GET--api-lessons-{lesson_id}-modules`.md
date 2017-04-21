# API Endpoints

## Loans Collection

### `POST /api/loans`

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