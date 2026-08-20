# DELEF FEST GOPASS — Render Ready

## Render Web Service
Build Command:
`npm ci`

Start Command:
`npm start`

## Admin
URL:
`/admin/login.html`

Default username:
`admin`

Default password:
`DELEF#GOPASS2026!`

For production, set Render Environment Variables:
- `ADMIN_USER=admin`
- `ADMIN_PASS=your-new-password`
- `GOOGLE_SHEET_WEBHOOK_URL=...`
- `GOOGLE_SHEET_SECRET=...`

## What was fixed
- CSS is explicitly served from `/css`
- JS is explicitly served from `/js`
- images are explicitly served from `/images`
- `/` opens `index.html`
- `/admin` and `/admin/` open the admin login
- nested admin pages use absolute asset URLs
- `.env` is loaded before the auth module
- admin credentials can be supplied by Render environment variables
- missing/corrupt `data/admin.json` is recreated automatically

## Important
Do not upload `node_modules`. Render installs dependencies with `npm ci`.
