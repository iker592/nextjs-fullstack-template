# Next.js Fullstack Template

A production-ready starter for CRUD apps with authentication, database, and deployment — all wired up.

## Tech Stack

- **Framework**: Next.js 16 (App Router, Turbopack)
- **Database**: Neon Postgres (`@neondatabase/serverless`)
- **ORM**: Drizzle ORM + `drizzle-kit`
- **Auth**: Auth.js v5 (`next-auth@beta`) with GitHub OAuth
- **UI**: Tailwind CSS v4 + shadcn/ui
- **Testing**: Vitest + Testing Library (unit), Playwright (e2e)
- **Runtime**: Bun

## Prerequisites

- [Bun](https://bun.sh) installed
- A [Neon](https://neon.tech) Postgres database
- A [GitHub App](https://github.com/settings/apps) for OAuth
- A [Vercel](https://vercel.com) account (for deployment)

## Local Development

1. **Clone and install**

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
bun install
```

2. **Set up environment variables**

```bash
cp .env.example .env.local
```

Fill in `.env.local`:

| Variable | Where to get it |
|---|---|
| `AUTH_SECRET` | Run `bunx auth secret` to generate one |
| `AUTH_GITHUB_ID` | GitHub App > Client ID |
| `AUTH_GITHUB_SECRET` | GitHub App > Generate a new client secret |
| `DATABASE_URL` | Neon dashboard > Connection string |

3. **Set up the GitHub App**

Create a GitHub App at [github.com/settings/apps](https://github.com/settings/apps):
- **Callback URL**: `http://localhost:3000/api/auth/callback/github`
- **Webhook**: Uncheck "Active" (not needed)
- **Permissions**: Read-only access to email addresses

4. **Push the database schema**

```bash
bunx drizzle-kit push
```

5. **Start the dev server**

```bash
bun run dev
```

Open [http://localhost:3000](http://localhost:3000) — sign in with GitHub and start using the app.

## Running Tests

```bash
# Unit tests
bun run test

# Unit tests in watch mode
bun run test:watch

# E2E tests (requires the dev server running)
bun run test:e2e
```

## Deploy to Vercel

1. **Link your Vercel project**

```bash
vercel link
```

2. **Set environment variables**

Use `printf` (not `echo`) to avoid trailing newlines that break OAuth:

```bash
printf '%s' 'your-auth-secret' | vercel env add AUTH_SECRET production preview development
printf '%s' 'your-github-client-id' | vercel env add AUTH_GITHUB_ID production preview development
printf '%s' 'your-github-client-secret' | vercel env add AUTH_GITHUB_SECRET production preview development
printf '%s' 'your-neon-connection-string' | vercel env add DATABASE_URL production preview development
```

3. **Deploy**

```bash
vercel --prod
```

4. **Add callback URLs to your GitHub App**

After deploying, add these callback URLs to your GitHub App settings:
- `https://<your-project>.vercel.app/api/auth/callback/github`
- Any preview deployment URLs as needed

## Build Your Own App with Claude

1. Create a **new repository** from this template (click "Use this template" on GitHub)
2. Clone your new repo and open it with [Claude Code](https://claude.ai/claude-code)
3. Give Claude the **`FULLSTACK_APP_PROMPT.md`** file — it contains a complete guide for Claude to work with you on building and deploying your own CRUD app
4. Claude will ask you what kind of app you want to build, then scaffold, implement, test, and deploy it using this stack

## Project Structure

```
├── app/
│   ├── layout.tsx                       # Root layout + SessionProvider
│   ├── page.tsx                         # Main page (auth-gated)
│   ├── globals.css                      # Tailwind v4 + shadcn theme
│   └── api/
│       ├── auth/[...nextauth]/route.ts  # Auth.js route handlers
│       └── todos/
│           ├── route.ts                 # GET, POST, DELETE
│           └── [id]/route.ts            # PATCH, DELETE by ID
├── components/
│   ├── ui/                              # shadcn components (Button, Card, etc.)
│   ├── add-todo.tsx                     # Add item form
│   ├── todo-item.tsx                    # Single item with checkbox + delete
│   ├── todo-list.tsx                    # List with fetch + CRUD handlers
│   ├── sign-in-button.tsx               # GitHub sign-in
│   └── user-menu.tsx                    # User name + sign-out
├── lib/
│   ├── utils.ts                         # cn() helper for Tailwind
│   └── db/
│       ├── index.ts                     # Drizzle client (Neon)
│       └── schema.ts                    # Auth.js tables + app tables
├── __tests__/                           # Vitest unit tests
├── tests/                               # Playwright e2e tests
├── auth.ts                              # Auth.js config
├── middleware.ts                        # Protect API routes
├── drizzle.config.ts                    # Drizzle Kit config
├── vitest.config.ts                     # Vitest config
├── playwright.config.ts                 # Playwright config
├── FULLSTACK_APP_PROMPT.md              # Prompt for Claude to build your app
└── .env.example                         # Required environment variables
```

## Scripts

| Command | Description |
|---|---|
| `bun run dev` | Start dev server (Turbopack) |
| `bun run build` | Production build |
| `bun run start` | Start production server |
| `bun run test` | Run unit tests |
| `bun run test:watch` | Run unit tests in watch mode |
| `bun run test:e2e` | Run Playwright e2e tests |
| `bun run db:push` | Push schema to database |
| `bun run db:studio` | Open Drizzle Studio |
