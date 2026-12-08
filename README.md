# Incredible India

A full-stack tourism discovery and booking application. Visitors can browse destinations backed by PostgreSQL, create an account, submit a traveler profile, request a booking through Razorpay Checkout, and ask a destination-aware AI assistant questions.

This guide describes the capabilities and interfaces present in the repository.

## Project overview

The repository contains three independently started services:

1. A React single-page application built with Vite.
2. An Express API for authentication, destinations, traveler registration, bookings, and Razorpay order creation/payment verification.
3. A Flask AI service for tourism questions, retrieval from a local FAISS index, selected live-data lookups, and weather requests.

The Express API and AI service each connect directly to PostgreSQL. There is no checked-in database migration/schema, automated deployment configuration, or shared API client configuration. See [Architecture](docs/ARCHITECTURE.md) and [Setup](docs/SETUP.md).

## Features present in source

- Destination listing and detail views with text filtering.
- Username/password signup and login, password hashing with bcrypt, and signed JWTs.
- Traveler profile registration fields and authenticated profile lookup.
- Booking creation, capacity checks, booking history writes on cancel/reschedule, and a “my bookings” query.
- Razorpay order creation, Checkout integration, and server-side HMAC-SHA256 signature comparison.
- Tourism assistant using a Sentence Transformers embedding model, a FAISS flat-L2 index, PostgreSQL destination context, and Groq chat completions.
- Weather data from Open-Meteo in the frontend and OpenWeatherMap in the AI service.
- Light/dark theme selection stored in browser local storage.

## Screenshots

No product screenshots are checked into the repository. Add real screenshots here when available:

| Screen | Screenshot |
|---|---|
| Destination dashboard | _Screenshot placeholder — add an image under `docs/images/` and link it here._ |
| Destination details and assistant | _Screenshot placeholder — add an image under `docs/images/` and link it here._ |
| Booking and checkout | _Screenshot placeholder — add an image under `docs/images/` and link it here._ |

## Technology stack

| Area | Technologies found in manifests/source |
|---|---|
| Frontend | React 19, React Router 7, Vite 8, Tailwind CSS 4, Axios, Framer Motion, React Icons |
| Backend | Node.js, Express 5, `pg`, `bcrypt`, `jsonwebtoken`, `cors`, `dotenv`, Razorpay Node SDK |
| Database | PostgreSQL, accessed from Node via `pg` and from Python via `psycopg2-binary` |
| AI/ML | Flask, Flask-CORS, Sentence Transformers (`all-MiniLM-L6-v2`), FAISS CPU, Groq Python SDK |
| Integrations | Razorpay Checkout, Groq chat completions (`llama-3.3-70b-versatile`), OpenWeatherMap, Open-Meteo |

Versions/ranges are declared in [`package.json`](package.json), [`backend/package.json`](backend/package.json), and [`ai/requirements.txt`](ai/requirements.txt). The Python requirements file pins many packages but does not state a supported Python version.

## System architecture

```mermaid
flowchart LR
    Browser["React + Vite browser app"]
    Api["Express API<br/>port from PORT<br/>expected locally on 5000"]
    Ai["Flask AI API<br/>port 8000"]
    Db[("PostgreSQL")]
    Checkout["Razorpay Checkout"]
    Razorpay["Razorpay Orders API"]
    Groq["Groq chat completions"]
    Owm["OpenWeatherMap"]
    OpenMeteo["Open-Meteo"]

    Browser -->|"REST / JSON; JWT for protected API calls"| Api
    Browser -->|"POST /chat"| Ai
    Browser -->|"Checkout.js; public key"| Checkout
    Checkout -->|"payment response"| Browser
    Api -->|"SQL via pg"| Db
    Ai -->|"SQL via psycopg2"| Db
    Api -->|"create order"| Razorpay
    Browser -->|"weather fetch"| OpenMeteo
    Ai -->|"weather request"| Owm
    Ai -->|"prompt + retrieved context"| Groq
```

The AI service retrieves destination documents from a locally stored FAISS index and adds destination data read from PostgreSQL. The frontend weather widget uses default coordinates for Delhi. Details and sequence diagrams are in [Architecture](docs/ARCHITECTURE.md).

## Project structure

```text
.
├── ai/
│   ├── app.py
│   ├── build_embeddings.py
│   ├── chatbot.py
│   ├── dynamic_data.py
│   ├── weather.py
│   ├── requirements.txt
│   └── vector_store/       # FAISS index and pickled document list
├── backend/
│   ├── server.js
│   ├── package.json
│   └── src/
│       ├── config/         # PostgreSQL pool and Razorpay client
│       ├── controllers/   # SQL-backed request handlers
│       ├── middleware/    # JWT verification
│       └── routes/
├── docs/                  # Architecture, API, flow, schema, and setup guides
├── public/
├── src/
│   ├── components/
│   ├── context/
│   ├── data/
│   ├── pages/
│   └── routes/
├── package.json
└── vite.config.js
```

## Important modules and workflows

- **Frontend:** [`src/App.jsx`](src/App.jsx) declares browser routes. Pages call the Express API directly using `http://localhost:5000`; the assistant also calls `http://localhost:8000/chat`. [`src/routes/ProtectedRoute.jsx`](src/routes/ProtectedRoute.jsx) checks for an authentication token before rendering protected pages.
- **Express API:** [`backend/server.js`](backend/server.js) mounts route modules. Controllers execute parameterized PostgreSQL statements; there is no checked-in schema/migration source.
- **Authentication:** Signup/login are implemented in [`backend/src/controllers/authController.js`](backend/src/controllers/authController.js). Passwords are bcrypt-hashed, and JWTs contain `userId` and `role` with a seven-day expiry. The client sends the returned token in the `Authorization` header for protected API routes. See [Authentication](docs/AUTHENTICATION.md).
- **AI/RAG:** [`ai/build_embeddings.py`](ai/build_embeddings.py) exports destination text, embeds it with `all-MiniLM-L6-v2`, and writes a FAISS index plus a pickle file. [`ai/chatbot.py`](ai/chatbot.py) retrieves the nearest three documents, builds a constrained tourism prompt, and calls Groq. Several exact-keyword questions instead use direct SQL or the weather helper. See [RAG pipeline](docs/RAG_PIPELINE.md).
- **Booking/payment:** [`src/pages/BookingPage.jsx`](src/pages/BookingPage.jsx) requests an order, opens Razorpay Checkout, submits the returned payment response for signature verification, and then submits a booking. See [Payment flow](docs/PAYMENT_FLOW.md).
- **Database:** Tables and columns below are inferred from SQL statements and field access; table DDL, types, indexes, constraints, and seed data are not included. See [Database](docs/DATABASE.md).

## Authentication workflow

```mermaid
sequenceDiagram
    actor User
    participant UI as React app
    participant API as Express API
    participant DB as PostgreSQL
    User->>UI: Submit username and password
    UI->>API: POST /api/auth/signup or /api/auth/login
    API->>DB: Look up user; insert on signup
    API->>API: bcrypt hash/compare; sign JWT (7 days)
    API-->>UI: Token and public user fields
    UI->>UI: Retain token/user for subsequent requests
    UI->>API: Protected request with Authorization header
    API->>API: jwt.verify(token, JWT_SECRET)
    API->>DB: Handler query using token userId
    API-->>UI: JSON response
```

## RAG question workflow

```mermaid
sequenceDiagram
    actor User
    participant UI as React assistant
    participant AI as Flask /chat
    participant DB as PostgreSQL
    participant FAISS as Local FAISS index
    participant LLM as Groq chat completions
    User->>UI: Ask question for a destination
    UI->>AI: POST /chat {question, touristId}
    AI->>DB: Read destination context when touristId is supplied
    opt Matched direct-data question
        AI->>DB: Query bookings/capacity or weather provider
        AI-->>UI: Direct answer
    end
    AI->>FAISS: Embed query and search top 3
    FAISS-->>AI: Matching document indexes
    AI->>LLM: Prompt with page context, retrieved text, and question
    LLM-->>AI: Generated answer
    AI-->>UI: {answer}
```

## Payment workflow

```mermaid
sequenceDiagram
    actor User
    participant UI as React app
    participant API as Express API
    participant RP as Razorpay
    participant DB as PostgreSQL
    User->>UI: Submit date, slot, and traveler count
    UI->>API: POST /api/payment/create-order (JWT, amount)
    API->>RP: Create INR order
    RP-->>API: Order
    API-->>UI: Order fields
    UI->>RP: Open Checkout.js with public key and order ID
    RP-->>UI: order_id, payment_id, signature
    UI->>API: POST /api/payment/verify (payment fields)
    API->>API: Compare HMAC-SHA256 signature
    API-->>UI: {success}
    UI->>API: POST /api/bookings with booking/payment fields (JWT)
    API->>DB: Check capacity and insert booking
    API-->>UI: Created booking
```

The implementation has no Razorpay webhook or server-side payment record update in the verification handler. Read [Payment flow](docs/PAYMENT_FLOW.md) before treating this as production-ready.

## API documentation

The Express API route list, methods, body fields, authentication requirements, and observed response/error shapes are in [API documentation](docs/API_DOCUMENTATION.md). The Flask AI endpoint is documented there as well.

## Database design overview

Code references the PostgreSQL tables `users`, `citizens`, `touristsite`, `booking`, and `bookinghistory`. Booking and user/destination relationships are expressed in SQL by `user_id`, `tourist_id`, and `booking_id`; actual foreign-key constraints cannot be confirmed without DDL. Refer to [Database documentation](docs/DATABASE.md) for accessed fields and limitations.

## Installation and local setup

See the detailed [Setup guide](docs/SETUP.md). At a high level, the three services are installed and launched separately:

```powershell
# Frontend, from repository root
npm install
npm run dev

# Express API, in another terminal
Set-Location backend
npm install
npm run dev

# Python service, from an activated environment
Set-Location ..\ai
python app.py
```

The frontend is configured in source to reach the Express API at port 5000 and the AI service at port 8000. Configure environment variables listed in [Setup](docs/SETUP.md); do not put real secrets in tracked files.

## Environment variables

No `.env.example` is present. The variable names below are read by source code; values are intentionally not included.

| Service | Variables |
|---|---|
| Express | `PORT`, `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`, `JWT_SECRET`, `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET` |
| Vite frontend | `VITE_RAZORPAY_KEY_ID` |
| Python AI | `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`, `GROQ_API_KEY`, `WEATHER_API_KEY` |

The frontend and backend Razorpay key identifiers are configured separately in source. Read [Setup](docs/SETUP.md) for where each process loads its environment.

## Running and testing

The root scripts are `npm run dev`, `npm run build`, `npm run lint`, and `npm run preview`. The backend scripts are `npm run dev` and `npm start`. There is no JavaScript test script or backend test suite. `ai/test.py` makes a Groq “Hello” request, and `ai/test_weather.py` prints an OpenWeatherMap lookup; these are manual smoke scripts, not isolated automated tests. The frontend AI request also depends on the local AI service.

## Deployment

No deployment manifest, container definition, CI workflow, or production start guide is checked in. The frontend uses local API URLs, so deployment requires environment-specific configuration. The repository does not make production-readiness or compliance claims.

## Deployment and operational scope

- The repository documents local development workflows; it does not include a deployment profile or security/compliance certification.
- Configure credentials outside source control and review environment-specific operational requirements before hosting the services.

## Feature scope

- Account access in the current application uses username and password. Google sign-in is not part of the implemented account flow.
- Traveler registration is available. The current API accepts document reference strings; binary document upload is not part of the documented API.
- The frontend and AI service use separate weather integrations, and the frontend widget uses default Delhi coordinates.
- No database schema/migrations, deployment configuration, or automated application test suite is included.

## Future improvements

Potential next steps include adding a versioned PostgreSQL schema, expanding automated integration tests, and preparing environment-specific deployment configuration.

## Detailed documentation

- [Architecture](docs/ARCHITECTURE.md)
- [API documentation](docs/API_DOCUMENTATION.md)
- [Authentication](docs/AUTHENTICATION.md)
- [RAG pipeline](docs/RAG_PIPELINE.md)
- [Payment flow](docs/PAYMENT_FLOW.md)
- [Database](docs/DATABASE.md)
- [Setup](docs/SETUP.md)
