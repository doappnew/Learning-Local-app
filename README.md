# Learning Local

Learn from people near you, teach what you know, and pay in Pi.
Built for the Pi Next hackathon.

## What it does
- Sign in with Pi (the server verifies the access token with the Pi API; no passwords, no emails).
- Teachers publish lessons, set weekly availability, and get a public profile (photo, bio, skills, city, ratings, lessons taught).
- Learners search by subject and by distance from a city, pick a free slot and pay in Pi. The database itself forbids overlapping bookings for a teacher (exclusion constraint), unpaid holds expire after 15 minutes.
- Booking statuses: pending, paid, confirmed, completed, cancelled, refunded, disputed, plus teacher payout and refund tracking with a timeline both parties can read.
- Cancellation policy: full refund before teacher confirmation or >=24 h before the lesson, 50/50 inside 24 h, full refund if the teacher cancels or stays silent for 24 h. Lessons auto-complete 48 h after the end if nobody objects. Disputes freeze the payout until an admin decides.
- Private meeting details (exact place or link) are visible only to the two parties of a confirmed booking.
- The server decides the price and checks every payment against the booking before approving or completing it.
- Learning history, favorite teachers, community board for requests. English and French. Account deletion anonymises personal identifiers.
- Payouts and refunds are manual (admin queue at `#/admin`) until Pi grants app-to-user payments to the app; the queue records transaction IDs.

## Stack
Node 22, Express, PostgreSQL (Supabase), a dependency-free single page front end in `public/`.

## Run locally
```
npm install
cp .env.example .env   # fill DATABASE_URL and JWT_SECRET, then export the variables
psql "$DATABASE_URL" -f db/schema.sql
npm start
npm test               # 20 API test groups against an in-memory Postgres and a fake Pi API
```

## Deploy (Render)
- Build command: `npm install --omit=dev` · Start command: `npm start`
- Environment: `NODE_VERSION=22`, `DATABASE_URL`, `JWT_SECRET`, `PI_API_KEY`, `PI_VALIDATION_KEY`, `ADMIN_USERNAMES`, `CONTACT_PI_USERNAME`
- `/validation-key.txt` serves `PI_VALIDATION_KEY` for Pi domain verification.

## Security notes
- Prices come from the database, never from the browser.
- Payments are checked for owner, booking, amount and state; completion is idempotent.
- Unfinished Pi payments are recovered at the next sign-in.
- Row Level Security is enabled on every table; only the server connects to the database.
- Independent app, not affiliated with or endorsed by the Pi Core Team.
