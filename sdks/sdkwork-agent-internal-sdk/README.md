# SDKWork Agent Internal SDK

`sdkwork-agent-internal-sdk` is the application-ingress internal SDK family for the agent runtime domain.

| Field | Value |
| --- | --- |
| SDK family | `sdkwork-agent-internal-sdk` |
| API authority | `sdkwork-agent-internal-api` |
| API prefix | `/internal/v3/api` |
| TypeScript package | `@sdkwork/agent-internal-sdk` |
| SDK generator type | `custom` |
| Audience | Kernel UI, embedded consoles, trusted in-app automation |

Authoring OpenAPI: `apis/internal-api/intelligence/sdkwork-agent-internal-api.openapi.yaml`  
Materialized authority: `openapi/sdkwork-agent-internal-api.openapi.yaml`  
Derived generator input: `openapi/sdkwork-agent-internal-api.sdkgen.yaml`

Generated TypeScript transport output belongs under
`sdkwork-agent-internal-sdk-typescript/generated/server-openapi`.

## Generate

Run from repository root:

```powershell
node .\sdks\materialize-agent-internal-api-openapi.mjs
node .\sdks\workspace-agent-sdkgen.mjs --family internal --mode dry-run
node .\sdks\workspace-agent-sdkgen.mjs --family internal --mode apply
```

The generator command uses:

```text
--standard-profile sdkwork-v3
--api-prefix /internal/v3/api
--package-name @sdkwork/agent-internal-sdk
```

Canonical generator entrypoint: `..\sdkwork-sdk-generator\bin\sdkgen.js`

## Consume

Kernel UI and trusted in-app automation should consume `@sdkwork/agent-internal-sdk`
or approved service facades built on it. Canonical runtime paths are
`/internal/v3/api/intelligence/runtime/*` on `application.public-ingress`.

## SDKWork Documentation Contract

Domain: intelligence  
Capability: agent-internal-sdk  
Surface: internal-api

<!-- sdkwork:sdk-docs:start -->
<!-- sdkwork-docs:hash=6cd0ae5da75e10f3801e49749870366ad4d72374841257f753b79f01db0f3625 template=1 -->
## SDK Capability Reference (Generated)

> Generated from `sdk-manifest.json`, `specs/component.spec.json`, and the family OpenAPI contract by `sdkwork-specs/tools/sync-sdk-docs.mjs`. Do not edit this block by hand; run the sync command after regenerating the SDK.

### Contract

| Fact | Value |
| --- | --- |
| Title | SDKWork Agent Internal API |
| SDK family | `sdkwork-agent-internal-sdk` |
| SDK owner | `sdkwork-kernel` |
| API authority | `sdkwork-agent-internal-api` |
| Surface | `internal-api` |
| API prefix | `/internal/v3/api` |
| Protocol | `http-openapi` |
| Auth | ingress-token |
| Primary client | `SdkworkCustomClient` |
| License | `AGPL-3.0-or-later` |

### Resource Operations

| Resource | Action | HTTP | Auth | Call path | Summary |
| --- | --- | --- | --- | --- | --- |
| `intelligence.runtime.manifest` | `get` | `GET /internal/v3/api/intelligence/runtime/manifest` | ingress-token | `intelligence.runtime.manifest.get` | Load runtime capability manifest |
| `intelligence.runtime.health` | `get` | `GET /internal/v3/api/intelligence/runtime/health` | ingress-token | `intelligence.runtime.health.get` | Runtime liveness and readiness probe |
| `intelligence.runtime.diagnostics` | `get` | `GET /internal/v3/api/intelligence/runtime/diagnostics` | ingress-token | `intelligence.runtime.diagnostics.get` | Load runtime diagnostics report |
| `intelligence.runtime.snapshot` | `load` | `GET /internal/v3/api/intelligence/runtime/snapshot` | ingress-token | `intelligence.runtime.snapshot.load` | Load runtime aggregate snapshot |
| `intelligence.runtime.permissions` | `decide` | `POST /internal/v3/api/intelligence/runtime/permissions/{permissionRequestId}` | ingress-token | `intelligence.runtime.permissions.decide` | Decide a permission request |
| `intelligence.runtime.sessions` | `list` | `GET /internal/v3/api/intelligence/runtime/sessions` | ingress-token | `intelligence.runtime.sessions.list` | List runtime sessions |
| `intelligence.runtime.sessions` | `create` | `POST /internal/v3/api/intelligence/runtime/sessions` | ingress-token | `intelligence.runtime.sessions.create` | Create a runtime session |
| `intelligence.runtime.sessions` | `retrieve` | `GET /internal/v3/api/intelligence/runtime/sessions/{sessionId}` | ingress-token | `intelligence.runtime.sessions.retrieve` | Retrieve a runtime session |
| `intelligence.runtime.sessions` | `delete` | `DELETE /internal/v3/api/intelligence/runtime/sessions/{sessionId}` | ingress-token | `intelligence.runtime.sessions.delete` | Delete a runtime session |
| `intelligence.runtime.sessions` | `close` | `POST /internal/v3/api/intelligence/runtime/sessions/{sessionId}/close` | ingress-token | `intelligence.runtime.sessions.close` | Close a runtime session |
| `intelligence.runtime.sessions.messages` | `list` | `GET /internal/v3/api/intelligence/runtime/sessions/{sessionId}/messages` | ingress-token | `intelligence.runtime.sessions.messages.list` | List session messages |
| `intelligence.runtime.sessions.messages` | `send` | `POST /internal/v3/api/intelligence/runtime/sessions/{sessionId}/messages` | ingress-token | `intelligence.runtime.sessions.messages.send` | Send a session message |
| `intelligence.runtime.sessions.tasks` | `list` | `GET /internal/v3/api/intelligence/runtime/sessions/{sessionId}/tasks` | ingress-token | `intelligence.runtime.sessions.tasks.list` | List session tasks |
| `intelligence.runtime.sessions.tasks` | `submit` | `POST /internal/v3/api/intelligence/runtime/sessions/{sessionId}/tasks` | ingress-token | `intelligence.runtime.sessions.tasks.submit` | Submit a session task |
| `intelligence.runtime.tasks` | `retrieve` | `GET /internal/v3/api/intelligence/runtime/tasks/{taskId}` | ingress-token | `intelligence.runtime.tasks.retrieve` | Retrieve a task |
| `intelligence.runtime.runs` | `retrieve` | `GET /internal/v3/api/intelligence/runtime/runs/{runId}` | ingress-token | `intelligence.runtime.runs.retrieve` | Retrieve a runtime task run |
| `intelligence.runtime.runs` | `pause` | `POST /internal/v3/api/intelligence/runtime/runs/{runId}/pause` | ingress-token | `intelligence.runtime.runs.pause` | Pause a runtime task run |
| `intelligence.runtime.runs` | `resume` | `POST /internal/v3/api/intelligence/runtime/runs/{runId}/resume` | ingress-token | `intelligence.runtime.runs.resume` | Resume a paused runtime task run |
| `intelligence.runtime.runs` | `cancel` | `POST /internal/v3/api/intelligence/runtime/runs/{runId}/cancel` | ingress-token | `intelligence.runtime.runs.cancel` | Cancel a runtime task run |
| `intelligence.runtime.tasks` | `cancel` | `POST /internal/v3/api/intelligence/runtime/tasks/{taskId}/cancel` | ingress-token | `intelligence.runtime.tasks.cancel` | Cancel a task |
| `intelligence.runtime.tasks` | `retry` | `POST /internal/v3/api/intelligence/runtime/tasks/{taskId}/retry` | ingress-token | `intelligence.runtime.tasks.retry` | Retry a failed or cancelled task |
| `intelligence.runtime.models` | `list` | `GET /internal/v3/api/intelligence/runtime/models` | ingress-token | `intelligence.runtime.models.list` | List available models |
| `intelligence.runtime.sessions.model` | `invoke` | `POST /internal/v3/api/intelligence/runtime/sessions/{sessionId}/model/invoke` | ingress-token | `intelligence.runtime.sessions.model.invoke` | Invoke a model for a session |
| `intelligence.runtime.sessions.model` | `stream` | `POST /internal/v3/api/intelligence/runtime/sessions/{sessionId}/model/stream` | ingress-token | `intelligence.runtime.sessions.model.stream` | Stream a model response via SSE |
| `intelligence.runtime.sessions.model` | `cancel` | `POST /internal/v3/api/intelligence/runtime/sessions/{sessionId}/model/cancel` | ingress-token | `intelligence.runtime.sessions.model.cancel` | Cancel an in-flight model invocation |
| `intelligence.runtime.sessions.tools` | `list` | `GET /internal/v3/api/intelligence/runtime/sessions/{sessionId}/tools` | ingress-token | `intelligence.runtime.sessions.tools.list` | List session tools |
| `intelligence.runtime.sessions.tools` | `execute` | `POST /internal/v3/api/intelligence/runtime/sessions/{sessionId}/tools/{toolName}/execute` | ingress-token | `intelligence.runtime.sessions.tools.execute` | Execute a tool for a session |
| `intelligence.runtime.sessions.events` | `stream` | `GET /internal/v3/api/intelligence/runtime/sessions/{sessionId}/events/stream` | ingress-token | `intelligence.runtime.sessions.events.stream` | Stream session events |

### Language Packages

| Language | Package | Install | Workspace | Status |
| --- | --- | --- | --- | --- |
| TypeScript | `@sdkwork/agent-internal-sdk` | `npm install @sdkwork/agent-internal-sdk` | `sdkwork-agent-internal-sdk-typescript` | materialized |

### Dependency SDKs

No dependency SDKs declared (`sdkDependencies: []`).

### Agent And Machine Entrypoints

- [AGENTS.md](AGENTS.md) — agent integration guide
- [sdk-capabilities.json](sdk-capabilities.json) — machine-readable capability index
- [agent-internal-sdk-integration/SKILL.md](skills/agent-internal-sdk-integration/SKILL.md) — integration skill (declared in [skills/README.md](skills/README.md))
- Generated language READMEs: `sdkwork-agent-internal-sdk-typescript/generated/server-openapi/README.md`

### Regenerate And Verify

Run from the repository root:

```bash
node ../sdkwork-specs/tools/sync-sdk-docs.mjs --repo .
node ../sdkwork-specs/tools/check-sdk-docs-standard.mjs --repo .
```

### License

`AGPL-3.0-or-later` — see repository [LICENSE](../../LICENSE).
<!-- sdkwork:sdk-docs:end -->
