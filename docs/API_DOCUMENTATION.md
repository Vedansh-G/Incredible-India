# API documentation

This reference is derived from the route declarations and handlers in `backend/src/routes/`, `backend/src/controllers/`, `backend/server.js`, and `ai/app.py`. It documents the implemented service routes and request/response behavior.

## Conventions

- Express base: `http://localhost:5000` is assumed by the frontend source.
- AI base: `http://localhost:8000`.
- JSON request bodies are parsed by Express. Flask expects a JSON object at `/chat`.
- Protected Express routes expect `Authorization: Bearer <JWT>`, which is verified with `JWT_SECRET`.
- Response examples use placeholders and do not represent real records or credentials.

## Express endpoints

| Method | Path | Authentication / context | Purpose |
|---|---|---:|---|
| GET | `/` | No | API liveness text |
| POST | `/api/auth/signup` | No | Create an account and return a JWT |
| POST | `/api/auth/login` | No | Verify credentials and return a JWT |
| GET | `/api/tourists` | No | List destinations ordered by category and name |
| GET | `/api/tourists/:id` | No | Read one destination |
| POST | `/api/citizens/register` | Yes | Register traveler/profile fields |
| GET | `/api/citizens/me` | Yes | Read the authenticated user's registration |
| POST | `/api/payment/create-order` | Yes | Create a Razorpay INR order |
| POST | `/api/payment/verify` | Checkout response | Verify a Razorpay payment response |
| POST | `/api/bookings` | Yes | Check capacity and create a booking |
| GET | `/api/bookings/myBookings` | Yes | List the authenticated user's bookings |
| PUT | `/api/bookings/:id` | Yes | Reschedule a booking |
| DELETE | `/api/bookings/:id` | Yes | Cancel a booking |

`GET /` returns the plain text `Tourism API Running`. The remaining response shapes are JSON.

### Signup

`POST /api/auth/signup`

```json
{
  "username": "sample-user",
  "password": "replace-with-a-local-test-password",
  "role": "Citizen"
}
```

`role` defaults to `Citizen`.

Successful response (201):

```json
{
  "token": "<jwt>",
  "user": {
    "userId": 123,
    "username": "sample-user",
    "role": "Citizen"
  }
}
```

Known handler errors: 400 `{ "message": "User already exists" }`; 500 `{ "message": "Server Error" }`.

### Login

`POST /api/auth/login`

```json
{
  "username": "sample-user",
  "password": "replace-with-a-local-test-password"
}
```

Success returns the same token and public user shape as signup. Common error responses include 404 `User not found`, 401 `Invalid Credentials`, and 500 `Server Error`.

### Destinations

- `GET /api/tourists` returns an array of rows from `touristsite` (`SELECT *`).
- `GET /api/tourists/:id` returns one `touristsite` row. If absent, the handler returns 404 `{ "message": "Tourist Site Not Found" }`.
- Database errors return 500 `{ "message": "Server Error" }`.

The exact row schema is not included in the repository; see [Database](DATABASE.md).

### Traveler registration

`POST /api/citizens/register` requires a JWT. The handler reads these JSON properties:

```json
{
  "name": "Sample Traveler",
  "phone": "0000000000",
  "dob": "2000-01-01",
  "nationality": "Indian",
  "aadhaarNo": "<test-value>",
  "panNo": "<test-value>",
  "passportNo": null,
  "aadhaarDoc": "sample-aadhaar.pdf",
  "panDoc": "sample-pan.pdf",
  "passportDoc": null
}
```

The `*Doc` properties are document reference strings in the JSON request. Success returns `{ "message": "Registration Successful" }`; an existing profile returns 400 `{ "message": "Already Registered" }`; a database error returns 500.

`GET /api/citizens/me` returns `{ "registered": false }` with 404 when no row exists, or `{ "registered": true, "citizen": <row> }` when found. Database errors return 500.

### Payment order and verification

`POST /api/payment/create-order` requires a JWT:

```json
{ "amount": 1000 }
```

The handler converts the supplied INR amount to the smallest currency unit and requests an INR Razorpay order with a generated receipt. It returns the Razorpay SDK order object. Errors return 500 `{ "message": "Payment Failed" }`.

`POST /api/payment/verify` accepts the payment response fields:

```json
{
  "razorpay_order_id": "<order-id>",
  "razorpay_payment_id": "<payment-id>",
  "razorpay_signature": "<signature>"
}
```

The handler computes HMAC-SHA256 over `razorpay_order_id + "|" + razorpay_payment_id` using the server-side Razorpay secret and compares it with the supplied signature. A match returns `{ "success": true }`; mismatch returns 400 `{ "success": false, "message": "Payment verification failed" }`; an exception returns 500 `{ "success": false, "message": "Server Error" }`.

### Booking endpoints

`POST /api/bookings` requires a JWT. The handler consumes:

```json
{
  "touristId": 42,
  "visitDate": "2030-01-01",
  "timeSlot": "09-10",
  "numberOfPeople": 2,
  "paymentMethod": "UPI",
  "paymentAmount": 1000,
  "paymentStatus": "Paid",
  "razorpayOrderId": "<order-id>",
  "razorpayPaymentId": "<payment-id>"
}
```

It looks up the destination, sums existing `Booked` people for the same destination/date/time slot, rejects capacity overflow with 400 `{ "message": "Capacity Exceeded" }`, and inserts a `booking` row using the authenticated JWT's `userId`. Missing destination returns 404 `{ "message": "Tourist site not found" }`. Success returns the inserted row with status 201. Database errors return 500 `{ "message": "Server Error" }`.

`GET /api/bookings/myBookings` returns the authenticated user's booking rows joined with destination `name`, `address`, and `category`, newest first.

`PUT /api/bookings/:id` accepts `{ "visitDate": "...", "timeSlot": "..." }`. It checks destination capacity for the new slot, inserts a booking-history record, then updates the booking. Capacity overflow returns 400; absent/unauthorized booking returns 404; success returns `{ "message": "Booking Updated" }`.

`DELETE /api/bookings/:id` cancels a booking owned by the authenticated user, inserts a history row, and changes its status to `Cancelled`. Missing booking returns 404; already-cancelled booking returns 400; success returns `{ "message": "Booking Cancelled" }`.

## Flask AI endpoint

`POST http://localhost:8000/chat` is implemented in `ai/app.py`.

Request:

```json
{
  "question": "What is the best season to visit?",
  "touristId": 42
}
```

`touristId` is optional at the handler level. Success returns `{ "answer": "<generated-or-direct-answer>" }`. Exceptions are not translated to a documented JSON error response in the Flask route.

The answer may be produced from a keyword-selected SQL/weather branch or from the RAG/LLM branch. See [RAG pipeline](RAG_PIPELINE.md).

## Error behavior and validation notes

- JWT middleware returns 401 `{ "message": "No token provided" }` or 401 `{ "message": "Invalid Token" }`.
- Most controller failures return 500 with a short `message`.
- The API does not provide pagination or a generated OpenAPI specification.
- Exact database column types and constraints cannot be documented because no schema/migration file is present.
