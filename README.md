# Acme Dashboard

A responsive finance dashboard for managing invoices and customers. The project is built with the Next.js App Router and reads its dashboard data from PostgreSQL.

![Acme Dashboard preview](./public/hero-desktop.png)

## Highlights

- **At-a-glance reporting:** View invoice and customer totals, paid and pending balances, a revenue chart, and the latest invoices.
- **Invoice management:** Create, edit, and delete invoices, with customer selection and paid or pending status.
- **Search and pagination:** Find invoices by customer, email, amount, date, or status, and browse results across pages. Search customers by name or email.
- **Customer overview:** Review customer contact details and their paid and pending invoice totals.
- **Secure sign-in:** Credentials-based authentication checks passwords against bcrypt hashes stored in the database. Dashboard routes require an authenticated user.
- **Responsive interface:** Tailwind CSS layouts adapt to desktop and mobile screens.
- **Thoughtful loading and error states:** Suspense fallbacks keep dashboard sections responsive while data loads, with a dedicated invoice error boundary.
- **Validated, server-side updates:** Zod validates invoice form submissions; successful changes revalidate the invoice list.

## Technology

- Next.js App Router and React
- TypeScript
- PostgreSQL with the `postgres` client
- NextAuth credentials authentication
- Tailwind CSS
- Zod for form validation
- Heroicons

## Getting started

### Prerequisites

- Node.js compatible with the Next.js version in `package.json`
- pnpm
- A PostgreSQL database with the required schema and initial data (see [Database setup](#database-setup))

### Install and configure

From the repository root, enter the application directory and install its dependencies:

```bash
cd nextjs-dashboard
pnpm install
```

Create a local environment file from the example:

```bash
cp .env.example .env.local
```

Set the database connection values in `.env.local`. The application connects using `POSTGRES_URL`. Set `AUTH_SECRET` to a securely generated random value; for example:

```bash
openssl rand -base64 32
```

Keep `.env.local` private and never commit real credentials.

### Database setup

The application expects a PostgreSQL database containing these tables:

- `users` for sign-in accounts, including bcrypt-hashed passwords
- `customers` for customer names, email addresses, and image URLs
- `invoices` for customer-linked invoice amounts, dates, and statuses
- `revenue` for the monthly revenue chart

Create and populate these tables before signing in. This repository does not currently include a database migration or seed script. The queries in `app/lib/data.ts` and authentication logic in `auth.ts` show the fields the application reads.

### Run locally

Start the development server:

```bash
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000). Sign in with an account that exists in the configured database.

Available scripts:

| Command | Description |
| --- | --- |
| `pnpm dev` | Start the development server with Turbopack |
| `pnpm build` | Create a production build |
| `pnpm start` | Serve the production build |
| `pnpm lint` | Run ESLint |

## Project structure

```text
app/
  dashboard/
    (overview)/       Dashboard overview
    customers/        Customer list
    invoices/         Invoice list and create/edit flows
  lib/
    actions.ts        Invoice mutations and authentication action
    data.ts           PostgreSQL queries
    definitions.ts    Shared data types
  login/              Sign-in page
  ui/                 Dashboard, invoice, customer, and form components
auth.config.ts        Authentication route configuration
auth.ts               Credentials provider and database user lookup
proxy.ts              Protects dashboard routes
public/               Images and customer avatars
```

## Notes

- Invoice amounts are stored in cents and formatted for display.
- Invoice forms validate input on the server before writing to the database.
- Search terms and pagination are represented in the URL, making filtered views shareable.
- The project is a dashboard application starter; configure your own database, accounts, and deployment environment before using it with real data.
