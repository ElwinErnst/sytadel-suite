# App Access — Capa 1 (per-user access to tenant apps)

Objective: model and expose per-user access to individual ClientApps within a tenant (default-deny, access-only, no role). Source of truth only; claims propagation (Capa 2) is deferred to follow-up issues.
Branch: `feat/app-access` (auth-api submodule, ElwinErnst/auth-api, off main)
Delivery: single-pr · Test runner: `yarn test` (Jest, auth-api)

## Specs

S1 — Within a tenant there are multiple ClientApps; a person may have access to some apps and not others. This per-user-per-app access is NOT modeled today (TenantMembership is tenant-wide, ClientApp has no user relation). Model it.
S2 — Option A, chosen: explicit grant per app. Default-deny — if no row exists, no access. Granting = creating the access; revoking = removing it.
S3 — Access-only. The app-access record carries NO role (`solo acceso`). Fine-grained RBAC stays inside each app and is never duplicated in the directory. Any coarse tenant role stays in TenantMembership.
S4 — Scope = Capa 1 only (auth-api directory): model + endpoints to grant / revoke / list app access. The access does not yet travel in the JWT (that is Capa 2).
S5 — A grant must be tenant-isolated: the target user must be an active member of the tenant, and the ClientApp must belong to the tenant in the path (reuse `IntegrationsService.findClientApp` BOLA-safe lookup). Only OWNER/ADMIN of the tenant may grant/revoke/list.
S6 — Capa 2 (claims) and Capa 3 (ZeroTrust runtime enforcement) must be left documented as GitHub issues (epic + basic follow-ups) in the auth-api repo for follow-up.

## Tasks

T1 [S1,S2,S3] inline — `AppMembership` entity + migration `app_memberships` (id, client_app_id FK, user_id FK, is_active, granted_by_user_id, timestamps; UNIQUE(client_app_id,user_id), INDEX(user_id)). Status: DONE (commit 248d878). Risk: item 1 (new table/migration, additive).
T2 [S2,S5] inline — `AppAccessService` grant/revoke/listAppMembers/listUserApps/hasAccess + reuse of findClientApp (new public `assertClientAppInTenant`) and MembershipsService.findActiveMembership for tenant isolation. RED→GREEN spec (10 tests). Status: DONE (commit 4b7cc21). Risk: item 2 (security: access boundary).
T3 [S4,S5] inline — `AppAccessController` + `GrantAppAccessDto` + `AppAccessModule` wired into AppModule; routes under `tenants/:tenantId/client-apps/:clientAppId/members` and `tenants/:tenantId/users/:userId/app-access`, guarded (AccessJwt+Roles OWNER/ADMIN+TenantScope). Status: DONE (commit 3de6633). Risk: item 3 (adds new contract — additive routes).
T4 [S6] inline — Capa 2 epic + basic follow-up issues in ElwinErnst/auth-api. Status: DONE. Epic #39; sub-issues #40 (emit claim), #41 (version token contract + 3 verifiers), #42 (Capa 3 ZT runtime enforcement).

## Log

L1 — User (verbatim, es): "falta algo fundamental y es q por ej en un tenant (ORG) hay varias app pero por ahi algunas personas tienen acceso a algunas apps del tenants y otras no, eso no esta contemplado." → then: "vamos con opcion A"; "solo acceso" (no role field); "opción 1, pero deja ya la capa 2 documentada con issues epic basico en su repo para darle follow-up".
L2 — Verified gap against code: TenantMembership is `@Unique(userId,tenantId)` tenant-wide role (tenant-membership.entity.ts:17); ClientApp has only `createdByUserId`, no user access relation (client-app.entity.ts). Gap confirmed real.
L3 — Design decisions: Option A (explicit grant, default-deny); access-only (no role — fine RBAC stays per-app); scope Capa 1 only; Capa 2/3 deferred to issues. Reuse `IntegrationsService.findClientApp` (private, line 510) via new public wrapper for BOLA-safe app∈tenant check; MembershipsService.findActiveMembership for user∈tenant.
L4 — Verification (2026-12-18): `yarn build` clean; `yarn test` 25 suites / 170 tests pass, no regressions. RED observed on app-access.service.spec before impl, GREEN after (10 tests). Independent read-only BOLA review (fresh agent): boundary SOUND, no exploitable hole — cross-tenant grant/revoke/list blocked by TenantScopeGuard + assertClientAppInTenant before any mutation; grant-to-non-member blocked by findActiveMembership; listUserApps where `clientApp:{tenantId}` prevents leak; all 4 routes covered by guards+Roles(OWNER/ADMIN); migration UNIQUE+FK CASCADE correct. Latent note (pre-existing, not introduced, not exploitable here): TenantScopeGuard returns true when no tenantId found (tenant-scope.guard.ts:24) — safe for these routes (all use :tenantId) but a footgun for future routes relying on it without a path param. Commits 248d878, 4b7cc21, 3de6633 on feat/app-access. NOT pushed, no PR (user's decision). Working-tree lock files + .atl/ preserved, not committed.
