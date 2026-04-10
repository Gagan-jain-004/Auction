# Startup Auction

A Next.js app for running a startup auction event with:

- Team registration and login
- Payment status flow
- Admin startup management
- Live auction control (start, bid +/- 5, sell, stop)
- Public battleground live board
- Email notifications (registration + payment receipt)

## Tech Stack

- Next.js (App Router)
- React
- Prisma
- PostgreSQL
- Nodemailer
- Razorpay checkout (frontend)

## Prerequisites

- Node.js 20+
- PostgreSQL database

## Environment Variables

Create a `.env` file in the project root.

```bash
# Database
DATABASE_URL="postgresql://user:password@localhost:5432/startup_auction"

# Session/auth (minimum 16 characters)
SESSION_SECRET="replace-with-a-long-random-secret"

# Admin credentials
ADMIN_USER_ID="admin"
ADMIN_PASSWORD="admin-password"

# Razorpay (client-side)
NEXT_PUBLIC_RAZORPAY_KEY_ID="rzp_test_xxxxx"

# SMTP mail
SMTP_HOST="smtp.example.com"
SMTP_PORT="587"
SMTP_SECURE="false"
SMTP_USER="smtp-user"
SMTP_PASS="smtp-password"
MAIL_FROM="no-reply@example.com"
```

## Setup

```bash
npm install
```

Generate Prisma client:

```bash
npx prisma generate
```

Apply migrations (if you maintain migrations locally):

```bash
npx prisma migrate dev
```

Start development server:

```bash
npm run dev
```

App runs at `http://localhost:3000`.

## Available Scripts

- `npm run dev` - start dev server
- `npm run build` - generate Prisma client and build Next.js app
- `npm run start` - start production server
- `npm run lint` - run ESLint

## Main App Routes

- `/` - home/register + team login entry
- `/register` - team registration
- `/payment?teamId=...` - payment screen
- `/success` - post-payment success page
- `/team/dashboard?teamId=...` - team dashboard (session protected)
- `/team/details?teamId=...` - team portfolio/details
- `/battleground` - public live auction board
- `/admin/login` - admin login
- `/admin/dashboard` - admin startup manager
- `/admin/manageAuction` - admin live auction control panel

## API Routes

### Admin APIs

- `POST /api/admin/login` - admin sign-in and cookie set
- `POST /api/admin/logout` - admin sign-out and cookie clear
- `GET /api/admin/startups` - list startups (admin only)
- `POST /api/admin/startups` - create startup (admin only)
- `GET /api/admin/manage-auction` - get auction state (admin only)
- `POST /api/admin/manage-auction` - start a startup auction (`startupId`)
- `PATCH /api/admin/manage-auction` - update live auction

  - `action: "bid"` with `direction: "plus" | "minus"` and `teamId`
  - `action: "sell"` to finalize sale

- `DELETE /api/admin/manage-auction` - stop live auction and reset state
- `POST /api/admin/wallet-credits` - add credits to all teams
- `DELETE /api/admin/wallet-credits` - reset all teams wallet to 0

### Team APIs

- `POST /api/teams/registration` - register a team and set session cookie
- `GET /api/teams/registration` - list teams
- `POST /api/teams/loginTeam` - team login and session cookie set
- `GET /api/teams/getTeamById/:id` - dashboard data (owner only)
- `GET /api/teams/details/:id` - team + sold startups (owner only)
- `PATCH /api/teams/markPaid/:id` - mark payment complete (owner only)

### Public APIs

- `GET /api/battleground` - live auction state, teams, sold startups
- `POST /api/send-mail` - generic send mail endpoint
- `GET /api/test-email?email=...&type=registration|payment` - send test template email

## Auth Notes

- Team session cookie: `startup_auction_session`
- Admin session cookie: `startup_auction_admin_session`
- Both depend on `SESSION_SECRET` and are `httpOnly`

## Email Notes

- Registration API attempts to send confirmation email after team creation.
- Payment completion API attempts to send receipt email.
- Email failures are logged and do not block successful registration/payment updates.

## Project Structure (High Level)

```text
src/
  app/
    admin/            # admin pages
    api/              # route handlers
    battleground/     # public live board
    payment/          # razorpay flow
    register/         # registration page
    team/             # team dashboard/details
  components/         # UI components
  lib/                # auth, prisma, mail utilities
  generated/prisma/   # generated prisma client
prisma/
  schema.prisma
```

## Quick API Example

```bash
curl -X POST http://localhost:3000/api/send-mail \
  -H "Content-Type: application/json" \
  -d "{\"to\":\"recipient@example.com\",\"subject\":\"Test\",\"text\":\"Hello from startup auction\"}"
```
