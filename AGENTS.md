# AGENTS.md: Astro Scalekit auth example (astro-scalekit-auth-example)

Astro app (Node adapter) that signs users in with Scalekit SSO: the blog's login link redirects to Scalekit, and the home page shows the signed-in name and email. Entry point: `src/pages/api/auth/login.ts`.

## How to run this example
1. Install Scalekit's setup skill: `npx skills add scalekit-inc/authstack --skill setup-saaskit`, then read `.agents/skills/setup-saaskit/SKILL.md`. This example's code is complete, so the skill's part is the dashboard: where the API credentials live, and how to set up the redirect URI below. Step 2 is how the credentials reach `.env`.
   Done when: `.agents/skills/setup-saaskit/SKILL.md` exists.
2. Run `cp .env.example .env`. The developer pastes the three `SCALEKIT_` values into `.env` themselves. Ask them for the other values in the env table, and write those in.
   Done when: `diff <(grep '^SCALEKIT_' .env.example) <(grep '^SCALEKIT_' .env) | grep -c '^>'` prints 3 (all three changed from the samples) and every required variable has a value. These commands print counts only; values stay in `.env`.
3. The developer adds the Redirect URI below under Authentication → Redirect URLs in the Scalekit dashboard.
   Done when: they confirm it is saved.
4. Run the "Setup and run" commands, then open the login page.
   Done when: the output matches "Expected output". Give the developer the test login below.

When a run fails, give the developer the printed message and its next step. Fixes belong in their dashboard or `.env`; the code stays as cloned.

## Scalekit setup
| Setting | Value |
|---|---|
| Redirect URI | `http://localhost:4321/api/auth/callback` |
| Login request | `GET http://localhost:4321/api/auth/login` |
| Scopes | `openid profile email offline_access` |
| Test login | In a development environment, sign in with any `@example.com` email address. Scalekit's Test Organization sends it to the SSO simulator; fill in the form and submit |

No extra organization or SSO connection. Scopes are set in `src/pages/api/auth/login.ts`.

## Env vars (`cp .env.example .env`)
| Name | Where to get it | Required |
|---|---|---|
| `SCALEKIT_ENVIRONMENT_URL`, `SCALEKIT_CLIENT_ID`, `SCALEKIT_CLIENT_SECRET` | app.scalekit.com → Developers → Settings → API Credentials. The developer pastes these | yes |
| `SCALEKIT_REDIRECT_URI` | Must match the Redirect URI above. The sample is already that URL. If unset, `src/lib/scalekit.ts` uses the same default | yes |

## Setup and run (from this folder)
```bash
npm ci
npm run dev
```

## Expected output
Astro prints that the server is ready on `http://localhost:4321`. Opening http://localhost:4321/api/auth/login redirects to `https://<your-env>/oauth/authorize?…`. After the simulator login, the home page shows the user's name and email.

## Scalekit calls
`new ScalekitClient(...)`, `getAuthorizationUrl`, `authenticateWithCode`, `validateToken`, `refreshAccessToken`, `getLogoutUrl`.

## How to adapt
- Add a scope: edit the `scopes` array in `src/pages/api/auth/login.ts`.
- Force an organization or connection: add `organizationId` or `connectionId` to the object passed to `getAuthorizationUrl`.

## Gotchas
- `redirect_uri` mismatch: the Redirect URI in `.env` must match the dashboard entry exactly, including the port and path.
- Use npm. This repo keeps `package-lock.json` only. `npm run dev` listens on 4321.
- Astro reads `.env` into `import.meta.env`. Restart `npm run dev` after changing `.env`.
