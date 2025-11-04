## Authentication

### How It Works

- Config: [`src/app/lib/auth.ts`](src/app/lib/auth.ts)
  - Uses a MySQL pool and numeric IDs (`advanced.database.useNumberId = true`).
- Route handler: [`src/app/api/auth/[...all]/route.ts`](src/app/api/auth/%5B...all%5D/route.ts)
- Server actions: [`src/app/actions/auth.ts`](src/app/actions/auth.ts)
  - `signUpAction`: validates inputs, calls Better Auth `signUpEmail`, returns success or error.
  - `signInAction`: calls `signInEmail`, returns success or error.
  - `signOutAction`: calls `signOut` and redirects to `/login`.
- Forms (client components) use `useActionState` to display inline errors and navigate on success:
  - Register: [`src/app/(auth)/register/RegisterForm.js`](<src/app/(auth)/register/RegisterForm.js>)
  - Login: [`src/app/(auth)/login/LoginForm.js`](<src/app/(auth)/login/LoginForm.js>)

Better Auth creates:

- user row (profile only)
- account row with the password hash (providerId='email', accountId=email)
- session row on successful sign-in

### Creating an Account

- Visit `/register`, submit email, name, and password.
- On success, you’ll be navigated to `/login`.
- After login, you’ll be taken to the dashboard `/`.

### Logging In and Out

- Visit `/login` with your credentials.
- Logout link is in the sidebar; it posts to `signOutAction`.

## Key Files

- Auth
  - [`src/app/lib/auth.ts`](src/app/lib/auth.ts)
  - [`src/app/api/auth/[...all]/route.ts`](src/app/api/auth/%5B...all%5D/route.ts)
  - [`src/app/actions/auth.ts`](src/app/actions/auth.ts)
  - Forms: [`login`](<src/app/(auth)/login/LoginForm.js>), [`register`](<src/app/(auth)/register/RegisterForm.js>)
- UI shell
  - [`src/app/layout.js`](src/app/layout.js)
  - [`src/app/components/Layout.js`](src/app/components/Layout.js)
  - [`src/app/components/Sidebar.js`](src/app/components/Sidebar.js)
- Dashboard
  - [`src/app/(dashboard)/page.js`](<src/app/(dashboard)/page.js>)
  - [`src/app/(dashboard)/DashboardClient.js`](<src/app/(dashboard)/DashboardClient.js>)
- Schema
  - [`src/app/scripts/createdb.sql`](src/app/scripts/createdb.sql)