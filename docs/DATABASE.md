# Database

## Connection setup

The application uses PostgreSQL from two services:

- Express creates a `pg.Pool` in `backend/src/config/db.js`.
- The Python AI modules create a `psycopg2` connection in `ai/dynamic_data.py` and `ai/build_embeddings.py`.

Both use `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, and `DB_NAME`. No database URL, migration tool, schema file, seed script, or DDL is checked into the repository. The Python and Node services must therefore be configured to reach the same database, and a compatible schema/data set must exist before requests and embedding generation can work.

## Tables referenced in source

The table/column descriptions below are limited to fields explicitly selected, inserted, updated, or accessed in application SQL. Types, nullability, constraints, indexes, defaults, and unmentioned columns cannot be confirmed.

### `users`

Accessed by `authController.js`:

| Field | Use visible in source |
|---|---|
| `user_id` | Returned from insert and used as JWT `userId` |
| `username` | Looked up for signup/login and returned to client |
| `password_hash` | bcrypt hash used during password login |
| `role` | Stored and included in token/user response |

### `citizens`

Accessed by `citizenController.js`:

| Field | Use visible in source |
|---|---|
| `user_id` | Lookup/insert scope for the authenticated user |
| `name`, `phone`, `dob`, `nationality` | Profile fields |
| `aadhaar_no`, `pan_no`, `passport_no` | Identity fields |
| `aadhaar_doc`, `pan_doc`, `passport_doc` | Document reference fields |
| `is_verified` | Verification status field |

### `touristsite`

The API uses `SELECT *`, and the frontend reads `tourist_id`, `name`, `category`, `address`, `description`, `phone`, `image_url`, and `max_daily_capacity`. The AI query explicitly selects `name`, `description`, `timings`, `best_season`, and `ai_context`. The embedding builder accesses name/category/description/address/timings/best season/additional context by row position.

The source does not establish the complete column list or exact column order by a checked-in schema. The position-based Python embedding query requires matching database column ordering.

### `booking`

Accessed by booking controllers and AI dynamic queries:

| Field | Use visible in source |
|---|---|
| `booking_id` | Booking identifier and history reference |
| `user_id` | Owner of booking |
| `tourist_id` | Destination relation |
| `visit_date`, `time_slot` | Scheduled visit |
| `number_of_people` | Capacity aggregation |
| `payment_method`, `payment_amount`, `payment_status` | Payment details associated with the booking |
| `razorpay_order_id`, `razorpay_payment_id` | Razorpay order and payment identifiers |
| `booking_status` | Set to `Booked`; updated to `Cancelled`; filtered in aggregate queries |
| `created_at` | Sort key for a user's booking list |

`GET /api/bookings/myBookings` joins `booking.tourist_id` to `touristsite.tourist_id` and selects destination `name`, `address`, and `category`.

### `bookinghistory`

The cancel and reschedule handlers insert `booking_id`, `old_date`, and `old_time_slot`. The source does not show a read endpoint for this table or its complete schema.

## Relationships implied by queries

```mermaid
erDiagram
    USERS ||--o{ CITIZENS : "user_id (query relationship)"
    USERS ||--o{ BOOKING : "user_id (ownership query)"
    TOURISTSITE ||--o{ BOOKING : "tourist_id (join/capacity query)"
    BOOKING ||--o{ BOOKINGHISTORY : "booking_id (history insert)"
```

The diagram represents relationships implied by application queries; the actual database may or may not enforce foreign keys or these cardinalities.

## Query patterns

- Node uses parameter placeholders such as `$1`, `$2` with `pool.query`.
- Python uses psycopg2 `%s` placeholders for user-supplied IDs and place-name patterns.
- Destination list and detail endpoints issue direct reads.
- Booking creation and rescheduling sum `number_of_people` for `Booked` rows before writing.
- Cancel and reschedule insert prior date/time into `bookinghistory`.
- The AI service reads destination fields and aggregate booking counts directly, independently of Express.

## Schema and setup notes

- No SQL migrations/DDL are present, so application setup cannot create the required tables from this repository alone.
- The embedding builder relies on implicit column positions from `SELECT *`.
- The complete schema, column types, constraints, and indexes must be confirmed from the database used for deployment.
