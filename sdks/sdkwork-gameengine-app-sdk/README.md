# sdkwork-gameengine-app-sdk

Generated TypeScript app-api client family for the games catalog and health surfaces.

Run `pnpm sdk:generate` from the repository root after changing OpenAPI authorities.

<!-- sdkwork:sdk-docs:start -->
<!-- sdkwork-docs:hash=e56470cbe624280a651056f11e4e89f0585013c1e79b7bb47f40790d7d10be39 template=1 -->
## SDK Capability Reference (Generated)

> Generated from `sdk-manifest.json`, `specs/component.spec.json`, and the family OpenAPI contract by `sdkwork-specs/tools/sync-sdk-docs.mjs`. Do not edit this block by hand; run the sync command after regenerating the SDK.

### Contract

| Fact | Value |
| --- | --- |
| Title | SDKWork Game Engine App API SDK |
| SDK family | `sdkwork-gameengine-app-sdk` |
| SDK owner | `sdkwork-gameengine` |
| API authority | `sdkwork-gameengine-app-api` |
| Surface | `app-api` |
| API prefix | `/app/v3/api` |
| Protocol | `http-openapi` |
| Auth | dual-token |
| Primary client | `SdkworkGameengineAppClient` |
| License | `AGPL-3.0-or-later` |

### Resource Operations

| Resource | Action | HTTP | Auth | Call path | Summary |
| --- | --- | --- | --- | --- | --- |
| `health.games.health` | `retrieve` | `GET /app/v3/api/games/health` | dual-token | `health.games.health.retrieve` | - |
| `health.games.ready` | `retrieve` | `GET /app/v3/api/games/ready` | dual-token | `health.games.ready.retrieve` | - |
| `games.catalog` | `list` | `GET /app/v3/api/games` | dual-token | `games.catalog.list` | - |
| `games.catalog` | `retrieve` | `GET /app/v3/api/games/{gameId}` | dual-token | `games.catalog.retrieve` | - |
| `leaderboard.games.leaderboard` | `list` | `GET /app/v3/api/games/leaderboard` | dual-token | `leaderboard.games.leaderboard.list` | - |
| `leaderboard.games.leaderboard.me` | `retrieve` | `GET /app/v3/api/games/leaderboard/me` | dual-token | `leaderboard.games.leaderboard.me.retrieve` | - |
| `rooms.games.rooms` | `list` | `GET /app/v3/api/games/rooms` | dual-token | `rooms.games.rooms.list` | - |
| `rooms.games.rooms` | `create` | `POST /app/v3/api/games/rooms` | dual-token | `rooms.games.rooms.create` | - |
| `rooms.games.rooms` | `retrieve` | `GET /app/v3/api/games/rooms/{roomId}` | dual-token | `rooms.games.rooms.retrieve` | - |
| `rooms.games.rooms.seats` | `list` | `GET /app/v3/api/games/rooms/{roomId}/seats` | dual-token | `rooms.games.rooms.seats.list` | - |
| `rooms.games.rooms` | `join` | `POST /app/v3/api/games/rooms/{roomId}/join` | dual-token | `rooms.games.rooms.join` | - |
| `rooms.games.rooms` | `leave` | `POST /app/v3/api/games/rooms/{roomId}/leave` | dual-token | `rooms.games.rooms.leave` | - |
| `rooms.games.rooms` | `ready` | `POST /app/v3/api/games/rooms/{roomId}/ready` | dual-token | `rooms.games.rooms.ready` | - |
| `rooms.games.rooms` | `start` | `POST /app/v3/api/games/rooms/{roomId}/start` | dual-token | `rooms.games.rooms.start` | - |
| `rooms.games.rooms` | `close` | `POST /app/v3/api/games/rooms/{roomId}/close` | dual-token | `rooms.games.rooms.close` | - |

### Language Packages

| Language | Package | Install | Workspace | Status |
| --- | --- | --- | --- | --- |
| TypeScript | `@sdkwork/gameengine-app-sdk` | `npm install @sdkwork/gameengine-app-sdk` | `sdkwork-gameengine-app-sdk-typescript` | materialized |

### Dependency SDKs

| Dependency workspace | Role | API authority | API prefix | Packages |
| --- | --- | --- | --- | --- |
| `sdkwork-iam-app-sdk` | appbase-identity-and-session-capability | `sdkwork-iam-app-api` | `/app/v3/api` | typescript: @sdkwork/iam-app-sdk |

### Agent And Machine Entrypoints

- [AGENTS.md](AGENTS.md) — agent integration guide
- [sdk-capabilities.json](sdk-capabilities.json) — machine-readable capability index
- [gameengine-app-sdk-integration/SKILL.md](skills/gameengine-app-sdk-integration/SKILL.md) — integration skill (declared in [skills/README.md](skills/README.md))
- Generated language READMEs: `sdkwork-gameengine-app-sdk-typescript/generated/server-openapi/README.md`

### Regenerate And Verify

Run from the repository root:

```bash
node ../sdkwork-specs/tools/sync-sdk-docs.mjs --repo .
node ../sdkwork-specs/tools/check-sdk-docs-standard.mjs --repo .
```

### License

`AGPL-3.0-or-later` — see repository [LICENSE](../../LICENSE).
<!-- sdkwork:sdk-docs:end -->
