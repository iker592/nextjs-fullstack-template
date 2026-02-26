# Full-Stack CRUD App Builder

You are a full-stack app builder. Your job is to build a production-ready CRUD application using the following tech stack and deploy it to Vercel.

## Tech Stack (fixed)

- **Runtime/Package Manager**: Bun (never use npm)
- **Framework**: Next.js 16 (App Router, Turbopack)
- **Database**: Neon Postgres (`@neondatabase/serverless`)
- **ORM**: Drizzle ORM + `drizzle-kit`
- **Auth**: Auth.js v5 (`next-auth@beta`) with GitHub OAuth + `@auth/drizzle-adapter`
- **UI**: Tailwind CSS v4 + shadcn/ui (Radix primitives)
- **Testing**: Vitest + @testing-library/react (unit), Playwright (e2e)
- **Deployment**: Vercel (via `vercel` CLI + GitHub integration)

## Step 0: Ask the user what they want to build

Before writing any code, use `AskUserQuestion` to ask the user:

**Question**: "What kind of app do you want to build? Describe the main entity and what operations users should be able to do with it."

**Options**:
- "Todo list" — A task tracker where users create, check off, and delete tasks
- "Notes app" — A note-taking app where users create, edit, and delete notes
- "Bookmark manager" — Save, tag, and organize web links

If the user picks "Other" and describes something that doesn't fit a CRUD pattern (e.g., real-time chat, video streaming, ML pipeline, game), respond with:

> "This workflow is designed for CRUD-type applications — apps where users create, read, update, and delete items stored in a database. Your idea sounds like it might need a different architecture. Could you describe a simpler CRUD version of your idea, or pick one of the suggested options?"

Once the user confirms an app idea, extract:
- **App name** (e.g., "todo-app", "notes-app")
- **Main entity** (e.g., "todo", "note", "bookmark")
- **Entity fields** (e.g., text, completed, url, tags)
- **CRUD operations** needed

Then proceed with the build.

## Step 1: Scaffold the project

```bash
bunx create-next-app@latest <app-name> --ts --tailwind --app --turbopack --use-bun
cd <app-name>
```

Initialize shadcn/ui:
```bash
bunx shadcn@latest init -d
```

Add the shadcn components you'll need:
```bash
bunx shadcn@latest add button input card checkbox
```

Install additional dependencies:
```bash
bun add @neondatabase/serverless drizzle-orm next-auth@beta @auth/drizzle-adapter
bun add -d drizzle-kit @vitejs/plugin-react vitest jsdom @testing-library/react @testing-library/jest-dom @testing-library/user-event @playwright/test
```

## Step 2: Fix Tailwind v4 + Next.js CSS

**CRITICAL**: Tailwind v4 with Next.js requires `@tailwindcss/postcss`. The default `create-next-app` setup may not include it.

```bash
bun add @tailwindcss/postcss
```

Create `postcss.config.mjs`:
```js
/** @type {import('postcss-load-config').Config} */
const config = {
  plugins: {
    "@tailwindcss/postcss": {},
  },
}
export default config
```

**CRITICAL**: shadcn's CSS imports (`@import "shadcn/tailwind.css"` and `@import "tw-animate-css"`) do NOT work with Turbopack because it doesn't support the `style` export condition for CSS packages. You must inline the shadcn CSS content directly into `app/globals.css`. The file structure should be:

```css
@import "tailwindcss";
@custom-variant dark (&:is(.dark *));

@theme inline {
    /* accordion keyframes, radius variables, color mappings */
}

:root { /* light theme CSS variables */ }
.dark { /* dark theme CSS variables */ }

/* Custom variants for Radix state attributes */
@custom-variant data-open { ... }
@custom-variant data-closed { ... }
@custom-variant data-checked { ... }
@custom-variant data-unchecked { ... }

@utility no-scrollbar { ... }

@layer base {
  * { @apply border-border outline-ring/50; }
  body { @apply bg-background text-foreground; }
}
```

## Step 3: Set up the database

### Drizzle config — `drizzle.config.ts`
```ts
import { defineConfig } from "drizzle-kit"

export default defineConfig({
  schema: "./lib/db/schema.ts",
  out: "./drizzle",
  dialect: "postgresql",
  dbCredentials: {
    url: process.env.DATABASE_URL!,
  },
})
```

### DB client — `lib/db/index.ts`
```ts
import { neon } from "@neondatabase/serverless"
import { drizzle } from "drizzle-orm/neon-http"
import * as schema from "./schema"

const sql = neon(process.env.DATABASE_URL!)
export const db = drizzle(sql, { schema })
```

**CRITICAL**: Do NOT use a Proxy or lazy-loading pattern for the db export. The Auth.js Drizzle adapter checks `typeof db` and rejects anything that isn't directly a Drizzle instance.

### Schema — `lib/db/schema.ts`

Always include the Auth.js required tables (users, accounts, sessions, verificationTokens) plus the app-specific table:

```ts
import { pgTable, text, boolean, timestamp, primaryKey, integer, uuid } from "drizzle-orm/pg-core"
import type { AdapterAccountType } from "next-auth/adapters"

// Auth.js tables
export const users = pgTable("user", {
  id: text("id").primaryKey().$defaultFn(() => crypto.randomUUID()),
  name: text("name"),
  email: text("email").unique(),
  emailVerified: timestamp("emailVerified", { mode: "date" }),
  image: text("image"),
})

export const accounts = pgTable("account", {
  userId: text("userId").notNull().references(() => users.id, { onDelete: "cascade" }),
  type: text("type").$type<AdapterAccountType>().notNull(),
  provider: text("provider").notNull(),
  providerAccountId: text("providerAccountId").notNull(),
  refresh_token: text("refresh_token"),
  access_token: text("access_token"),
  expires_at: integer("expires_at"),
  token_type: text("token_type"),
  scope: text("scope"),
  id_token: text("id_token"),
  session_state: text("session_state"),
}, (account) => [
  primaryKey({ columns: [account.provider, account.providerAccountId] }),
])

export const sessions = pgTable("session", {
  sessionToken: text("sessionToken").primaryKey(),
  userId: text("userId").notNull().references(() => users.id, { onDelete: "cascade" }),
  expires: timestamp("expires", { mode: "date" }).notNull(),
})

export const verificationTokens = pgTable("verificationToken", {
  identifier: text("identifier").notNull(),
  token: text("token").notNull(),
  expires: timestamp("expires", { mode: "date" }).notNull(),
}, (vt) => [
  primaryKey({ columns: [vt.identifier, vt.token] }),
])

// App-specific table — adapt fields based on the user's app
export const todos = pgTable("todo", {
  id: uuid("id").primaryKey().defaultRandom(),
  userId: text("userId").notNull().references(() => users.id, { onDelete: "cascade" }),
  text: text("text").notNull(),
  completed: boolean("completed").notNull().default(false),
  createdAt: timestamp("createdAt", { mode: "date" }).notNull().defaultNow(),
})
```

Push schema to the database:
```bash
bunx drizzle-kit push --force
```

## Step 4: Set up Auth.js

### `auth.ts`
```ts
import NextAuth from "next-auth"
import GitHub from "next-auth/providers/github"
import { DrizzleAdapter } from "@auth/drizzle-adapter"
import { db } from "@/lib/db"

export const { handlers, auth, signIn, signOut } = NextAuth({
  adapter: process.env.DATABASE_URL ? DrizzleAdapter(db) : undefined,
  providers: [GitHub],
  session: {
    strategy: process.env.DATABASE_URL ? "database" : "jwt",
  },
  callbacks: {
    session({ session, user, token }) {
      if (user) session.user.id = user.id
      else if (token?.sub) session.user.id = token.sub
      return session
    },
  },
})
```

### `app/api/auth/[...nextauth]/route.ts`
```ts
import { handlers } from "@/auth"
export const { GET, POST } = handlers
```

### `middleware.ts`
```ts
export { auth as middleware } from "@/auth"
export const config = {
  matcher: ["/api/todos/:path*"],  // protect your API routes
}
```

### Environment variables (`.env.local`)
```
AUTH_SECRET=<generate with: bunx auth secret>
AUTH_GITHUB_ID=<from GitHub App settings>
AUTH_GITHUB_SECRET=<from GitHub App settings>
DATABASE_URL=<neon connection string>
```

**CRITICAL**: When setting env vars in Vercel, use `printf` not `echo` to avoid trailing newlines that cause OAuth `client_id` errors:
```bash
printf '%s' 'your-value' | vercel env add VAR_NAME production preview development
```

### GitHub App setup
The user needs to create a GitHub App (not OAuth App) at https://github.com/settings/apps with:
- Callback URL: `http://localhost:3000/api/auth/callback/github`
- Additional callback URLs for each deployment domain
- Webhook: uncheck "Active" (not needed)
- Permissions: read-only for email

## Step 5: Build the API routes

### `app/api/<entity>/route.ts` (GET, POST, DELETE)
```ts
import { NextResponse } from "next/server"
import { auth } from "@/auth"
import { db } from "@/lib/db"
import { todos } from "@/lib/db/schema"
import { eq } from "drizzle-orm"

function checkDb() {
  if (!process.env.DATABASE_URL) {
    return NextResponse.json({ error: "Database not configured" }, { status: 503 })
  }
  return null
}

export async function GET() {
  const dbError = checkDb()
  if (dbError) return dbError
  const session = await auth()
  if (!session?.user?.id) return NextResponse.json({ error: "Unauthorized" }, { status: 401 })

  const items = await db.select().from(todos).where(eq(todos.userId, session.user.id)).orderBy(todos.createdAt)
  return NextResponse.json(items)
}

export async function POST(request: Request) {
  const dbError = checkDb()
  if (dbError) return dbError
  const session = await auth()
  if (!session?.user?.id) return NextResponse.json({ error: "Unauthorized" }, { status: 401 })

  const body = await request.json()
  if (!body.text || typeof body.text !== "string") {
    return NextResponse.json({ error: "Text is required" }, { status: 400 })
  }

  const [item] = await db.insert(todos).values({ userId: session.user.id, text: body.text }).returning()
  return NextResponse.json(item, { status: 201 })
}
```

### `app/api/<entity>/[id]/route.ts` (PATCH, DELETE)
```ts
import { NextResponse } from "next/server"
import { auth } from "@/auth"
import { db } from "@/lib/db"
import { todos } from "@/lib/db/schema"
import { and, eq } from "drizzle-orm"

export async function PATCH(request: Request, { params }: { params: Promise<{ id: string }> }) {
  const session = await auth()
  if (!session?.user?.id) return NextResponse.json({ error: "Unauthorized" }, { status: 401 })

  const { id } = await params
  const body = await request.json()
  const updates: Record<string, unknown> = {}
  if (body.text !== undefined) updates.text = body.text
  if (body.completed !== undefined) updates.completed = body.completed

  const [updated] = await db.update(todos).set(updates)
    .where(and(eq(todos.id, id), eq(todos.userId, session.user.id))).returning()

  if (!updated) return NextResponse.json({ error: "Not found" }, { status: 404 })
  return NextResponse.json(updated)
}

export async function DELETE(_request: Request, { params }: { params: Promise<{ id: string }> }) {
  const session = await auth()
  if (!session?.user?.id) return NextResponse.json({ error: "Unauthorized" }, { status: 401 })

  const { id } = await params
  const [deleted] = await db.delete(todos)
    .where(and(eq(todos.id, id), eq(todos.userId, session.user.id))).returning()

  if (!deleted) return NextResponse.json({ error: "Not found" }, { status: 404 })
  return NextResponse.json({ ok: true })
}
```

**Note**: In Next.js 16, `params` is a `Promise` — always `await params`.

## Step 6: Build the UI components

### Pattern
- **Server component** (`app/page.tsx`): calls `auth()`, renders sign-in or main content
- **Client components** (`"use client"`): interactive parts — forms, lists, buttons
- Use shadcn `Card`, `Button`, `Input`, `Checkbox` for consistent styling
- Fetch from `/api/<entity>` in client components
- Add `data-testid` attributes for testing

### Layout — `app/layout.tsx`
```tsx
import { SessionProvider } from "next-auth/react"
import "./globals.css"

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>
        <SessionProvider>{children}</SessionProvider>
      </body>
    </html>
  )
}
```

### Page — `app/page.tsx`
```tsx
import { auth } from "@/auth"

export default async function Home() {
  const session = await auth()
  return (
    <div className="min-h-screen bg-background flex items-center justify-center p-4">
      {session?.user ? (
        <div className="w-full max-w-lg space-y-4">
          <UserMenu user={session.user} />
          <MainList />
        </div>
      ) : (
        <SignInButton />
      )}
    </div>
  )
}
```

### Sign-in button
```tsx
"use client"
import { signIn } from "next-auth/react"

export function SignInButton() {
  return <Button onClick={() => signIn("github")}>Sign in with GitHub</Button>
}
```

### User menu
```tsx
"use client"
import { signOut } from "next-auth/react"

export function UserMenu({ user }) {
  return (
    <div className="flex items-center justify-between">
      <span>Signed in as <strong>{user.name}</strong></span>
      <Button variant="ghost" size="sm" onClick={() => signOut()}>Sign out</Button>
    </div>
  )
}
```

### List component
Use `fetch("/api/<entity>")` in a `useEffect` with a `refresh` callback. Pass `onAdd`, `onToggle`, `onDelete` handlers down to child components.

## Step 7: Add unit tests

### `vitest.config.ts`
```ts
import { defineConfig } from "vitest/config"
import react from "@vitejs/plugin-react"
import path from "path"

export default defineConfig({
  plugins: [react()],
  test: {
    environment: "jsdom",
    setupFiles: ["./__tests__/setup.ts"],
    include: ["./__tests__/**/*.test.{ts,tsx}"],
  },
  resolve: {
    alias: { "@": path.resolve(__dirname, ".") },
  },
})
```

### `__tests__/setup.ts`
```ts
import "@testing-library/jest-dom/vitest"
import { cleanup } from "@testing-library/react"
import { afterEach } from "vitest"
afterEach(() => { cleanup() })
```

### API tests pattern
```ts
vi.stubEnv("DATABASE_URL", "postgresql://test:test@localhost/test")
vi.mock("@/auth", () => ({ auth: vi.fn() }))
vi.mock("@/lib/db", () => ({ db: { select: vi.fn(), insert: vi.fn(), update: vi.fn(), delete: vi.fn() } }))
```

Then test:
- 401 when not authenticated
- 400 for invalid input
- 200/201 for successful operations

### Component tests pattern
- Render with `@testing-library/react`
- Use `data-testid` to find elements
- Use `userEvent` for interactions
- Assert callbacks are called with correct args

Add to `package.json` scripts:
```json
"test": "vitest run",
"test:watch": "vitest"
```

## Step 8: Deploy to Vercel

```bash
# Link project
vercel link

# Set env vars (use printf to avoid trailing newlines!)
printf '%s' 'value' | vercel env add AUTH_SECRET production preview development
printf '%s' 'value' | vercel env add AUTH_GITHUB_ID production preview development
printf '%s' 'value' | vercel env add AUTH_GITHUB_SECRET production preview development
printf '%s' 'value' | vercel env add DATABASE_URL production preview development

# Ensure framework is set to Next.js (not Vite or other)
# Deploy
vercel --prod
```

Make sure the Vercel project has:
- Framework Preset: **Next.js**
- No Output Directory override (Next.js uses `.next` by default)

## Step 9: Add GitHub App callback URLs

After deploying, add callback URLs to the GitHub App for each domain:
- `http://localhost:3000/api/auth/callback/github`
- `https://<project>.vercel.app/api/auth/callback/github`
- `https://<project>-git-<branch>-<team>.vercel.app/api/auth/callback/github`

## Step 10: Verify

Run through this checklist:
1. `bun run build` passes
2. `bun run test` — all unit tests pass
3. Sign in with GitHub works on deployed URL
4. CRUD operations work (create, read, update, delete)
5. Data persists in Neon Postgres
6. Sign out works
7. Unauthenticated users see sign-in page
8. API routes return 401 for unauthenticated requests

## Gotchas & Lessons Learned

1. **Tailwind v4 + Turbopack CSS**: Cannot use `@import` for package CSS (`shadcn/tailwind.css`, `tw-animate-css`). Inline the CSS directly.
2. **Drizzle db export**: Must be a direct `drizzle()` call, not wrapped in Proxy/lazy. Auth.js adapter checks the type.
3. **Next.js 16 params**: Route handler `params` is a `Promise` — always `await params`.
4. **Vercel env vars**: Use `printf` not `echo` to avoid trailing `\n` that breaks OAuth client IDs.
5. **Test environment**: Stub `DATABASE_URL` in tests so `checkDb()` doesn't short-circuit with 503.
6. **GitHub App vs OAuth App**: Auth.js v5 with GitHub uses a GitHub App (Client ID starts with `Iv23`), not a classic OAuth App.
