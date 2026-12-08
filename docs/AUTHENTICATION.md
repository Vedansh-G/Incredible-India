# Authentication

## Implemented account flow

Account endpoints are declared in `backend/src/routes/authRoutes.js` and implemented by `backend/src/controllers/authController.js`.

### Signup

1. The React signup form posts `username`, `password`, and the fixed role `Citizen` to `POST /api/auth/signup`.
2. The handler checks `users.username` for an existing row.
3. The handler hashes the supplied password with bcrypt using a work factor of 10.
4. It inserts the user into PostgreSQL and signs a JWT with `userId` and `role` claims, expiring after seven days.
5. The response includes the token and a restricted user object (`userId`, `username`, `role`).
6. The frontend retains the returned account information for subsequent navigation and protected API requests.

### Login

1. The React login form posts `username` and `password` to `POST /api/auth/login`.
2. The controller selects the user row by username and uses `bcrypt.compare` against `password_hash`.
3. A matching password results in the same seven-day JWT claim set and public user response described above.

The current account flow supports username/password sign-in.

## JWT use and verification

`backend/src/middleware/authMiddleware.js`:

1. Reads the `Authorization` request header.
2. Returns 401 if the header is absent.
3. Reads the bearer token from the authorization header.
4. Calls `jwt.verify` with `process.env.JWT_SECRET`.
5. Sets the decoded claims on `req.user` and calls `next()`, or returns 401 if verification fails.

The client convention is:

```http
Authorization: Bearer <JWT>
```

Route-level handlers use `req.user.userId` to scope user-owned booking and profile operations.

## Protected routes

| Handlers | JWT middleware |
|---|---|
| `POST /api/citizens/register`, `GET /api/citizens/me` | Required |
| All `/api/bookings` handlers | Required |
| `POST /api/payment/create-order` | Required |

The React `ProtectedRoute` checks for a token before rendering the protected page. The API middleware verifies tokens for protected handlers.

## Browser storage

After signup or login, the client retains the returned JWT and user details for subsequent requests. Logout clears the client-side account state.

## Error responses

The middleware returns:

- 401 `{ "message": "No token provided" }` if there is no authorization header.
- 401 `{ "message": "Invalid Token" }` when parsing/verification fails.

## Operational note

The repository describes the implemented local account flow and does not provide a production authentication deployment profile or compliance certification.
