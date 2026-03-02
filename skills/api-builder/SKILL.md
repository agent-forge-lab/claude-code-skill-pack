# API Builder

A skill for rapidly designing and building REST API endpoints with consistent patterns, proper error handling, and input validation.

## When to Use

- Building a new REST API endpoint
- Adding CRUD operations for a resource
- Designing an API contract before implementation

## API Design Process

### Step 1: Define the Resource

Identify the resource and its properties:

1. Name the resource (singular noun, e.g., "user", "order", "product")
2. List its properties with types
3. Mark which properties are required vs optional
4. Identify relationships to other resources

```
Resource: Order
Properties:
  - id: string (auto-generated)
  - customerId: string (required)
  - items: OrderItem[] (required, at least 1)
  - status: "pending" | "confirmed" | "shipped" | "delivered" (default: "pending")
  - totalAmount: number (computed)
  - createdAt: Date (auto-generated)
  - updatedAt: Date (auto-generated)
```

### Step 2: Define the Endpoints

Map standard CRUD operations to HTTP methods:

| Operation | Method | Path | Description |
|-----------|--------|------|-------------|
| List | GET | /resources | Get all resources (with pagination) |
| Get | GET | /resources/:id | Get a single resource |
| Create | POST | /resources | Create a new resource |
| Update | PUT | /resources/:id | Replace a resource |
| Patch | PATCH | /resources/:id | Partially update a resource |
| Delete | DELETE | /resources/:id | Delete a resource |

### Step 3: Define Request and Response Schemas

For each endpoint, specify:

1. **Request**: URL parameters, query parameters, request body
2. **Response**: Status code, response body, headers
3. **Errors**: Possible error responses with codes and messages

```
POST /orders
Request Body:
  {
    "customerId": "cust_123",
    "items": [
      { "productId": "prod_456", "quantity": 2 }
    ]
  }

Success Response (201):
  {
    "id": "ord_789",
    "customerId": "cust_123",
    "items": [...],
    "status": "pending",
    "totalAmount": 2400,
    "createdAt": "2025-01-15T10:30:00Z"
  }

Error Responses:
  400: { "error": "VALIDATION_ERROR", "message": "items must not be empty" }
  404: { "error": "NOT_FOUND", "message": "Customer not found" }
  409: { "error": "CONFLICT", "message": "Duplicate order reference" }
```

### Step 4: Implement with Validation

Build the endpoint with these layers:

1. **Input Validation**: Validate and sanitize all inputs
2. **Authentication/Authorization**: Check permissions
3. **Business Logic**: Process the request
4. **Response Formatting**: Return consistent response structure

### Step 5: Add Error Handling

Use consistent error response format across all endpoints:

```json
{
  "error": "ERROR_CODE",
  "message": "Human-readable description",
  "details": [
    { "field": "email", "message": "must be a valid email address" }
  ]
}
```

Standard HTTP status codes:
- 200: Success
- 201: Created
- 204: No Content (successful delete)
- 400: Bad Request (validation error)
- 401: Unauthorized (not authenticated)
- 403: Forbidden (not authorized)
- 404: Not Found
- 409: Conflict (duplicate)
- 422: Unprocessable Entity (business logic error)
- 500: Internal Server Error

## Pagination Pattern

For list endpoints, support cursor-based or offset pagination:

```
GET /orders?limit=20&cursor=eyJpZCI6MTAwfQ

Response:
{
  "data": [...],
  "pagination": {
    "total": 150,
    "limit": 20,
    "nextCursor": "eyJpZCI6MTIwfQ",
    "hasMore": true
  }
}
```

## Filtering and Sorting

Support query parameters for filtering and sorting:

```
GET /orders?status=pending&sort=-createdAt&customerId=cust_123

Query Parameters:
  - status: Filter by status
  - sort: Sort field (prefix with - for descending)
  - customerId: Filter by customer
```

## Implementation Checklist

- [ ] Input validation for all parameters
- [ ] Proper HTTP status codes for all responses
- [ ] Consistent error response format
- [ ] Pagination for list endpoints
- [ ] Authentication/authorization checks
- [ ] Rate limiting headers
- [ ] Request logging
- [ ] CORS configuration
- [ ] Content-Type validation
- [ ] Idempotency support for POST/PUT

## Testing Strategy

Write tests for each endpoint covering:

1. **Happy path**: Valid request returns expected response
2. **Validation errors**: Invalid input returns 400 with details
3. **Not found**: Non-existent resource returns 404
4. **Authorization**: Unauthorized request returns 401/403
5. **Edge cases**: Empty lists, maximum limits, special characters

## Tips

- Design the API contract before writing implementation code
- Use plural nouns for resource paths (/users, not /user)
- Keep endpoints focused; avoid "god endpoints" that do too much
- Version your API from day one (/v1/resources)
- Return the created/updated resource in the response body
- Use consistent naming: camelCase for JSON, kebab-case for URLs
