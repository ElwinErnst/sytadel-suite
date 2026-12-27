# App-aware first-party audience (auth-api + CRM)

Objective: let a first-party login mint an access token whose `aud` is specific to the ClientApp the user is entering (instead of the shared first-party `zerotrust-api`), backward-compatible, with audience preserved across refresh, and with auth-api still accepting its own app-scoped tokens.
Branch: `feat/app-aware-audience` (auth-api, ElwinErnst/auth-api, off main) + `feat/auth-app-audience` (CRM, ti-unionuruguaya/CRMInteresados, off main)
Delivery: PR per repo · Test runner: auth-api `yarn test`, CRM backend `jest`

## Specs

S1 — CRM (first-party direct login) currently receives the shared first-party audience (`AUTH_JWT_AUDIENCE`=`zerotrust-api`); it validates `aud` strictly but cannot have its own. OAuth resource indicators are third-party-only and forbid the first-party audience. So the login must become app-aware. (User: "sí, encararlo ahora" / "dale, implementalo así".)
S2 — `ClientApp` gets an optional `audience`. A first-party login MAY pass `clientAppId`; when it does, auth-api validates the app belongs to the tenant (reuse `IntegrationsService.assertClientAppInTenant`) and stamps the access token `aud` with `app.audience`. Without `clientAppId`, or when the app has no audience, behavior is unchanged (default audience) — fully backward-compatible.
S3 — GOTCHA/continuity: the per-app audience MUST survive refresh. Today only OAuth families preserve audience across rotation (`auth.service.ts` refresh, `token.service.generateTokenPair`); first-party refresh reverts to default and would log the user out. The refresh token must carry the first-party per-app audience and refresh must re-stamp it.
S4 — GOTCHA/self-verification: auth-api's own access-token verification pins the default audience (`token.service.verifyAccessToken` + `jwt-access.strategy`), so an app-audience token would be rejected by auth-api's own endpoints (CRM calls `GET /api/auth/me`). auth-api must accept a SET of valid audiences (default + registered app audiences).
S5 — CRM frontend passes its `clientAppId` on login/passkey, and `AUTH_JWT_AUDIENCE` is set to CRM's audience. CRM must be registered as a ClientApp (audience set) in the UU tenant — an ops/data step, documented, not code.
S6 — Risk: token + login contract change on a shared service consumed by 3 verifiers + refresh continuity + auth-api self-verification. Item 3 (contract) + item 2 (security). Independent verification required.

## Tasks

T1 [S2] inline (auth-api) — ClientApp.audience nullable column + entity + migration 1788400000000. DONE (commit 0c923bd).
T2 [S2,S3] inline (auth-api) — token.service: RefreshTokenPayload.appAudience carried across refresh; generateTokenPair gates it (first-party, non-default). DONE (commit 1d39d44).
T3 [S2,S3] inline (auth-api) — auth.service.resolveAppAudience + login/passkey accept clientAppId; refresh re-stamps appAudience; LoginDto + authentication-finish DTO optional clientAppId. DONE (commit 2b9451b).
T4 [S4] inline (auth-api) — jwtConfig.acceptedAudiences (default + AUTH_JWT_ADDITIONAL_AUDIENCES); verifyAccessToken + jwt-access.strategy use the set. DONE (commit 1d39d44).
T5 [S5] inline (CRM) — frontend passes clientAppId gated by VITE_AUTH_CLIENT_APP_ID (inert default); backend AUTH_JWT_AUDIENCE accepts comma-list (parseAudiences) to avoid lockout window. DONE (CRM branch feat/auth-app-audience). NOTE: did NOT flip render.yaml AUTH_JWT_AUDIENCE (ops step, rollout order below); ClientApp registration is an ops/data step.
T6 [S6] — independent review: SOUND (refresh multi-rotation, multi-audience allowlist, BOLA-safe, no claim collision, migration/compat clean). DONE.

## Rollout (order matters — avoids lockout)
1. Merge+deploy auth-api PR #44 (inert by default).
2. Register CRM as a ClientApp in the UU tenant with audience='crm-interesados', AND set auth-api AUTH_JWT_ADDITIONAL_AUDIENCES=crm-interesados (together — else app tokens are rejected at /me; verifier caveat #1).
3. CRM backend AUTH_JWT_AUDIENCE=zerotrust-api,crm-interesados (accept both during transition).
4. CRM frontend VITE_AUTH_CLIENT_APP_ID=<id> → tokens get CRM audience.
5. Later, narrow CRM AUTH_JWT_AUDIENCE=crm-interesados.
Verifier caveat #2: de-registering an audience leaves per-app refresh families re-stamping a stale aud (unusable at /me, not a security hole).

## Log

L1 — User approved (es): after fixing CRM tenant fail-open, chose to tackle a CRM-specific audience "ahora", and approved the app-aware-login design ("dale, implementalo así": ClientApp.audience + optional clientAppId on login, backward-compatible, refresh preserves audience).
L2 — Investigation (auth-api): login→issueSession(audience)→generateTokenPair(audience) path exists (auth.service.ts:40,146; token.service.ts:63). GOTCHA-1 refresh only preserves audience for OAuth (`payload.oauth`) — auth.service.ts:270-278, token.service.ts:119-128; refresh token's own aud is always default (token.service.ts:85,168). GOTCHA-2 auth-api self-verification pins default audience (token.service.ts:147, jwt-access.strategy.ts:19) → app-audience token rejected by /me. OAuth resources forbid first-party audience (oauth.config.ts:110-114). signAccessToken already supports a clientAppId claim (token.service.ts:30,44).
