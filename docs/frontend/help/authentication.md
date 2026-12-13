# Authentication

## The Three Auth Modes

There are three distinct auth paths.

### 1. Normal User/App Auth

Normal user-facing API requests use:

`X-ACM2-Session-Token`

This is the token the WordPress plugin obtains from:

- `POST /api/auth/login`
- `POST /api/auth/refresh`

This is the auth mode used by the frontend app.

### 2. Trusted Plugin Auth

Privileged server-to-server requests use:

`X-ACM2-Plugin-Secret`

This is used for actions like:

- user creation
- login token exchange
- refresh
- password change (`/auth/rekey`)
- password reset with a recovery code (`/auth/recover`)
- password reset without one (`/auth/reset-account`)
- membership activate/deactivate
- credit addition
- backend user deletion

This is not for browsers.

### 3. User API Keys

Scripts, SDKs, command-line tools and integrations use:

`X-ACM2-API-Key`

Users on a paid plan make these keys in **Settings**. A key is either read-only or read and write. It can open the user's data without their password, so keep it private and revoke it when it is no longer needed.

API keys cannot call the `/api/auth/` endpoints. Send one credential per request: a session token or an API key, never both.

The website itself uses session tokens, not API keys.

## Example: Normal Authenticated Request

```bash
curl -sS \
  -H "X-ACM2-Session-Token: $SESSION_TOKEN" \
  https://api.apicostx.com/api/runs
```

## Example: Trusted Plugin Request

```bash
curl -sS \
  -X POST \
  -H "Content-Type: application/json" \
  -H "X-ACM2-Plugin-Secret: $PLUGIN_SECRET" \
  -d '{"uuid":"USER_UUID","db_key_hex":"..."}' \
  https://api.apicostx.com/api/auth/login
```

## Why Refresh Can Fail After Restart

Refresh needs the backend to still have the user's DB key in RAM.

If the backend restarted and lost that key cache, refresh returns `401` and the user must log into WordPress again.

