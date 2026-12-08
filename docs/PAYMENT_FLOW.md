# Payment flow

## Components and credentials

- `backend/src/config/razorpay.js` initializes the Razorpay SDK using server-side `RAZORPAY_KEY_ID` and `RAZORPAY_KEY_SECRET`.
- The React booking page uses `VITE_RAZORPAY_KEY_ID` with the Razorpay Checkout.js script loaded from `index.html`.
- `POST /api/payment/create-order` is protected by `authMiddleware`.
- `POST /api/payment/verify` receives the response returned by Razorpay Checkout.
- Booking records are created through `POST /api/bookings`.

## Current sequence

```mermaid
sequenceDiagram
    actor User
    participant UI as BookingPage.jsx
    participant API as Express API
    participant RZ as Razorpay
    participant DB as PostgreSQL
    User->>UI: Choose date/time/count and accept terms
    UI->>UI: Display booking total
    UI->>API: POST /api/payment/create-order with JWT
    API->>RZ: Create INR order
    RZ-->>API: Order object
    API-->>UI: Order object
    UI->>RZ: Open Checkout.js with order ID and public key
    RZ-->>UI: razorpay_order_id, razorpay_payment_id, razorpay_signature
    UI->>API: POST /api/payment/verify with returned fields
    API->>API: HMAC-SHA256(order_id|payment_id) comparison
    API-->>UI: success true/false
    alt success true
        UI->>API: POST /api/bookings with JWT and booking details
        API->>DB: Check capacity and insert booking row
        DB-->>API: Inserted booking
        API-->>UI: Booking response
    else signature invalid
        UI-->>User: Show verification failure
    end
```

## Order creation

The booking page displays a total and requests an order from `POST /api/payment/create-order`. The Express handler creates an order in INR, converts the amount to the currency's smallest unit, and supplies a receipt string.

## Checkout and verification

The frontend opens the Razorpay Checkout JavaScript widget with:

- `key`: `VITE_RAZORPAY_KEY_ID`
- `amount`, `currency`, and `order_id`: from the server order response
- A name/description for the checkout UI
- A handler that receives Razorpay's order ID, payment ID, and signature

The handler posts the callback response to `/api/payment/verify`. The server recomputes the signature using:

```text
HMAC-SHA256(
  key = RAZORPAY_KEY_SECRET,
  message = razorpay_order_id + "|" + razorpay_payment_id
)
```

The endpoint returns a boolean JSON result indicating whether the signature matches.

## Booking persistence

After `{ "success": true }`, the booking page calls `POST /api/bookings` with the selected destination, schedule, traveler count, and payment details. The handler uses the authenticated JWT's `userId`, checks destination capacity for the requested date and slot, and creates a booking with status `Booked`.

## Error handling currently present

- Order creation catches errors, logs them, and returns 500 `{ "message": "Payment Failed" }`.
- Signature mismatch returns 400 `{ "success": false, "message": "Payment verification failed" }`.
- Verification exceptions return 500 `{ "success": false, "message": "Server Error" }`.

## Configuration

Keep `RAZORPAY_KEY_SECRET` in the backend environment. The frontend uses the public `VITE_RAZORPAY_KEY_ID` for Checkout.js; do not put the server secret in frontend configuration. The repository does not include a production payment deployment profile or compliance certification.
