# secure-auth-api

An Express + Prisma + PostgreSQL API focused on authentication and API security: JWT access
and refresh tokens, account lockout, hashed API keys with monthly quotas, Google OAuth,
HTML sanitization and validated file uploads. Integration tests run in GitHub
Actions against a real PostgreSQL service container.

## Security features

| Area | Implementation |
| --- | --- |
| Passwords | bcrypt hashing, strength check with zxcvbn |
| Tokens | 15-minute JWT access token, 7-day refresh token signed with HS512 and stored only as a hash; logout and logout from all devices |
| Brute force | Account locks for 15 minutes after 5 failed logins |
| API keys | Generated once and shown only at creation, stored as prefix + hash, per-key plan and monthly quota, revocable |
| Input | Post content cleaned with DOMPurify (small tag allow-list), strict string validation, parameterized queries through Prisma |
| Uploads | Authenticated only, MIME type and extension allow-list, size limit, SVG rejected |
| Headers | helmet with a strict Content-Security-Policy, HSTS, `X-Frame-Options: DENY`, CORS allow-list |
| OAuth | Google sign-in (`/api/auth/oauth/google`) |

`/api/vulnerable/*` contains **deliberately insecure** versions of a few endpoints (raw SQL
concatenation, mass assignment) used to demonstrate the attacks the secure routes prevent.
Do not deploy them.

## API

| Prefix | Purpose |
| --- | --- |
| `/api/auth` | `register`, `login`, `logout`, `logout-all`, Google OAuth |
| `/api/users` | User CRUD and safe parameterized search |
| `/api/posts` | Posts with authorship |
| `/api/uploads/avatar` | Avatar upload |
| `/api/api-keys` | Create, list and revoke API keys (requires JWT) |
| `/api/v1/weather`, `/api/v1/stocks` | Sample data endpoints protected by an API key (`X-API-Key`) |

## Run

```bash
npm install
cat > .env <<'EOF'
DATABASE_URL=postgresql://<user>:<password>@localhost:5432/secure_auth
JWT_SECRET=<long random string>
EOF
npx prisma migrate deploy
npm run dev        # http://localhost:3000
```

## Tests

```bash
npm test           # Jest: unit tests for crypto and passwords, integration tests for lockout and the API key flow
```

CI ([`.github/workflows/ci.yml`](.github/workflows/ci.yml)) starts PostgreSQL 15 as a service,
applies the Prisma migrations and runs the full test suite on pushes to `main` and `develop` and on pull requests to `main`.

## Stack

Node.js 20, Express 5, Prisma 6, PostgreSQL, JWT, bcrypt, zxcvbn, helmet, DOMPurify, multer,
Jest, GitHub Actions.
