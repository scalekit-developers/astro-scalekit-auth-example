# Astro Scalekit auth example: blog → Scalekit SSO

An Astro blog that signs a reader in with Scalekit SSO and shows their name and email on the home page. Scalekit handles login, so the code never stores a token.

**Apps:** this blog · **Scalekit:** SSO, sessions

## Run it with your agent

Paste this into your coding agent (Claude Code, Codex, Cursor…). It clones the repo if you haven't:

```text
Run the Scalekit example at https://github.com/scalekit-developers/astro-scalekit-auth-example.
If the current folder isn't this example in a clone of that repo, run
`git clone https://github.com/scalekit-developers/astro-scalekit-auth-example.git` and `cd astro-scalekit-auth-example`.
Then install Scalekit's setup skill there with
`npx skills add scalekit-inc/authstack --skill setup-saaskit`,
and follow "How to run this example" in that folder's AGENTS.md.
```

Your agent asks you to paste your Scalekit API credentials into `.env` yourself, so they never pass through the chat.

**Expected result:** open http://localhost:4321/api/auth/login and the browser goes to your environment's `/oauth/authorize`. Sign in with any `@example.com` address, complete Scalekit's SSO simulator, and the home page shows your name and email.

Your agent reads [`AGENTS.md`](AGENTS.md) for the connections, env vars, expected output, safe-first-run rules and gotchas.

## Prerequisites

- Node.js 20+ and npm (npm comes with Node)
- A [Scalekit](https://scalekit.com) account

## Run it yourself

Clone the repo:

```bash
git clone https://github.com/scalekit-developers/astro-scalekit-auth-example.git
cd astro-scalekit-auth-example
```

1. In the Scalekit dashboard, open **Developers → Settings → API Credentials** and copy the environment URL, client ID and client secret. Under **Authentication → Redirect URLs**, add `http://localhost:4321/api/auth/callback`.
2. `cp .env.example .env` and paste the three Scalekit values. `SCALEKIT_REDIRECT_URI` is already set. Each variable has a one-line comment.
3. Install and run:

   ```bash
   npm ci
   npm run dev
   ```

4. Open http://localhost:4321 and use the login link, or open http://localhost:4321/api/auth/login directly.

## How it works

| Step | What happens | Scalekit call |
|---|---|---|
| 1 | `GET /api/auth/login` redirects to the authorize URL with `openid profile email offline_access` | `getAuthorizationUrl` |
| 2 | Scalekit redirects to `GET /api/auth/callback` with a code. The app stores tokens in cookies | `authenticateWithCode` |
| 3 | Later requests read the access token, and refresh it when it has expired | `validateToken`, `refreshAccessToken` |

The site started from the [Astro blog tutorial](https://docs.astro.build/en/tutorial/0-introduction/), through [Unit 6.3](https://docs.astro.build/en/tutorial/6-islands/3/), with Scalekit login added. Install with npm. `package-lock.json` is the lockfile.

## Troubleshooting

| Symptom | Fix |
|---|---|
| `redirect_uri` mismatch | Dashboard URL and `SCALEKIT_REDIRECT_URI` must both be `http://localhost:4321/api/auth/callback` |
| Login link does nothing after an `.env` edit | Stop the dev server and run `npm run dev` again |
| `npm ci` fails | Run it from the repo root, where `package-lock.json` is |

## Files

`src/lib/scalekit.ts` (client and redirect URI) · `src/pages/api/auth/login.ts` · `src/pages/api/auth/callback.ts` · `src/pages/api/auth/logout.ts` · `src/middleware.ts` (session)

SDK: `@scalekit-sdk/node` 2.24+
