# Access-token signing: RS256 + JWKS — operations runbook

The Sytadel access token is signed with **RS256** (asymmetric). Only `auth-api`
holds the **private** key and signs; consumers hold only the **public** key,
which they fetch from `auth-api`'s **JWKS** endpoint and use to *verify* — they
cannot forge tokens. Refresh tokens are unaffected (separate HS256 secret,
verified only inside `auth-api`).

> Verification lives in the shared package `@elwinernst/nest-auth` (`jwks-rsa` +
> `jsonwebtoken`, pinned to `RS256`). Consumers inject only a JWKS URL.

## Per-service environment variables

| Service | Role | Variables |
|---|---|---|
| **auth-api** | signer | `AUTH_JWT_PRIVATE_KEY` (PEM, secret), `AUTH_JWT_PUBLIC_KEY` (PEM), `AUTH_JWT_KID`. Optional rotation: `AUTH_JWT_PUBLIC_KEY_NEXT`, `AUTH_JWT_KID_NEXT`. Legacy (window only): `AUTH_JWT_ACCESS_SECRET`. Unchanged: `AUTH_JWT_ISSUER=auth`, `AUTH_JWT_AUDIENCE=zerotrust-api`, refresh vars. In dev/test an ephemeral keypair is auto-generated when the key vars are unset. |
| **zerotrust-api** | consumer | `ZT_JWKS_URL` (e.g. `http://auth-api:3001/api/.well-known/jwks.json`). Legacy (window only): `ZT_JWT_HS256_SECRET`. Unchanged: `ZT_JWT_ISSUER=auth`, `ZT_JWT_AUDIENCE=zerotrust-api`. |
| **billing-api** | consumer | `BILLING_JWKS_URL` (same endpoint). Legacy (window only): `BILLING_JWT_ACCESS_SECRET`. Unchanged: `BILLING_JWT_ISSUER=auth`, `BILLING_JWT_AUDIENCE=zerotrust-api`. |
| **CRM** (external) | consumer | `AUTH_JWKS_URL` only; remove its shared secret. No code change. |
| **vault-api**, **mcp-server** | — | **Not affected.** vault-api uses ZeroTrust request-signing (Ed25519/HMAC), not this token; mcp-server only forwards tokens. No change. |

The JWKS endpoint is **public** and cacheable (served at
`/api/.well-known/jwks.json`). It exposes **only** public keys.

## Shared issuer / audience

All services use a single `iss: 'auth'` and `aud: 'zerotrust-api'`, so one user
access token validates on every consumer. Do not desync these.

## Cutover (dual-validation transition)

A token is signed with one algorithm, so flipping the signer invalidates old
verification instantly. Because access tokens live **15 minutes**, the window is
short. Deploy in this order:

1. **Consumers first, dual-mode.** Deploy `zerotrust-api` and `billing-api` with
   the new package and **both** `*_JWKS_URL` **and** the legacy HS256 secret set.
   Set `AUTH_JWKS_URL` on the external CRM. Consumers now accept both a new
   RS256 token (has a `kid` → verified via JWKS, pinned RS256) and a legacy
   HS256 token (no `kid` → verified with the secret). Routing is terminal per
   branch; a failed RS256 verify never falls back to HS256.
2. **Flip the signer.** Provision the RSA keypair into `auth-api`'s secret store
   and deploy it signing **RS256 + `kid`**.
3. **Wait > 15 minutes**, then **remove the HS256 fallback** (`ZT_JWT_HS256_SECRET`
   / `BILLING_JWT_ACCESS_SECRET`, and the CRM's shared secret) and ship the
   RS256-only package version. Done.

## Key rotation (no consumer redeploy)

1. Generate a new RSA keypair with a **new `kid`**.
2. Add its **public** key to the JWKS as a second entry
   (`AUTH_JWT_PUBLIC_KEY_NEXT` / `AUTH_JWT_KID_NEXT`) and redeploy `auth-api`.
   The JWKS now serves **two** keys; consumers accept tokens signed by either.
3. Start **signing with the new key** (promote `_NEXT` to the primary
   `AUTH_JWT_PRIVATE_KEY`/`PUBLIC_KEY`/`KID`).
4. After **> 15 minutes** (all tokens signed by the old key have expired),
   **drop the old key** from the JWKS. No consumer is redeployed at any step.

## Local dependency note (pre-publish)

During development the consumers resolve `@elwinernst/nest-auth` via a local
`file:` path to the package source. Before a real deploy, **publish the package**
(0.4.0) to the registry and point the consumers at the published version — a
standalone/CI checkout cannot resolve the `file:` path.
