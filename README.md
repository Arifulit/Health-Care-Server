# PH HealthCare Server

A scalable backend API for a healthcare management platform built with Express, TypeScript, Prisma, and PostgreSQL.

This service provides authentication, role-based modules (admin, doctor, patient), appointment and payment workflows, prescription and review management, and supporting utilities like rate limiting, centralized error handling, and scheduled cleanup jobs.

## Highlights

- Modular Express architecture with versioned API routing (`/api/v1`)
- Authentication and authorization-ready backend flow
- Stripe payment integration (including webhook handling)
- Prisma ORM with PostgreSQL
- Centralized global error handling
- API rate limiting middleware
- Cron-based unpaid appointment cleanup
- File upload support (Cloudinary-ready)

## Tech Stack

- Runtime: Node.js
- Language: TypeScript
- Framework: Express 5
- ORM: Prisma 7
- Database: PostgreSQL
- Validation: Zod
- Payments: Stripe
- Auth: JSON Web Token (JWT)

## API Base Paths

- Root: `/`
- Versioned API: `/api/v1`
- Stripe Webhook: `/webhook`

## Available API Modules

The following modules are mounted under `/api/v1`:

- `/user`
- `/admin`
- `/auth`
- `/specialties`
- `/doctor`
- `/patient`
- `/schedule`
- `/doctor-schedule`
- `/appointment`
- `/payment`
- `/prescription`
- `/review`
- `/meta`

## Project Structure

```text
src/
  app/
    errors/
    interfaces/
    middlewares/
    modules/
      admin/
      appointment/
      auth/
      doctor/
      doctorSchedule/
      meta/
      patient/
      payment/
      prescription/
      review/
      schedule/
      specialties/
      user/
    routes/
  config/
  helpers/
  shared/
prisma/
  schema/
```

## Prerequisites

- Node.js 20+ (LTS recommended)
- pnpm 9+ (or npm/yarn, but pnpm is preferred in this repository)
- PostgreSQL database
- Stripe CLI (optional, for local webhook testing)

## Getting Started

1. Install dependencies:

```bash
pnpm install
```

2. Create a `.env` file in the project root.

3. Add environment variables (example below).

4. Generate Prisma client:

```bash
pnpm db:generate
```

5. Apply database schema:

```bash
pnpm db:push
```

6. Start development server:

```bash
pnpm dev
```

Server starts at: `http://localhost:<PORT>`

## Environment Variables

Set the following keys in `.env`:

```env
NODE_ENV=development
PORT=5000

DATABASE_URL=postgresql://USER:PASSWORD@HOST:5432/DB_NAME

JWT_SECRET=your_jwt_secret
EXPIRES_IN=1d
REFRESH_TOKEN_SECRET=your_refresh_secret
REFRESH_TOKEN_EXPIRES_IN=365d
RESET_PASS_TOKEN=your_reset_password_token_secret
RESET_PASS_TOKEN_EXPIRES_IN=10m
RESET_PASS_LINK=http://localhost:3000/reset-password

SALT_ROUND=10

EMAIL=your_email@example.com
APP_PASS=your_email_app_password

CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret

STRIPE_SECRET_KEY=sk_test_xxx
STRIPE_WEBHOOK_SECRET=whsec_xxx
FRONTEND_URL=http://localhost:3000

OPENROUTER_API_KEY=your_openrouter_key
```

## Database & Prisma Commands

```bash
pnpm db:generate   # Generate Prisma client
pnpm db:migrate    # Prisma migrate workflow
pnpm db:push       # Push schema directly
pnpm db:pull       # Pull schema from DB
pnpm db:studio     # Open Prisma Studio
```

## Available Scripts

```bash
pnpm dev            # Run development server with ts-node-dev
pnpm stripe:webhook # Forward Stripe events to local /webhook endpoint
```

## Stripe Webhook (Local)

Run in a separate terminal:

```bash
pnpm stripe:webhook
```

By default, Stripe events are forwarded to:

`http://localhost:5000/webhook`

## Operational Notes

- Unpaid appointment cleanup runs every 5 minutes via cron job.
- A default super admin seed routine runs at server bootstrap.
- Global error handling and 404 fallback are enabled.

## Postman Collections

Collections included in this repository:

- `PH-HealthCare-API.postman_collection.json`
- `Resources/HealthCare.postman_collection.json`

## Deployment Notes

- Ensure production-grade values for all secrets in `.env`.
- Set correct CORS origins for your frontend domains.
- Configure webhook signing secret correctly in production.
- Run schema migration strategy appropriate to your release process.

## License

MIT
