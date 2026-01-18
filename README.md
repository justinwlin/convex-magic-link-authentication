# Convex Magic Link Authentication with Next.js

A comprehensive guide for setting up Convex Auth with magic link (passwordless) authentication in a Next.js App Router application.

## Overview

This guide covers:
- Setting up Convex Auth with Resend for magic link emails
- Configuring Next.js middleware for route protection
- Proper provider setup for server-side authentication
- Common pitfalls and their solutions

## Prerequisites

- Next.js 14+ with App Router
- Convex account and project
- Resend account for sending emails

## Installation

```bash
npm install @convex-dev/auth @auth/core convex
```

## Step-by-Step Setup

### 1. Convex Schema (`convex/schema.ts`)

Add the auth tables to your schema:

```typescript
import { defineSchema, defineTable } from 'convex/server';
import { v } from 'convex/values';
import { authTables } from "@convex-dev/auth/server";

export default defineSchema({
  ...authTables,
  // Your other tables here
});
```

### 2. Convex Auth Configuration (`convex/auth.ts`)

Configure the Resend provider for magic links:

```typescript
import Resend from "@auth/core/providers/resend";
import { convexAuth } from "@convex-dev/auth/server";

export const { auth, signIn, signOut, store, isAuthenticated } = convexAuth({
  providers: [Resend],
});
```

### 3. Auth Config File (`convex/auth.config.ts`)

**CRITICAL**: This file is required for the middleware to verify tokens:

```typescript
export default {
  providers: [
    {
      domain: process.env.CONVEX_SITE_URL,
      applicationID: "convex",
    },
  ],
};
```

### 4. HTTP Routes (`convex/http.ts`)

Add the auth HTTP routes:

```typescript
import { httpRouter } from "convex/server";
import { auth } from "./auth";

const http = httpRouter();

auth.addHttpRoutes(http);

export default http;
```

### 5. Environment Variables

Set these in your Convex dashboard (or via `npx convex env set`):

```bash
# Generate these using the script below
JWT_PRIVATE_KEY="-----BEGIN PRIVATE KEY----- ... -----END PRIVATE KEY-----"
JWKS='{"keys":[{"use":"sig","kty":"RSA","n":"...","e":"AQAB"}]}'

# Resend API key for sending magic link emails
AUTH_RESEND_KEY=re_xxxxx

# Your site URL
SITE_URL=http://localhost:3000
```

#### Generating JWT Keys

Run this Node.js script to generate both `JWT_PRIVATE_KEY` and `JWKS`:

```javascript
import { exportJWK, exportPKCS8, generateKeyPair } from "jose";

const keys = await generateKeyPair("RS256", { extractable: true });
const privateKey = await exportPKCS8(keys.privateKey);
const publicKey = await exportJWK(keys.publicKey);
const jwks = JSON.stringify({ keys: [{ use: "sig", ...publicKey }] });

console.log(`JWT_PRIVATE_KEY="${privateKey.trimEnd().replace(/\n/g, " ")}"`);
console.log(`JWKS=${jwks}`);
```

Or run directly:
```bash
node -e '
import("jose").then(async ({ exportJWK, exportPKCS8, generateKeyPair }) => {
  const keys = await generateKeyPair("RS256", { extractable: true });
  const privateKey = await exportPKCS8(keys.privateKey);
  const publicKey = await exportJWK(keys.publicKey);
  const jwks = JSON.stringify({ keys: [{ use: "sig", ...publicKey }] });
  console.log("JWT_PRIVATE_KEY:");
  console.log(privateKey.trimEnd().replace(/\\n/g, " "));
  console.log("");
  console.log("JWKS:");
  console.log(jwks);
});
'
```

### 6. Next.js Middleware (`src/middleware.ts`)

**IMPORTANT**: If using `src/` directory, the middleware MUST be at `src/middleware.ts`, NOT at the project root.

```typescript
import {
  convexAuthNextjsMiddleware,
  createRouteMatcher,
  nextjsMiddlewareRedirect,
} from "@convex-dev/auth/nextjs/server";

const isProtectedRoute = createRouteMatcher(["/admin(.*)"]);
const isLoginPage = createRouteMatcher(["/admin/login"]);

export default convexAuthNextjsMiddleware(async (request, { convexAuth }) => {
  // Check if this request has an auth code (magic link callback)
  const hasAuthCode = request.nextUrl.searchParams.has("code");

  const isAuth = await convexAuth.isAuthenticated();

  // If on login page and already authenticated, redirect to protected area
  if (isLoginPage(request) && isAuth) {
    return nextjsMiddlewareRedirect(request, "/admin");
  }

  // If on protected route and not authenticated, redirect to login
  // BUT: Don't redirect if there's an auth code - let it be processed first
  if (isProtectedRoute(request) && !isLoginPage(request) && !isAuth && !hasAuthCode) {
    return nextjsMiddlewareRedirect(request, "/admin/login");
  }
});

export const config = {
  matcher: ["/((?!.*\\..*|_next).*)", "/", "/(api|trpc)(.*)"],
};
```

### 7. Client Provider (`src/components/ConvexClientProvider.tsx`)

**Use `ConvexAuthNextjsProvider`** (not `ConvexAuthProvider`):

```typescript
'use client';

import { ConvexAuthNextjsProvider } from '@convex-dev/auth/nextjs';
import { ConvexReactClient } from 'convex/react';
import { ReactNode } from 'react';

const convex = new ConvexReactClient(process.env.NEXT_PUBLIC_CONVEX_URL!);

export function ConvexClientProvider({ children }: { children: ReactNode }) {
  return (
    <ConvexAuthNextjsProvider client={convex}>
      {children}
    </ConvexAuthNextjsProvider>
  );
}
```

### 8. Root Layout (`src/app/layout.tsx`)

Wrap with `ConvexAuthNextjsServerProvider`:

```typescript
import { ConvexAuthNextjsServerProvider } from "@convex-dev/auth/nextjs/server";
import { ConvexClientProvider } from "@/components/ConvexClientProvider";

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <ConvexAuthNextjsServerProvider>
      <html lang="en">
        <body>
          <ConvexClientProvider>
            {children}
          </ConvexClientProvider>
        </body>
      </html>
    </ConvexAuthNextjsServerProvider>
  );
}
```

### 9. Login Page (`src/app/admin/login/page.tsx`)

```typescript
'use client';

import { useAuthActions } from '@convex-dev/auth/react';
import { useState } from 'react';

export default function LoginPage() {
  const { signIn } = useAuthActions();
  const [email, setEmail] = useState('');
  const [sent, setSent] = useState(false);

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();

    // redirectTo determines where the magic link takes the user
    const redirectUrl = `${window.location.origin}/admin`;
    await signIn('resend', { email, redirectTo: redirectUrl });
    setSent(true);
  };

  if (sent) {
    return <div>Check your email for the magic link!</div>;
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="email"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
        placeholder="Enter your email"
        required
      />
      <button type="submit">Send Magic Link</button>
    </form>
  );
}
```

### 10. Sign Out

```typescript
'use client';

import { useAuthActions } from '@convex-dev/auth/react';

export function SignOutButton() {
  const { signOut } = useAuthActions();

  const handleSignOut = async () => {
    await signOut();
    window.location.href = '/admin/login';
  };

  return <button onClick={handleSignOut}>Sign Out</button>;
}
```

## Common Pitfalls & Solutions

### 1. Middleware Not Running

**Symptom**: Routes are not protected, no middleware logs appear.

**Solution**: If using `src/` directory, middleware must be at `src/middleware.ts`, NOT at project root.

### 2. "Missing environment variable JWKS"

**Symptom**: Error in logs about missing JWKS.

**Solution**: You need BOTH `JWT_PRIVATE_KEY` and `JWKS` environment variables. Generate them using the jose script above.

### 3. "No auth provider found matching the given token"

**Symptom**: Authentication fails with NoAuthProvider error.

**Solution**: Create `convex/auth.config.ts` file (see step 3).

### 4. Sign Out Not Working

**Symptom**: Clicking sign out redirects to login but immediately redirects back.

**Solution**: Use the correct Next.js providers:
- `ConvexAuthNextjsServerProvider` in root layout
- `ConvexAuthNextjsProvider` in client provider (NOT `ConvexAuthProvider`)

### 5. Magic Link Redirects to Wrong Page

**Symptom**: After clicking magic link, user goes to `/` instead of intended page.

**Solution**:
1. Pass `redirectTo` in the signIn call: `signIn('resend', { email, redirectTo: '/admin' })`
2. Don't redirect in middleware when `code` parameter is present (let the auth process complete first)

### 6. "Could not verify OIDC token claim"

**Symptom**: Token validation fails.

**Solution**: Regenerate JWT keys. The private key and JWKS must be a matching pair generated together.

## File Structure Summary

```
your-project/
├── convex/
│   ├── auth.ts              # Auth configuration with providers
│   ├── auth.config.ts       # Provider config for middleware
│   ├── http.ts              # HTTP routes for auth
│   └── schema.ts            # Schema with authTables
├── src/
│   ├── middleware.ts        # Route protection (MUST be in src/ if using src/)
│   ├── app/
│   │   ├── layout.tsx       # Root layout with server provider
│   │   └── admin/
│   │       ├── page.tsx     # Protected admin page
│   │       └── login/
│   │           └── page.tsx # Login page
│   └── components/
│       └── ConvexClientProvider.tsx  # Client provider
```

## Debugging Tips

1. **Enable verbose logging** in middleware:
   ```typescript
   convexAuthNextjsMiddleware(handler, { verbose: true });
   ```

2. **Check terminal logs** for middleware output - they appear in the Next.js dev server terminal, not browser console.

3. **Clear cookies and local storage** when testing auth changes.

4. **Use incognito mode** to test fresh authentication state.

## References

- [Convex Auth Documentation](https://labs.convex.dev/auth)
- [Convex Auth GitHub](https://github.com/get-convex/convex-auth)
- [Resend Documentation](https://resend.com/docs)
