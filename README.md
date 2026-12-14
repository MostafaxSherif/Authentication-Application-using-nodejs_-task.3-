# Authentication API | Node.js & PostgreSQL

An Express authentication practice project with user registration, password hashing, JWT sign-in and a protected endpoint.

## API routes

| Method | Route | Purpose |
| --- | --- | --- |
| POST | `/api/auth/register` | Register using JSON `email` and `password` fields |
| POST | `/api/auth/login` | Return a JWT after credential verification |
| GET | `/api/auth/protected` | Access with `Authorization: Bearer <token>` |

## Stack

Node.js, Express, PostgreSQL (`pg`), bcryptjs, jsonwebtoken and dotenv.

## Local setup

1. Install Node.js, npm and PostgreSQL. Create a dedicated local development database.
2. Run `npm install` from the repository root.
3. Supply `DATABASE_URL` and `JWT_SECRET` in the local environment or an untracked `.env`. `PORT` is optional; the server defaults to port 5000. Exclude local credentials from Git before creating configuration files.
4. Preload dotenv before importing database-dependent modules:

```bash
node -r dotenv/config src/config/initDb.js
node -r dotenv/config src/server.js
```

The initialization script creates the local `users` table if absent. It is not a migration framework and must be pointed at the intended development database.

## Structure

- `src/routes/authRoutes.js` — endpoint definitions.
- `src/controllers/authController.js` — registration and sign-in.
- `src/models/userModel.js` — parameterized database queries.
- `src/middleware/authMiddleware.js` — JWT middleware.
- `src/config/` — database connection and initialization.

## Current scope

This is an educational backend. Request validation, missing-header handling, response-field filtering, rate limiting and production security review still need attention. No automated test script is configured. The repository currently tracks `node_modules/`; installing from `package.json` is the reproducible entry point for dependency setup.
