# sdkwork-gameengine-backend-sdk

Generated TypeScript backend-api client family for games catalog administration.

<!-- sdkwork:sdk-docs:start -->
<!-- sdkwork-docs:hash=3e5322401faa5b50c3370c2b71b0c3b97313839cb4b95be3a00555d89ea3bb2e template=1 -->
## SDK Capability Reference (Generated)

> Generated from `sdk-manifest.json`, `specs/component.spec.json`, and the family OpenAPI contract by `sdkwork-specs/tools/sync-sdk-docs.mjs`. Do not edit this block by hand; run the sync command after regenerating the SDK.

### Contract

| Fact | Value |
| --- | --- |
| Title | SDKWork Game Engine Backend API SDK |
| SDK family | `sdkwork-gameengine-backend-sdk` |
| SDK owner | `sdkwork-gameengine` |
| API authority | `sdkwork-gameengine-backend-api` |
| Surface | `backend-api` |
| API prefix | `/backend/v3/api` |
| Protocol | `http-openapi` |
| Auth | dual-token |
| Primary client | `SdkworkGameengineBackendClient` |
| License | `AGPL-3.0-or-later` |

### Resource Operations

| Resource | Action | HTTP | Auth | Call path | Summary |
| --- | --- | --- | --- | --- | --- |
| `games.backend.games.catalog` | `list` | `GET /backend/v3/api/games` | dual-token | `games.backend.games.catalog.list` | - |
| `rooms.backend.games.rooms` | `list` | `GET /backend/v3/api/games/rooms` | dual-token | `rooms.backend.games.rooms.list` | - |
| `rooms.backend.games.rooms` | `retrieve` | `GET /backend/v3/api/games/rooms/{roomId}` | dual-token | `rooms.backend.games.rooms.retrieve` | - |
| `rooms.backend.games.rooms.seats` | `list` | `GET /backend/v3/api/games/rooms/{roomId}/seats` | dual-token | `rooms.backend.games.rooms.seats.list` | - |
| `rooms.backend.games.rooms` | `forceClose` | `POST /backend/v3/api/games/rooms/{roomId}/force_close` | dual-token | `rooms.backend.games.rooms.forceClose` | - |

### Language Packages

| Language | Package | Install | Workspace | Status |
| --- | --- | --- | --- | --- |
| TypeScript | `@sdkwork/gameengine-backend-sdk` | `npm install @sdkwork/gameengine-backend-sdk` | `sdkwork-gameengine-backend-sdk-typescript` | materialized |

### Dependency SDKs

| Dependency workspace | Role | API authority | API prefix | Packages |
| --- | --- | --- | --- | --- |
| `sdkwork-iam-backend-sdk` | appbase-identity-and-session-capability | `sdkwork-iam-backend-api` | `/backend/v3/api` | typescript: @sdkwork/iam-backend-sdk |

### Agent And Machine Entrypoints

- [AGENTS.md](AGENTS.md) — agent integration guide
- [sdk-capabilities.json](sdk-capabilities.json) — machine-readable capability index
- [gameengine-backend-sdk-integration/SKILL.md](skills/gameengine-backend-sdk-integration/SKILL.md) — integration skill (declared in [skills/README.md](skills/README.md))
- Generated language READMEs: `sdkwork-gameengine-backend-sdk-typescript/generated/server-openapi/README.md`

### Regenerate And Verify

Run from the repository root:

```bash
node ../sdkwork-specs/tools/sync-sdk-docs.mjs --repo .
node ../sdkwork-specs/tools/check-sdk-docs-standard.mjs --repo .
```

### License

`AGPL-3.0-or-later` — see repository [LICENSE](../../LICENSE).
<!-- sdkwork:sdk-docs:end -->
