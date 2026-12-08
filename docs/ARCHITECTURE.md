# Architecture

## Scope and runtime components

The checked-in application consists of a Vite/React browser client, a Node/Express REST API, and a separate Flask service for AI chat. The Express and Flask processes each open their own PostgreSQL connection. No deployment topology, container setup, database schema/migrations, or production reverse proxy is included.

```mermaid
flowchart LR
    Browser["Browser<br/>React 19 + Vite"]
    Api["Express 5 API<br/>backend/server.js"]
    Ai["Flask API<br/>ai/app.py"]
    Pg[("PostgreSQL")]
    Rz["Razorpay Orders API"]
    Checkout["Razorpay Checkout.js"]
    Groq["Groq chat completions"]
    Owm["OpenWeatherMap"]
    Meteo["Open-Meteo"]

    Browser -->|"JSON API calls<br/>localhost:5000 in UI source"| Api
    Browser -->|"POST /chat<br/>localhost:8000 in UI source"| Ai
    Browser -->|"Checkout.js and VITE_RAZORPAY_KEY_ID"| Checkout
    Checkout -->|"checkout response"| Browser
    Api -->|"pg queries"| Pg
    Ai -->|"psycopg2 queries"| Pg
    Api -->|"order creation"| Rz
    Browser -->|"current weather request"| Meteo
    Ai -->|"weather request"| Owm
    Ai -->|"retrieved context + question"| Groq
```

The frontend URLs are hard-coded to localhost rather than read from a configurable API base URL. Express listens on `process.env.PORT`; the UI expects port 5000. The Python service listens on port 8000.

## Frontend

- `src/main.jsx` mounts the React app and imports `src/index.css`.
- `src/App.jsx` defines routes. Most account, dashboard, registration, booking, and destination screens use `ProtectedRoute` to check for an authentication token.
- `src/pages/` contains login, signup, destination dashboard/detail, profile registration, booking, booking list, and AI chat views.
- `src/components/` provides navigation, destination cards, a theme control, and weather display. `ThemeContext` stores the theme in local storage.
- Axios calls from pages use direct localhost URLs. No shared API client or token-injecting interceptor was found.
- `WeatherWidget` directly fetches Open-Meteo current conditions using default coordinates `28.6139, 77.209` (Delhi). The widget uses fallback display values on fetch exceptions.

## Express API

`backend/server.js` loads dotenv, installs general CORS and JSON middleware, mounts route modules, attempts a PostgreSQL connection, and listens on `PORT`.

| Route module | Prefix | Responsibilities |
|---|---|---|
| `authRoutes.js` | `/api/auth` | Signup and login |
| `citizenRoutes.js` | `/api/citizens` | Authenticated traveler registration and profile lookup |
| `bookingRoutes.js` | `/api/bookings` | Authenticated create/list/reschedule/cancel handlers |
| `touristRoutes.js` | `/api/tourists` | Public destination list and detail queries |
| `paymentRoutes.js` | `/api/payment` | Authenticated Razorpay order creation |
| `verificationRoutes.js` | `/api/payment` | Payment signature verification |

Controllers issue SQL directly through a shared `pg.Pool` configured from `DB_*` environment variables. Queries generally use positional parameters. Database setup is managed outside the application; no migrations are included.

## AI service and retrieval data

`ai/app.py` exposes `POST /chat`. `ai/chatbot.py` initializes a PostgreSQL connection, a Groq client, a Sentence Transformers encoder, and reads `ai/vector_store/tourist.index` plus `docs.pkl` relative to the process working directory. It supports explicit keyword-based data branches and a general retrieval-augmented answer branch. `ai/build_embeddings.py` extracts destination records from PostgreSQL, creates text documents, embeds them, and overwrites the local FAISS and pickle files.

The AI service independently queries PostgreSQL for destination details, aggregate bookings, and capacity. It does not call the Express API. Weather-related AI answers use OpenWeatherMap; the separate frontend widget uses Open-Meteo.

## Data flow: protected request

```mermaid
sequenceDiagram
    actor User
    participant UI as React page
    participant Guard as ProtectedRoute
    participant API as Express
    participant JWT as authMiddleware
    participant DB as PostgreSQL
    User->>UI: Open protected route
    UI->>Guard: Check for authentication token
    alt Token absent
        Guard-->>UI: Navigate to /
    else Token present
        UI->>API: Request with Authorization header
        API->>JWT: Verify JWT using JWT_SECRET
        JWT->>JWT: Set req.user from decoded claims
        JWT->>DB: Controller query
        DB-->>JWT: Query result
        JWT-->>UI: JSON response
    end
```

Protected API handlers verify the JWT server-side before accessing user-scoped data.

## Data flow: booking and payment

```mermaid
sequenceDiagram
    actor User
    participant UI as BookingPage
    participant API as Express
    participant RP as Razorpay
    participant DB as PostgreSQL
    User->>UI: Select date, time slot, traveler count
    UI->>API: POST /api/payment/create-order with amount and JWT
    API->>RP: Create order in INR (amount multiplied by 100)
    RP-->>API: Order response
    API-->>UI: Order response
    UI->>RP: Open Checkout.js
    RP-->>UI: Payment identifiers and signature
    UI->>API: POST /api/payment/verify with signature fields
    API->>API: Recompute and compare HMAC-SHA256
    API-->>UI: Verification result
    UI->>API: POST /api/bookings with JWT and booking details
    API->>DB: Capacity check then insert booking row
    API-->>UI: Booking row
```

The order, signature verification, and booking creation steps are described in [Payment flow](PAYMENT_FLOW.md).

## API interaction and local ports

| Component | Local address used by source | Configurable in source |
|---|---|---|
| Vite frontend | Vite default (typically `http://localhost:5173`) | Vite CLI |
| Express | Browser code uses `http://localhost:5000` | `PORT` |
| Flask AI | Browser code uses `http://localhost:8000` | `app.py` currently hard-codes 8000 |

No reverse proxy or shared environment-based API URL is configured.

## Integration notes

- Both services require a database created externally; no SQL schema or migrations are checked in.
- `ai/vector_store` contains generated/binary artifacts tracked alongside source; the embedding generator expects to run from the `ai` directory.
- Frontend and AI weather use different external providers and separate code paths.
