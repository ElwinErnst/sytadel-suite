# CRM app-specific audience — rollout runbook

By default every first-party login mints an access token with the **shared**
audience `zerotrust-api`. This runbook enables a **CRM-specific** audience
(`crm-interesados`) so the CRM only accepts tokens that were minted *for it*,
and auth-api only accepts the CRM token where it should.

The feature ships **backward-compatible and inert**: nothing changes until the
steps below are applied in order. Code is already merged:

- auth-api: app-aware first-party audience (PR #44).
- CRM: opt-in audience support (PR #27) — `ti-unionuruguaya/CRMInteresados`.

> **Order matters.** Done out of order it can lock every user out of the CRM.
> Each step below has a verification; do not proceed until it passes.

## Environment variables

| Service | Variable | Value | Notes |
|---|---|---|---|
| **auth-api** | `AUTH_JWT_ADDITIONAL_AUDIENCES` | `crm-interesados` | Audiences auth-api accepts *in addition to* the default, so a CRM-audience token can still call auth-api's own endpoints (e.g. `GET /api/auth/me`). Comma-separated. |
| **CRM backend** | `AUTH_JWT_AUDIENCE` | `zerotrust-api,crm-interesados` → later `crm-interesados` | Audiences the CRM accepts. Comma-separated; keep both during the transition, narrow at the end. |
| **CRM frontend** | `VITE_AUTH_CLIENT_APP_ID` | `<ClientApp id>` | When set, the CRM login/passkey requests a token for this app. Build-time (Vite) — needs a redeploy. |

Unchanged throughout: `AUTH_JWT_ISSUER=auth`, the JWKS/verification config, and
refresh-token handling.

## Data prerequisite — register the CRM as a ClientApp

The CRM must exist as a ClientApp in the **Unión Uruguaya tenant** with its
audience set. As a tenant `OWNER`/`ADMIN`:

```
POST /api/tenants/{tenantId}/client-apps
  { "name": "CRM Interesados", "slug": "crm-interesados" }
```

Then set its `audience` to `crm-interesados` (via the client-app update once the
admin UI/endpoint exposes it, or directly: `UPDATE client_apps SET audience =
'crm-interesados' WHERE tenant_id = '<uu>' AND slug = 'crm-interesados'`).

Record the returned ClientApp **id** — it is the `VITE_AUTH_CLIENT_APP_ID` value.

## Steps

### 1. auth-api — accept the CRM audience (do WITH the data prerequisite)

Set `AUTH_JWT_ADDITIONAL_AUDIENCES=crm-interesados` and redeploy auth-api, at the
same time as registering the ClientApp above.

> **Why together:** a token minted for `crm-interesados` is rejected by
> auth-api's own endpoints unless that audience is in `AUTH_JWT_ADDITIONAL_AUDIENCES`.
> Registering the app audience without this env would break `/me` for CRM users.

**Verify:** auth-api starts cleanly; an existing `zerotrust-api` token still
verifies (no regression). No CRM token exists yet, so nothing else changes.

### 2. CRM backend — accept both audiences

Set `AUTH_JWT_AUDIENCE=zerotrust-api,crm-interesados` and redeploy the CRM
backend.

**Verify:** current CRM users (still on `zerotrust-api` tokens) keep working —
the CRM backend accepts the old audience. This step has no user-visible effect
on its own; it only widens what the CRM will accept, ahead of step 3.

### 3. CRM frontend — request the CRM audience

Set `VITE_AUTH_CLIENT_APP_ID=<ClientApp id>` and redeploy the CRM frontend.

From now on new logins (password and passkey) receive tokens with audience
`crm-interesados`. Existing sessions keep their `zerotrust-api` tokens until they
refresh/relogin; both are accepted (step 2), so there is no interruption.

**Verify:** log in fresh; decode the access token and confirm `aud =
crm-interesados`; confirm the CRM loads and `/me` enrichment works; refresh the
token (wait for access expiry or force it) and confirm the session survives (the
refreshed token keeps `crm-interesados`).

### 4. (optional, later) Narrow the CRM backend

Once essentially all active sessions are on the new audience, set
`AUTH_JWT_AUDIENCE=crm-interesados` (drop `zerotrust-api`) and redeploy the CRM
backend. Now the CRM accepts **only** its own audience.

**Verify:** fresh login works; a raw `zerotrust-api` token is now rejected by the
CRM (403/401).

## Rollback

Each step is independently reversible by reverting its env var and redeploying:

- Step 3: unset `VITE_AUTH_CLIENT_APP_ID` → new logins go back to `zerotrust-api`.
- Step 2/4: set `AUTH_JWT_AUDIENCE=zerotrust-api` → CRM accepts the shared audience again.
- Step 1: leave `AUTH_JWT_ADDITIONAL_AUDIENCES` in place (harmless); removing it is only safe once no CRM-audience token is in use.

If you narrowed at step 4 and then roll back the frontend (step 3), you must
re-widen the CRM backend (step 2) first, or outstanding `zerotrust-api` sessions
and new logins will be rejected.

## Caveats (from the security review)

1. **Register audience + env together.** Setting the ClientApp `audience` without
   adding it to auth-api `AUTH_JWT_ADDITIONAL_AUDIENCES` mints tokens that are
   rejected at `/me`. This is the intended "unregistered audience is rejected"
   behavior — the coupling is silent, so treat steps 1 + the data prerequisite as
   one change.
2. **De-registering an audience.** If you later remove an audience that per-app
   refresh families still carry, those families keep re-stamping the stale
   audience on rotation; the access tokens become unusable at auth-api endpoints
   (the stale audience is correctly *not* accepted). This is an eventual-revocation
   edge, not a security hole — force those users to re-login.
