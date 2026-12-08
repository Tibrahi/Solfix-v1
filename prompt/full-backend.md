# Solfix Backend — Complete Implementation Guide

This guide describes the backend implementation in this repository from startup through database access, authentication, API behavior, and deployment. The backend has two execution entry points: a local Express server and a set of Vercel serverless function handlers. They share database/session helpers, but the routing and some response behavior are implemented separately.

## 1. Backend overview

The backend is a Node.js application using ES modules. Its responsibilities are:

- Accept public course-registration submissions.
- Authenticate administrators and manage bearer-token sessions.
- Provide protected applicant listing, search, update, and deletion operations.
- Return dashboard statistics and allow administrator credential changes.
- Store data in MongoDB when configured, with in-memory fallback collections for operation without a working database connection.
- Expose health checks and support local Express or Vercel serverless deployment.

The principal technologies are Express, the MongoDB Node driver, `bcryptjs`, `cors`, and `dotenv`. API calls exchange JSON. The frontend stores the returned session token and sends it in the `Authorization: Bearer <token>` header for protected operations.

## 2. Source map

```text
backend/
├── index.js                    Local Express app, middleware, routes, server startup
├── package.json                Runtime scripts and dependencies
├── vercel.json                 Serverless build, URL routing, and function settings
├── .gitignore                  Excludes node_modules and environment files
└── api/
    ├── health.js               Vercel health function
    ├── lib/
    │   └── db.js               MongoDB, admin, in-memory, and session helpers
    ├── applicants/
    │   ├── index.js            Public create and protected list/search handlers
    │   └── [id].js             Protected single-read, update, and delete handler
    └── admin/
        ├── login.js            Vercel admin login function
        ├── logout.js           Vercel session termination function
        ├── verify.js           Vercel session verification function
        ├── stats.js            Vercel statistics function
        └── credentials.js      Vercel credential-update function
```

`backend/index.js` implements a parallel Express route set for local or persistent Node hosting. `backend/api` contains standalone request handlers used by Vercel. Both import shared operations from `api/lib/db.js`.

## 3. Local Express server startup

### Initialization (`backend/index.js`)

The Express entry point:

1. Imports Express, CORS, dotenv, MongoDB `ObjectId`, bcrypt, crypto, and shared database helpers.
2. Loads environment variables with `dotenv.config()`.
3. Creates an Express app and uses `PORT`, defaulting to `5000`.
4. Configures CORS, request logging, JSON parsing, and URL-encoded parsing.
5. Registers health, admin, and applicant routes.
6. Registers JSON 404 and global error handlers.
7. Calls `startServer()`, which connects to MongoDB if possible, initializes the administrator, then listens on the configured port.

Both Express body parsers allow requests up to 10 MB. On startup, MongoDB failure is logged and the app attempts to use in-memory storage. `ADMIN_PASSWORD` is required by admin initialization; without it, initialization throws instead of creating an administrator with a default password.

### CORS policy

The Express server allows:

- Local development origins on localhost and 127.0.0.1 ports 5173 and 3000.
- Additional origins from comma-separated `ALLOWED_ORIGINS`.
- The `BACKEND_URL` value if configured.
- HTTPS subdomains matching `*.vercel.app` and `*.onrender.com`.
- Requests with no `Origin` header, such as command-line clients.

It enables credentials, permits GET/POST/PUT/PATCH/DELETE/OPTIONS, allows JSON, Authorization, and `X-Requested-With` headers, and caches preflight responses for 24 hours. An unapproved origin is logged and rejected by the CORS callback.

### Request logging and error output

Every Express request logs an ISO timestamp, method, path, status, and elapsed milliseconds when the response finishes. Unknown routes return JSON containing the requested path and method plus a list of supported endpoints. The final error middleware returns a generic production message; outside production it includes the error message.

## 4. Shared storage and database layer (`api/lib/db.js`)

### Runtime state

The module maintains shared process-level references for the Mongo client, database, applicants/admins/sessions collections, a boolean connection flag, current admin credentials, and admin initialization state. In-memory alternatives are:

- An applicants array.
- A sessions `Map`.
- A single in-memory admin credentials object.

Accessor functions expose these references and the Mongo-connected state to route handlers.

### MongoDB connection

`connectToMongoDB()` reads `MONGODB_URI`. If it is missing or still contains the placeholder strings `<username>` or `<password>`, it logs that MongoDB is not configured and returns `false`.

Otherwise it connects a `MongoClient`, selects the default database from the URI, and binds:

- `applicants` collection.
- `admins` collection.
- `sessions` collection.

It creates indexes for applicant submission time, email, and status; a unique index on session token; and a TTL index on session `expiresAt`. On a connection/index error it logs the error message, returns `false`, and leaves the application able to use its in-memory path. The module skips repeat connection work after a successful connection.

### Admin initialization and credentials

`initializeAdmin()` runs once per module instance. It reads:

- `ADMIN_PASSWORD` (required).
- `ADMIN_EMAIL` (default `admin@solfix.com`).
- `ADMIN_PHONE` (default `+1234567890`).
- `ADMIN_USERNAME` (default `admin`).

The password is hashed using bcrypt with cost factor 12. With MongoDB connected, initialization looks for an admin matching the configured email or username. If none exists, it inserts a record with an ObjectId. If an account exists, it loads the stored hash and account details and fills in a missing phone from configuration. If lookup/insert fails, it logs the error and falls back to in-memory credentials.

Without MongoDB, it creates in-memory credentials using the configured identity and hashed password. `loadAdminFromDB()` separately loads the first admin document it finds into process memory.

### Sessions

Session tokens are generated using `crypto.randomBytes(64).toString('hex')`. A session records admin ID, email, username, creation time, and an expiry time 24 hours after creation. Sessions go into MongoDB when connected and otherwise into the in-memory map.

`validateSession(token)` finds the stored session and rejects missing or expired sessions. Expired entries are removed from the selected store. MongoDB's TTL index also expires session records. `deleteSession(token)` removes a session. `authenticateSession(token)` wraps validation and returns only admin identity fields, or `null` if validation fails.

In-memory applicant and session state is process-local and is lost when that process stops. In a serverless environment, process memory may not be shared consistently between function instances, so MongoDB is the persistence mechanism for deployments that need durable records or sessions.

## 5. API surface

The local Express and Vercel handlers expose these paths:

| Method | Path | Access | Purpose |
|---|---|---|---|
| `GET` | `/` | Public, Express only | Render-host health/status response |
| `GET` | `/api/health` | Public | Health and Mongo connection status |
| `POST` | `/api/admin/login` | Public | Verify credentials and create a session |
| `POST` | `/api/admin/logout` | Bearer token | Delete the current session |
| `GET` | `/api/admin/verify` | Bearer token | Verify a session and return admin identity |
| `GET` | `/api/admin/stats` | Bearer token | Return applicant counts and distributions |
| `PUT` | `/api/admin/credentials` | Bearer token | Change admin identity/password |
| `POST` | `/api/applicants` | Public | Create an applicant registration |
| `GET` | `/api/applicants` | Bearer token | List/filter/search applicants |
| `GET` | `/api/applicants/:id` | Bearer token | Get one applicant |
| `PATCH` | `/api/applicants/:id` | Bearer token | Update status and/or admin notes |
| `DELETE` | `/api/applicants/:id` | Bearer token | Delete an applicant |

The Vercel routes omit the `/api` prefix in their source filenames because `backend/vercel.json` maps `/api/...` public URLs to the corresponding JavaScript functions.

## 6. Endpoint behavior

### Health checks

The Express `GET /` response identifies the service as `solfix-backend`, reports MongoDB status, timestamp, version, and a short endpoint list. Express `GET /api/health` reports status, MongoDB status, timestamp, and version.

The Vercel `GET /api/health` handler first calls `connectToMongoDB()`, then returns status, Mongo connection state, and timestamp. It supports OPTIONS preflight and rejects other methods with 405. A failed Mongo connection is represented as `"mongodb": "disconnected"` in a successful health response; a thrown handler error produces a 500 response.

### Admin login

`POST /api/admin/login` accepts:

```json
{
  "identifier": "email, phone, or username",
  "password": "administrator password"
}
```

The handler connects to MongoDB if possible, initializes the configured admin, and loads credentials from MongoDB if needed. Missing values return 400. Identity is compared against email, phone, or username, and the password against the stored bcrypt hash. Invalid identity or password returns 401. Success creates a 24-hour session and returns:

```json
{
  "success": true,
  "token": "session token",
  "admin": {
    "id": "admin id",
    "username": "admin username",
    "email": "admin email"
  }
}
```

The Express implementation compares email and username case-insensitively and phone exactly. The Vercel login handler compares all three values exactly. This is a behavioral difference between the two entry points.

### Logout and session verification

Both operations read the bearer token from the Authorization header.

- Logout validates the session, deletes it, and returns a success message. Missing/invalid token responses differ slightly between Express and Vercel handlers.
- Verify returns `valid: true` and the admin's id, username, and email when the token is valid.

Invalid-session status codes are not fully consistent: the Express verify route returns 401 for a missing or invalid token; serverless verify returns 401 for both. Protected applicant/statistics/credential routes generally return 401 when no token is supplied and 403 when a supplied token is invalid or expired.

### Applicant creation

`POST /api/applicants` is public. It requires `fullName`, `email`, and `mobileNumber`; missing values produce 400. It stores the request body plus server-assigned `submittedAt`, `updatedAt`, and `status: "pending"`.

With MongoDB, the handler inserts a document and returns its database ID as `applicantId`. In fallback mode, it generates a string ID based on the in-memory array length and appends the record. Success returns HTTP 201 with `success`, a message, and the new applicant ID.

The current form can include optional Facebook name, work, address, course, training format, payment mode, payment proof, and notes. The payment-proof image is submitted as a data URL inside JSON, so the JSON body limit applies to this payload.

### Applicant list, search, and filtering

`GET /api/applicants` requires a valid bearer session. Query parameters include:

- `status`: filter by status; `all` is treated as no status filter.
- `search`: case-insensitive match against full name, email, or phone.
- `sortBy`: database field to sort by; defaults to `submittedAt`.
- `order`: `desc` by default; other values use ascending order.

The Mongo implementation constructs a query and sorts results, and returns `{ success, total, applicants }`. Each result includes a string `id` derived from Mongo `_id`. The in-memory implementation applies corresponding filtering and sorting to an array copy. There is no pagination in the current route.

### Single applicant, status update, and deletion

All `/api/applicants/:id` operations require authentication.

- `GET` returns one applicant in `{ success, applicant }`, or 404 when no record exists.
- `PATCH` accepts optional `status` and `notes`. It updates `updatedAt`, writes `adminNotes` when notes are provided, and returns the updated applicant. A missing record returns 404.
- `DELETE` removes the record and returns a success message; a missing record returns 404.

Mongo-backed single-record operations construct an `ObjectId` from the URL ID. Invalid IDs or database failures are caught and return the route's generic 500 response. The in-memory path matches its string `id`.

### Dashboard statistics

`GET /api/admin/stats` requires authentication. The handler calculates:

- `totalApplicants`.
- `pendingCount`, `approvedCount`, and `rejectedCount`.
- `courseDistribution`, keyed by each applicant's course or `"Not specified"`.
- `recentSubmissions`, counting records submitted within the preceding seven days.

It returns `{ success: true, stats: { ... } }`. The current Mongo implementation reads all applicant documents into memory before calculating these values; the in-memory implementation scans its local array.

### Credential changes

`PUT /api/admin/credentials` requires a valid session and the current password. It accepts optional `email`, `phone`, `username`, and `newPassword`. The current password must verify against the active bcrypt hash. A new password, when supplied, is hashed with bcrypt cost factor 12. The handler updates process-level admin credentials and persists the new values to MongoDB when connected.

Success returns a message and the updated admin identity. The password hash is not included in the response. The endpoint does not itself revoke existing sessions.

The Express route calls `initializeAdmin()` before reading the in-memory credentials. The Vercel credentials handler does not call `initializeAdmin()` or `loadAdminFromDB()`; it reads `getAdminCredentials()` directly after session validation. Since session validation does not populate that variable, a serverless instance without previously initialized admin state can return “Admin credentials not available” even for a valid session.

## 7. Storage shapes

### Applicant document

An applicant record is based on the submitted JSON, with server-managed fields added:

```text
id (response projection; Mongo _id is the stored identifier)
fullName
email
mobileNumber
facebookName? 
presentWork?
presentAddress?
desiredCourse?
trainingFormat?
paymentMode?
paymentProof?       optional image data URL
additionalNotes?
status              starts as "pending"
submittedAt         server date
updatedAt           server date
adminNotes?         added by an administrator's PATCH request
```

The API currently checks only the three required identity/contact fields on creation. The browser handles the stricter course, training, payment, and format validations.

### Administrator and session documents

Admin documents store Mongo `_id`, email, phone, username, bcrypt password hash, and creation time. Session documents store the random token, admin identifiers, creation time, and expiry time. The token is used as the session lookup key and has a unique index.

## 8. Vercel serverless configuration

`backend/vercel.json` declares Vercel Node builds for `api/**/*.js`, maps each public `/api/...` endpoint to its matching function, sets `NODE_ENV` to production, and caps each function's execution duration at 30 seconds.

`api/health.js`, `api/admin/*`, and `api/applicants/*` each export a default handler receiving `(req, res)`. They set CORS response headers, handle OPTIONS preflight, and enforce allowed HTTP methods locally. Applicant list/create and ID handlers set a 10 MB body-parser limit. The functions call the shared Mongo helper as needed.

The serverless handlers and Express routes are separate implementations of the API contract, not one Express app mounted in Vercel. When changing a route, keep both implementations aligned unless one deployment mode is intentionally being retired.

## 9. Environment variables and local operation

The backend reads these variables:

| Variable | Use | Behavior in source |
|---|---|---|
| `PORT` | Local Express listener | Defaults to `5000` |
| `MONGODB_URI` | Mongo connection | Missing or placeholder URI selects in-memory behavior |
| `ADMIN_PASSWORD` | Initial admin password | Required by `initializeAdmin()` |
| `ADMIN_EMAIL` | Initial admin email | Defaults to `admin@solfix.com` |
| `ADMIN_PHONE` | Initial admin phone | Defaults to `+1234567890` |
| `ADMIN_USERNAME` | Initial admin username | Defaults to `admin` |
| `ALLOWED_ORIGINS` | Extra Express CORS origins | Comma-separated strings |
| `BACKEND_URL` | Added to Express CORS allowlist and logged on startup | Optional |
| `NODE_ENV` | Error detail behavior | Production hides internal error messages |

From the backend directory, `npm start` runs `node index.js`; `npm run dev` invokes `nodemon index.js`. The Vercel functions are deployed through the Vercel configuration rather than through these Express scripts.

## 10. Dependencies

`backend/package.json` defines:

- `express` for the local HTTP server.
- `mongodb` for database connectivity and ObjectId handling.
- `bcryptjs` for password hashing and verification.
- `cors` for Express cross-origin middleware.
- `dotenv` for local environment loading.
- `nodemon` as a development dependency.

The Vercel serverless handlers use the Node request/response interface supplied by the platform and do not instantiate the Express app.

## 11. Operational and consistency notes

- MongoDB is the persistent store. In-memory applicant, admin, and session state is a fallback and is not durable across process restarts; it is not a shared database across independently running serverless instances.
- Admin initialization requires `ADMIN_PASSWORD`, even when credentials already exist in MongoDB, because initialization checks the environment value before loading an existing admin.
- There are two implementations of many routes. Login matching behavior differs for case sensitivity, and response/status details are not perfectly identical across Express and Vercel handlers.
- The serverless credential-update handler depends on in-memory admin credentials being initialized in that function instance; it does not load them from MongoDB itself.
- The Vercel function handlers set wildcard `Access-Control-Allow-Origin` and `Access-Control-Allow-Credentials: true`; the Express deployment instead uses its configured origin allowlist.
- Session duration is 24 hours. MongoDB TTL cleanup complements explicit expiry checks performed during validation.
- Applicant listing and statistics currently have no pagination. Statistics load all Mongo applicant records before aggregating.
- Error responses are mostly endpoint-level generic messages; detailed server errors are logged by the backend rather than returned to clients.
- `backend/package.json` does not define a test or lint script.

## 12. Source references

- Express server and routes: `backend/index.js`
- Database, admin, and session helpers: `backend/api/lib/db.js`
- Applicant API: `backend/api/applicants/index.js`, `backend/api/applicants/[id].js`
- Admin API: `backend/api/admin/login.js`, `logout.js`, `verify.js`, `stats.js`, `credentials.js`
- Serverless health and routing: `backend/api/health.js`, `backend/vercel.json`
- Runtime scripts and dependencies: `backend/package.json`
