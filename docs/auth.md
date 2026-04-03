# Authentication

All authentication is handled exclusively by **Clerk**. Do not implement, integrate, or suggest any other auth method (next-auth, custom JWTs, sessions, etc.).

## Setup

Required environment variables in `.env.local`:

```
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=
```

Wrap the app in `<ClerkProvider>` in `app/layout.tsx`.

Proxy **must** live at `proxy.ts` in the project root (not `middleware.ts`). In Next.js 16, Middleware was renamed to Proxy.

## Protecting Routes

Use Clerk middleware to protect routes:
- `/dashbard` - **MUST** require authentication 
- Al routes under `/dashbard/*` shuld inherit this protection
- Use Clerk middleware or auth checks to enforce protection 

```ts
// proxy.ts
import { clerkMiddleware, createRouteMatcher } from "@clerk/nextjs/server";

const isProtectedRoute = createRouteMatcher(["/dashboard(.*)"]);

export default clerkMiddleware(async (auth, req) => {
  if (isProtectedRoute(req)) {
    await auth.protect();
  }
});

export const config = {
  matcher: ["/((?!_next|.*\\..*).*)"],
};
```

## Route Behavior

| Route | Behavior |
|---|---|
| `/dashboard` | Protected — redirect to sign-in if unauthenticated |
| `/` (homepage) | If user is authenticated, redirect to `/dashboard` |

- **Unauthenticated users accessing `/dashbard`:** - Redirect to homepage `/` or show Clerk sing-in modal
- **Authenticated users accessing homepage `/`:** - Redirect to `/dashboard`

Implement the homepage redirect in the page component using `auth()`:

```ts
// app/page.tsx (Server Component)
import { auth } from "@clerk/nextjs/server";
import { redirect } from "next/navigation";

export default async function HomePage() {
  const { userId } = await auth();
  if (userId) redirect("/dashboard");
  // render landing page...
}
```

## Sign In / Sign Up

Always use Clerk's **modal** mode — never navigate to a dedicated sign-in/sign-up page.

```tsx
import { SignInButton, SignUpButton } from "@clerk/nextjs";

<SignInButton mode="modal">
  <Button>Sign in</Button>
</SignInButton>

<SignUpButton mode="modal">
  <Button>Sign up</Button>
</SignUpButton>
```

Do not use `<SignIn />` or `<SignUp />` as full-page components. Do not create `/sign-in` or `/sign-up` routes.

## Getting the Current User (Server)

```ts
import { auth } from "@clerk/nextjs/server";

const { userId } = await auth();
if (!userId) {
  redirect("/");
}

```

Always call `auth()` before any database operation and reject if `userId` is `null`.

## Getting the Current User (Client)

```ts
"use client";
import { useAuth, useUser } from "@clerk/nextjs";

const { userId } = useAuth();
const { user } = useUser();
```

## Rules

- **Never** use any auth library other than Clerk.
- **Never** create custom login forms or session handling.
- Sign in/sign up interactions must always open as a **modal**.
- Every Server Action and Route Handler must verify `userId` from `auth()` before touching the database.
