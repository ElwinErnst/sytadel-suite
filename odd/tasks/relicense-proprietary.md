# Relicense suite: PolyForm Strict 1.0.0 → Proprietary (all rights reserved)

Objetivo: cerrar el uso gratis en toda la suite — nadie usa sin licencia paga. Repos quedan públicos (auditables) pero sin ningún derecho de uso otorgado.
Branch (por repo): `chore/relicense-proprietary` (worktrees off origin/main). Delivery: push/PR/merge = decisión del usuario.
Test runner: n/a (cambio de licencia + metadata, sin runtime).

## Specs

- **S1**: Reemplazar `LICENSE` en los 7 repos (meta + zerotrust + auth + billing + mcp-server + securechain-vault + sytadel-growth-os) por el texto propietario aprobado, con contacto `elwin.ernst@hotmail.com`.
- **S2**: En los 5 repos con `package.json` (zerotrust, auth, billing, mcp-server, sytadel-growth-os) cambiar el campo `"license"` de `PolyForm-Strict-1.0.0` a `UNLICENSED` (convención npm para propietario sin derechos otorgados).
- **S3**: No tocar código, no tocar trabajo sin commitear existente, no push/PR/merge. Cada cambio aislado en worktree off origin/main.

## Tasks

| ID | Repo | S# | Route | Estado | Commit |
|----|------|-----|-------|--------|--------|
| T1 | meta (LICENSE) | S1,S3 | inline/worktree | done | 55499ea |
| T2 | zerotrust-api | S1,S2,S3 | inline/worktree | done | 215f1c9 |
| T3 | auth-api | S1,S2,S3 | inline/worktree | done | 5a85278 |
| T4 | billing-api | S1,S2,S3 | inline/worktree | done | 299b011 |
| T5 | mcp-server | S1,S2,S3 | inline/worktree | done | 934d419 |
| T6 | securechain-vault (LICENSE) | S1,S3 | inline/worktree | done | c87b0a6 |
| T7 | sytadel-growth-os | S1,S2,S3 | inline/worktree | done | 3d82d89 |

Todas en rama `chore/relicense-proprietary` (cada repo). Push/PR/merge pendiente = decisión del usuario.

## Log

- L1: Pedido original del usuario (verbatim): "revisemos tema lisencia en cada repo independiente, ya tengo el primer cliente" → "de momento solo auth-api" (cliente) → "no quiero q lo puedan usar sin pagar" → modelo elegido: Propietario, repos públicos → contacto: elwin.ernst@hotmail.com.
- L2: Estado base verificado: los 7 en PolyForm Strict sobre origin/main. Submódulos en ramas feature (no main), 3 con WIP sin commitear (auth-api, sytadel-growth-os, meta) → se usa worktree off origin/main para no pisar nada.
- L6: BLOQUEO meta #93: check `smoke` FALLA ("auth-api did not become ready within ~180s"). NO causado por el relicense — `feat/delivery-metrics` (rama no tocada, 23/dic) también falla; main verde por última vez 22/nov. Problema de entorno preexistente en el smoke, independiente. Los 6 submódulos YA están relicenciados y mergeados a sus main (live). Meta queda: PR #93 abierto, esperando (a) fix del smoke o (b) decisión del usuario de mergear bypasseando el gate roto.
- L5: DELIVERY (usuario autorizó commit/push/merge/approve). Red bloqueada por sandbox → operaciones GitHub con sandbox deshabilitado (autorización remota explícita a repos propios ElwinErnst). 6 PRs de submódulos MERGED a main: zerotrust #19 (main fbf6cd5), auth #47 (a25be14), billing #35 (e3224e4), mcp-server #5 (8fe753f), securechain-vault #23 (d41969d), growth-os #20 (acd6da2). Meta rearmada en worktree con LICENSE + bump de los 6 punteros → PR #93 (commit dc7d5e4). Meta exige check `smoke` → esperando CI antes de mergear. Pendiente: merge de #93 tras smoke verde.
- L4: Ejecutado. 7 commits en rama `chore/relicense-proprietary` (ver tabla). Diff verificado: meta/securechain-vault solo LICENSE; los otros 5 LICENSE + campo `license`→UNLICENSED, sin archivos de más. Worktrees removidos; checkouts originales intactos (feature branches + WIP sin tocar). Falta solo: push + PR + merge a main de cada repo, y luego bump de punteros de submódulo en meta.
- L3: Nota: segundo relicenciamiento en ~3 meses (Apache → PolyForm → propietario). No retroactivo: versiones ya publicadas bajo PolyForm quedan usables por quien ya las tenga. Decisión consciente del usuario.
