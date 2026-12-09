# YOURS Repository Inventory and Reuse Audit 001

**Repository:** `Evank253/yours-home`  
**Audit branch:** `yours/master-vision-baseline-001`  
**Audit type:** Read-only inventory and source review, followed by additive documentation on this isolated branch.  
**Scope:** Branches, tracked source files, product documents, current implementation, reusable foundations, risks, and next inspection gates.  
**Important:** This is a repository/API inspection. No local runtime, browser, dependency install, or automated test execution was performed during this audit.

## 1. Preservation and branch findings

Branches observed:
- `Main` — commit `5dfd6100537ede3061021919469fa73f0e80f1dd`; only a short README is present in its tree.
- `main` — commit `dc9ccb0240f367624fe96da2439a4da580d326c6`; contains the main Node application and documentation.
- `integration/artex-wright-001` — commit `2eaa83fff00c0f0a503e4a991e24e9b87eb4c0ec`; contains the product vision, architecture baseline, room catalog, private-room API, and tests.
- `manifex/yours-1.0-completion-001` — same commit as `main` at inspection time.
- `manifex/yours-deployment-audit-001` — commit `6d308d0ecbec7e8a756093091f0fc9f62c2c6ecf`; contains deployment reality audit material and a hardened/modified code snapshot.
- `manifex/yours-private-home-room-foundation-001` — same commit as `integration/artex-wright-001` at inspection time.

The repository default branch reported by the connected repository metadata is `Main`, while the application source is on lowercase `main` and related work branches. Do not assume the uppercase and lowercase branch names are interchangeable.

This audit branch was created from the exact integration commit `2eaa83fff00c0f0a503e4a991e24e9b87eb4c0ec`. Existing branches were not deleted, rewritten, merged, or modified by creating this branch.

## 2. Existing source inventory

The integration/private-home foundation contains:
- `src/auth.mjs` — password hashing, signed cookie session helpers, handle validation.
- `src/server.mjs` — Node HTTP server, signup/login/logout, authenticated APIs, public page API, friends, groups, posts, likes, private room endpoints, static routing.
- `src/store.mjs` — JSON-file persistence and default public page structure.
- `src/circle.mjs` — friend request and acceptance logic.
- `src/extra.mjs` — export, account deletion, profile update, comments, group joining, public room listing.
- `src/rooms.mjs` — canonical room catalog, default room preferences, normalization of room order and theme values.
- `public/index.html`, `public/app.html`, `public/app.js`, `public/app.css`, `public/styles.css` — public entry and private app interface.
- `public/clarity.html/js` — Clarity interface.
- `public/doors.html/js` — Doors interface.
- `public/privacy.html`, `public/terms.html`, `public/tools.html` — supporting public pages.
- `tests/yours-private-rooms-001.test.mjs` — room catalog and preference normalization tests.
- `docs/YOURS_PRODUCT_VISION_README.md` — detailed YOURS product vision.
- `docs/YOURS_ARCHITECTURE_BASELINE.md` — current architecture and privacy boundaries.
- `docs/YOURS_FOUNDATION_STATUS.md` — implementation scope and outstanding verification.
- `docs/PRODUCT.md`, `docs/ATELIER.md`, `docs/SECURITY.md`, `docs/COMPLIANCE.md`, `docs/SPIRE.md` — product, tools, security, compliance, and future workload-identity notes.
- `package.json`, `.env.example`, `.gitignore`, `LICENSE`, `LEGAL/PRIVACY.md`, `LEGAL/TERMS.md`.

The deployment-audit branch additionally contains `MANIFEX/DEPLOYMENT-REALITY-AUDIT-001.md` and a different snapshot of some source files. That report identifies concrete deployment and security blockers; it must be treated as an audit record, not proof that the blockers have since been repaired.

## 3. Reusable foundations — retain and evaluate before rebuilding

| Existing component | Reuse potential | Qualification before reuse |
|---|---|---|
| Account/session foundation | High as a prototype starting point | Review session expiry, secret enforcement, secure cookie flags, CSRF, rate limits, account recovery, and production auth requirements. |
| Public Master Room route and page data | High | Preserve public/private data boundary; review output encoding and publishing controls. |
| Private app shell and navigation | High | Inspect UI behavior and accessibility; avoid treating the current UI as final design. |
| Room catalog and stable room IDs | High | Extend catalog to the master vision; add explicit capabilities, lifecycle states, versioned contracts, and permission metadata. |
| Per-user room order/theme settings | High | Keep preferences separate from authorization; validate owner scoping and persistence. |
| JSON persistence layer | Low for production; useful prototype | Replace or wrap for multi-user concurrency, durability, migrations, backups, and transactional integrity. |
| Friends / connection logic | Medium | Review privacy, blocking, abuse controls, request lifecycle, and authorization. |
| Groups / shared rooms | Medium | Current groups are not equivalent to private creative Rooms or scoped project collaboration; redesign contract before expansion. |
| Posts, comments, likes, feed | Medium | Review visibility, ownership, abuse controls, authorization, pagination, moderation, and data model. |
| Export and account deletion | High conceptually | Verify completeness, retention/deletion semantics, data portability, and linked asset cleanup. |
| Clarity and Doors pages | Unknown / inspect individually | Preserve as possible product components; their exact role and integration need design review. |
| Legal draft pages | Low as publish-ready content | Repository documentation explicitly says counsel must rewrite terms/privacy before public hosting. |
| SPIRE/OPA notes | Future architecture reference | Not a deployed security system; evaluate only when service-to-service identity is actually needed. |
| Test suite | High | Expand into reproducible CI, API authorization tests, integration tests, and browser checks. |

## 4. Existing implementation boundary

The current repository is a small Node.js HTTP application using static HTML/CSS/JavaScript and a local JSON file. The declared package has no external npm dependencies and a Node `>=18` runtime. Existing code includes account creation/login, a public profile/page, posts/comments, friend requests, groups, a live status flag, export/deletion, and a private-room catalog/settings slice.

The private room catalog includes Music Studio, Streaming Room, Social Media Room, Game Development, Creative Design, Podcast Room, and Master Room. The six creative/operational room entries are marked planned; Master Room is marked foundation. The catalog and preference API are real code, but the creative engines are not implemented by virtue of being listed.

The repository documents explicitly say it does not contain OAuth satellites, RTMP, Unreal, mesh, or a cloned Adobe suite. Do not infer those integrations exist.

## 5. High-priority technical risks recorded in existing material

The deployment audit reports these blockers in the inspected `main` source snapshot:
1. A broken HTML escaping implementation in `public/app.js` and unsafe attribute escaping, while user-controlled content is inserted through `innerHTML`.
2. Server binds to `127.0.0.1`, which may prevent exposure on typical hosted container platforms.
3. A development fallback for the session signing secret.
4. No declared automated test script in `package.json`.
5. No health/readiness endpoint.
6. JSON-file persistence is not a suitable production multi-instance database without explicit persistent storage and concurrency design.

These are findings in a prior audit artifact. They require current revalidation against the exact commit intended for deployment; this audit did not execute tests or independently re-run the deployment checks.

Additional security design gates:
- Session cookie currently lacks explicit `Secure` and `__Host-` protections.
- Session payload includes a timestamp but the shown reader does not enforce expiry.
- Review CSRF protection for state-changing cookie-authenticated routes.
- Review login/signup throttling and request/body size limits.
- Review public feed visibility and whether public endpoints expose records beyond intended scope.
- Review authorization on group joining, likes, comments, exports, and deletion.
- Review static path handling, output encoding, and error logging.
- Require real production secrets and secure deployment configuration.
- Move production persistence to an appropriate database/object store with migrations, backups, and recovery tests.

These are review targets, not claims that an exploit was demonstrated.

## 6. Architectural changes needed to reach the master vision

The current code should not be discarded. It should be treated as a small prototype foundation and assessed module by module.

Recommended architecture evolution:
1. Preserve and test the current app as a reference implementation.
2. Define stable contracts for identity, Home, Rooms, Master Room, project registry, assets, permissions, publishing, collaboration, and WRIGHT adapters.
3. Replace local JSON persistence with a production-grade data layer when multi-user reliability is required.
4. Build the Unified Project & Asset Registry as a first-class domain service with immutable/versioned lineage records and explicit authorization.
5. Separate public Master Room projections from private Home/Room/project state at both API and data-access layers.
6. Add integration adapters using official OAuth/API/embeds only, with provider scopes and revocation.
7. Add WRIGHT as a modular creation service with environment adapters; do not put every tool or model into one monolithic runtime.
8. Add audit/event records, secure asset storage, project versioning, and repeatable export/restore.
9. Build a real test pipeline and evidence gates before deployment.
10. Import and compare the completed Lovable source only after the user supplies an export/repository connection. No Lovable source files were present in the inspected repository tree.

## 7. Source selection and branch recommendation

Recommended baseline source for the new master-vision branch: `integration/artex-wright-001` at `2eaa83fff00c0f0a503e4a991e24e9b87eb4c0ec`.

Reason:
- It already contains the detailed product vision and architecture docs.
- It includes the private-room catalog and preference API.
- It includes the room normalization tests.
- It includes the additive private Home/Room foundation.
- It avoids using the minimal uppercase `Main` branch as the baseline.
- It avoids treating the deployment-audit branch as the canonical product baseline.

The current audit branch adds master-vision and inventory documents only. No existing application source file has been changed in this audit step.

## 8. Next gates — do not skip

1. Review this master vision with the owner and record any corrections before treating it as ratified product direction.
2. Obtain the completed Lovable project source export or connect its GitHub repository; preserve the original export and record its source commit/export date.
3. Inventory every file, dependency, component, route, API, schema, asset, and integration from Lovable.
4. Compare Lovable implementation against the existing YOURS code and classify each item: reuse as-is, adapt, replace, defer, or reject.
5. Inspect the separate WRIGHT repository `Evank253/World-simulation-` for reusable engines/tools before building WRIGHT integration. That repository was not inspected in this audit.
6. Inspect all relevant YOURS branch-specific commits and diffs before any merge or source composition.
7. Run tests and security checks in an isolated checkout; record exact commit, commands, environment, results, and evidence.
8. Create an implementation plan with milestones and acceptance criteria.
9. Keep all work on this isolated branch until reviewed; do not merge into `main` or change the default branch without explicit authorization.

## 9. Audit disposition

- Repository identified: **YES**
- Existing branches enumerated: **YES**
- Product and source files inventoried: **PARTIAL / key files reviewed**
- Existing reusable foundations identified: **YES**
- Full source execution and tests: **NOT PERFORMED**
- Lovable export imported: **NO — not present in repository at inspection**
- WRIGHT repository inspected: **NO**
- Existing branches altered: **NO**
- New isolated branch created: **YES**
- Master vision and audit documentation committed: **YES — both files committed on this isolated branch**
