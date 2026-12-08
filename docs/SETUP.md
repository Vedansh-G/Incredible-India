# Local setup

This guide covers the commands and configuration indicated by the checked-in scripts. It does not provision PostgreSQL or invent a schema: no DDL/migrations or seed script are present.

## Prerequisites

- Node.js and npm compatible with the versions in the root and backend lockfiles/manifests.
- A PostgreSQL server with a database and the tables/columns expected by the app. The repository does not include SQL to create them or sample destination rows.
- Python with the packages in `ai/requirements.txt`; a Python version is not declared in project metadata.
- Credentials for any external integrations being exercised: Razorpay, Groq, and OpenWeatherMap. Open-Meteo's frontend request does not use an API key in the source.
- A browser with network access for Google Fonts, external destination images, and Razorpay Checkout.js where used.

## Configure environment values

No `.env.example` is checked in. Create local, untracked environment files as needed, using only your own values. Do not copy secrets into README/docs or commit them.

| Variable | Consumer | Purpose |
|---|---|---|
| `PORT` | `backend/server.js` | Express listen port; frontend source assumes 5000 |
| `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME` | Express and Python AI | PostgreSQL connection |
| `JWT_SECRET` | Express auth controllers and middleware | JWT signing and verification |
| `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET` | Express Razorpay SDK / verification handler | Server API client and HMAC verification |
| `VITE_RAZORPAY_KEY_ID` | Vite booking page | Public Checkout.js key identifier |
| `GROQ_API_KEY` | `ai/chatbot.py` | Groq chat completions |
| `WEATHER_API_KEY` | `ai/weather.py` | OpenWeatherMap current weather |

The backend calls `dotenv.config()` with the process working directory as its default search root. Run `npm run dev` from `backend/` and place that service's `.env` there, or otherwise ensure the variables are in the process environment. Python's `load_dotenv()` also searches from the working directory; run the AI application from `ai/` and configure variables there or in the process environment. Vite reads its `VITE_*` setting from the frontend root environment.

The Razorpay key ID appears in both backend and frontend configurations: set the backend `RAZORPAY_KEY_ID` and Vite `VITE_RAZORPAY_KEY_ID` to the matching public key ID for the same Razorpay account/mode. Keep the key secret server-side only.

## PostgreSQL

1. Create a PostgreSQL database outside this application.
2. Configure `DB_*` variables for both backend and AI processes.
3. Create and seed the `users`, `citizens`, `touristsite`, `booking`, and `bookinghistory` tables with the columns used by source code.
4. Confirm destination records exist before testing listing, booking, AI lookup, or embedding generation.

The repository does not contain a schema, migrations, seed data, or SQL bootstrap instructions, so exact column types and constraints must be obtained from the database owner/developer. The required columns inferred from code are listed in [Database](DATABASE.md).

## Install JavaScript dependencies

From the repository root, install frontend dependencies and launch Vite:

```powershell
npm install
npm run dev
```

In another terminal, install and start the Express API:

```powershell
Set-Location backend
npm install
npm run dev
```

The frontend uses `http://localhost:5000` for Express. Set `PORT=5000` for the backend in the local environment to match that source configuration. The frontend Vite server uses the Vite default port unless overridden.

For production frontend asset generation, the root manifest declares `npm run build`; `npm run preview` serves the generated build locally. No production deployment procedure is included.

## Install and run the Python AI service

From the repository root, create and activate a Windows virtual environment, then install the pinned requirements:

```powershell
py -m venv ai\venv
.\ai\venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r ai\requirements.txt
Set-Location ai
python app.py
```

The Flask app listens on port 8000, which matches the AI chat page. The AI service uses the Groq Python SDK. It is referenced by the chatbot but is not declared in `ai/requirements.txt`; install it into the active environment if it is not already available:

```powershell
python -m pip install groq
```

The project does not pin a Groq SDK version.

### Rebuild vector artifacts

With the Python dependencies and PostgreSQL configured, run from the `ai` directory:

```powershell
python build_embeddings.py
```

This reads all rows from `touristsite` and rewrites `vector_store/tourist.index` and `vector_store/docs.pkl`. The chatbot opens these paths relative to its working directory, so start `python app.py` from `ai/` as well. The model identifier is `all-MiniLM-L6-v2`; the embedding library may need to download model assets when first used.

## Manual smoke scripts

The repository has no declared Python test runner, backend test suite, or frontend test script. `ai/test.py` sends a live “Hello” request to Groq and `ai/test_weather.py` requests current weather for Mumbai; both require external credentials/network access and are manual smoke scripts, not offline unit tests.

The root scripts are:

| Command | Result |
|---|---|
| `npm run dev` | Start Vite development server |
| `npm run build` | Build frontend assets |
| `npm run lint` | Run ESLint on the frontend workspace |
| `npm run preview` | Preview the built frontend |

Backend scripts:

| Command | Result |
|---|---|
| `npm run dev` | Start `server.js` under nodemon |
| `npm start` | Start `server.js` with Node |

## Troubleshooting

- **API connection refused:** Check that Express is listening on port 5000 and the AI service on port 8000. Those addresses are hard-coded in frontend pages.
- **Database connection errors:** Check the process working directory and that all `DB_*` values are set; both services need the same accessible database.
- **Missing relation/column:** The project does not ship schema setup. Ensure the external schema matches SQL and field access documented in [Database](DATABASE.md).
- **AI import error for `groq`:** Install the Groq Python SDK in the active environment as described above.
- **FAISS or pickle file not found:** Start from the `ai` directory and verify `vector_store/tourist.index` and `vector_store/docs.pkl` exist; rebuild only after the database and Python dependencies are ready.
- **Razorpay checkout not opening:** Check Checkout.js network access and provide the matching Vite public key ID. The server secret must remain in backend environment only.
- **Weather unavailable:** AI weather requires `WEATHER_API_KEY`; the frontend calls Open-Meteo directly. External network/API failures can affect either service.

## Deployment status

There are no checked-in containers, hosting manifests, CI deployment workflows, or deployment documentation. This local multi-process setup is not a production deployment recipe; frontend API URLs and service configuration need environment-specific preparation before hosting.
