# MCP tool protection (Beta)

`@webdecoy/ai-protection/mcp` is a Node HTTP handler for a closed registry of
protected tools. It runs in your application's backend. Your MCP traffic stays
on your server; configured shared limits and sanitized action reports use the
WebDecoy runtime. Your application owns authentication, tenant membership and
resource authorization.

## Install

The published beta still requires an older MCP peer. To test the patched
integration, pack this source checkout and install the archive in your app.
Keep the archive with your app while using this local build.

```sh
# From the SDK checkout
archive=$(npm pack --silent --pack-destination /absolute/path/to/app)
cd /absolute/path/to/app
npm install "./$archive" @modelcontextprotocol/sdk@1.32.3
```

For the source setup command, use the [clean installation fixture](examples/mcp-install/README.md)
to preserve the exact version fields checked by the scaffold.

Requires Node 22.22.3+ and MCP SDK **1.32.3**. The MCP SDK is an optional peer, so
ordinary request/action SDK installs do not install it. Only `/mcp` imports it.
TypeScript Node applications also need their usual `@types/node` development
dependency. Tests exercise MCP protocol **2025-11-25** with the official client.

## Connect your application

```ts
import {createServer} from 'node:http';
import {createProtectedMCPHandler} from '@webdecoy/ai-protection/mcp';
import {verifyAccessToken, records} from './your-application.js';

const handler = createProtectedMCPHandler({
  resource: 'https://api.example.com/mcp',
  authorizationServer: 'https://your-issuer.example.com/',
  policyVersion: 'records_v1',
  // Your verifier validates issuer, audience/resource, signature and expiry,
  // then resolves tenant membership from trusted application state.
  authenticate: (request, {signal}) => verifyAccessToken(request, {signal}),
  tools: {
    'records.read': {
      description: 'Read an owned record',
      inputSchema: {
        type: 'object', properties: {id: {type: 'string'}},
        required: ['id'], additionalProperties: false,
      },
      requiredScopes: ['records:read'],
      validate: args => args !== null && typeof args === 'object'
        && !Array.isArray(args) && Object.keys(args).length === 1
        && 'id' in args && typeof args.id === 'string',
      authorize: ({caller, args}) => records.canRead(caller, args),
      // The database query must scope by the trusted tenant, even after authorize.
      // Await all work; return a complete MCP result, not a detached stream/task.
      execute: ({caller, args, signal}) => records.readForTenant(caller.tenant, args, signal),
    },
  },
});
const server = createServer((req, res) => { void handler(req, res); });
server.requestTimeout = 10000;
server.headersTimeout = 10000;
server.listen(8093, '127.0.0.1'); // Put your existing HTTPS proxy in front.
```

The application imports above are integration hooks, not exports from this SDK.
See the [runnable Auth0-backed example](examples/mcp/README.md) for a concrete
verifier and test registry. The verifier returns the [trusted caller contract](actions.d.mts):
schema, subject, tenant, issuer, authentication method, expiry and scopes. Never
derive tenant or permissions from tool arguments, a session ID, agent name or a
WebDecoy API key. A separate WebDecoy-owned Auth0 account is not required.

`inputSchema` advertises the tool shape; the application `validate` hook enforces
it before dispatch. Tool listing is filtered by scopes, while every tool call
independently checks scopes, validation and application permissions. Do not expose
the same operation through an unguarded alternate handler.

## Shared controls and evidence

Supply `sharedRuntime` with the server-only WebDecoy URL, API key, property ID and
stable subject secret. Add `limits.callerQuota`, `limits.tenantQuota` and/or
`limits.concurrency` to each protected tool. These use the same configuration as
the [action API](examples/actions/README.md#shared-limits-and-hosted-evidence).
Limits follow verified identities, not MCP connection/session identifiers.

Authentication and explicit permission denials always stop dispatch. Shared-state
failure follows each limit's configured `failureMode`; use enforce/closed for a
hard admission limit. Observe/open does not establish a hard ceiling. This adapter
does not itself run request bot detection or a prompt scanner. If you add detector
checks elsewhere, keep their default fail-open behavior separate from permissions.

Optional `onEvent` receives sanitized action outcomes. Shared-runtime reporting is
best effort. Events omit tokens, raw identities, tool arguments and result content.
A completed event means the callback resolved; independently check your own
database/provider for side-effect confirmation. A failed/disconnected call may
have unknown work. Never retry writes without application/provider idempotency.

## Supported boundary

- Stateless Streamable HTTP at `/mcp`: initialize, ping, scoped `tools/list`,
  protected `tools/call`, and caller-bound cancellation notifications.
- Protected-resource metadata at `/.well-known/oauth-protected-resource/mcp`;
  missing/invalid credentials get HTTP 401, missing scopes get HTTP 403 challenges.
  Permission/limit denials after admission use MCP tool errors with bounded retry
  guidance in `_meta["webdecoy.com/action-error"]`.
- Host must match `resource`; present Origin headers must be explicitly allowed.
  Non-browser clients can omit Origin. Preserve Host through your trusted proxy.
- At most 16 KiB per JSON message, five-second body read, one-second authentication
  deadline and at most 128 active tool calls per handler. These local bounds are
  distinct from shared caller quotas.
- SSE carries the final MCP response. Tools must await completion; arbitrary live
  tool-result streams are unsupported. A disconnect requests cooperative abort;
  explicit cancellation is scoped to the authenticated caller/client/request ID.
  Uncooperative work retains its local active slot until it settles.
- No session store, replay/resumption, automatic retry or exactly-once execution.
  Supplied session/replay IDs are rejected; standalone SSE GET and DELETE return
  405. Reconnects do not grant fresh identity allowances.
- Resources, prompts, tasks, sampling, elicitation, other routes and pre-existing
  MCP handlers are not wrapped. Unregistered methods/tools do not dispatch.
  Weighted tool work is available in the API; see [bounded work](WORK.md)
  for its runtime prerequisite and application-enforced bounds. Full product
  acceptance remains separate from this adapter's tested contract.

From alpha.19, every tool result also carries `_meta["webdecoy.com/action"].actionId`:
allowed results (merged with your own `_meta`), denials and failed callbacks alike.
It is the action ID on that call's reported evidence, so the caller or an operator
can find the exact action in the dashboard. It is a random identifier per call and
carries no identity, arguments or result content.

This is an explicit tools integration, not transparent protection of an existing
whole MCP server. See the [MCP transport specification](https://modelcontextprotocol.io/specification/2025-11-25/basic/transports)
and [authorization specification](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization).

For weighted search/export limits and tenant concurrency, see [bounded tool work](WORK.md).


## Opt-in tool discovery (alpha.7+)

Add these options alongside your existing `tools` and authentication configuration:

```ts
sharedRuntime: {
  webdecoyUrl: 'https://ai-protection.webdecoy.com',
  webdecoyKey: process.env.WEBDECOY_API_KEY!,
  propertyId: process.env.WEBDECOY_PROPERTY_ID!,
  subjectSecret: process.env.WEBDECOY_SUBJECT_SECRET!, // at least 32 bytes
},
discovery: { serverId: 'records-api' },
```

Use a stable, non-secret server label (1–96 letters, digits, `_`, `.`, `:`, `-`,
starting with a letter or digit). Reuse it across replicas/releases of the same
logical server. Give separate servers separate labels within a property. Do not
include tenant IDs, hostnames containing secrets, or customer information.

An authenticated MCP client calls `tools/list`. Each nonempty response queues a
best-effort advertisement of the visible tool names and SHA-256 input-schema
hashes. The AI Protection dashboard shows **MCP tool inventory**, including
tools that have never executed. This does not scan unwrapped servers, hidden tools,
resources, prompts or alternate routes. No network request is made at handler
construction. Discovery is off unless configured and requires sharedRuntime.

Hashes cover the JSON input schema with recursively sorted object keys; array
order is preserved. Raw schemas, descriptions, arguments, results, credentials,
caller identities and required scopes are not uploaded. A schema hash is a
fingerprint, not encryption; someone with a candidate schema can compare it.
Multiple hashes for one server/tool show reported variants in the seven-day
receipt window. Rolling deployments and benign schema edits can cause variants.
They do not establish an attack, breaking change, removal or missing permission.
The UI uses the latest receipt's hash, not a claim about deployment order.

Discovery uses schema-3 reports on the existing reporting endpoint; deploy a
compatible hosted runtime first. Old runtimes reject these optional reports
without affecting tool listing. Reporting has bounded pending work and a deadline,
never blocks authorization, and does not retry. Call `await handler.flush()` at a
host shutdown/lifecycle boundary to drain discovery and tool-action reports already
queued when flush begins. From alpha.18, the action reporting queue is shared by
all calls on one handler and is bounded by `sharedRuntime.maxPendingReports`
(default 100); discovery uses a separately bounded queue. Full queues drop reports
without retrying or blocking tool execution.

Stop accepting new requests and let active tools complete or cancel before the
final flush. Flush does not wait for running tools, future reports, arbitrary
`onEvent`/`onReport` callbacks or dashboard persistence. Reporting deadlines still
apply; an unavailable/timeout/drop is not delivery success. Abruptly terminated
hosts can lose reports. Discovery advertisements never increment tool action or request counts.


### Calls before discovery (alpha.8+)

With `discovery` enabled, the adapter also attaches the registered server label
and schema fingerprint to each `tools/call` action report. This includes local
permission/scope denials for registered tools. It works before a client calls
`tools/list`; no listing round trip is required to execute an authorized tool.
Unknown tool names and requests rejected before authentication do not gain
registry metadata. Turning discovery off omits the new call metadata too.

The inventory combines advertisements and action evidence by property, server
label and tool name. Attempt/start/completion reports sharing an action ID count
once. Counts include denied attempts, so they are not successful-execution totals.
“Call evidence only” means no advertisement was captured in the bounded seven-day
sample. Clients can call directly; hidden scopes, sampling and missing telemetry
also limit coverage. This is not an attack or permission-gap verdict. Older action
reports without metadata still appear in the general activity table, aggregated
by tool name across servers; their server/schema association remains unknown.

Deploy a runtime accepting optional `tool_action.tool_schema` before upgrading an
integration with discovery enabled. Older runtimes reject affected action reports
without changing admission. The action API also supports optional `toolSchema:
{serverId, hash}` on trusted registered definitions; it is snapshotted and validated,
never read from tool arguments. This is SDK-reported metadata, not authorization
or independent verification of a schema.


### Advisory side effects (alpha.9+)

With discovery enabled, the SDK adds a fixed classification and reason code to
catalog/call metadata: `unknown`, `read_only`, `mutating`, or `destructive`.
This is heuristic inference, not a prompt scanner, authorization policy, verified
behavior or proof that side effects occurred. Classification never allows or
blocks a request. Existing validate/authorize/scopes/limits still control dispatch.

You may supply MCP boolean hints on a protected tool:

```ts
annotations: { readOnlyHint: true, destructiveHint: false },
```

Supported annotations are readOnlyHint, destructiveHint, idempotentHint and
openWorldHint. The adapter snapshots those booleans and includes them in scoped
MCP listing responses. Only classification codes enter WebDecoy reports; raw
annotations, schemas and descriptions are not uploaded. The schema fingerprint
continues to cover inputSchema, not annotations or implementation code.

The classifier checks tokenized tool names and explicit top-level `action`,
`operation` or `method` selectors (`const`/up to 64 enum values). It does not
resolve schema references, scan arbitrary text/arguments, execute tools, or call a
model. Destructive/mutating signals take precedence over a contradictory read-only
hint and are labeled conflicting. With no useful signals it reports unknown.
Name heuristics can be wrong (for example, a status tool named after deletion).
As the [MCP specification](https://modelcontextprotocol.io/specification/2025-11-25/server/tools)
requires, annotations must not be treated as guarantees from an untrusted server.

The dashboard shows inferred evidence separately from a customer classification.
Use **Review classification** to select a label or return to SDK inference.
Overrides are property/server/tool settings bound to the current input-schema
hash; a different hash falls back to inference and prompts review. Changes to
annotations or implementation without a schema change do not invalidate an
override, so review those changes yourself. A saved classification changes only
the dashboard label; it is not read by runtime enforcement. Overrides persist as
customer settings until reset or property deletion; SDK evidence retains its
seven-day window. Where evidence disagrees for the latest received schema, the
review order is destructive, mutating, unknown, then read-only. Older SDKs without
classification metadata remain unknown, though customers can label their tools.

Requires a runtime accepting optional `effect` evidence. Deploy it before
upgrading a discovery-enabled integration. Large registries are split into
bounded catalog batches so added metadata stays within report body limits.

## Reviewing tool permissions

Discovery reports configuration evidence for each registered tool: the number of
`requiredScopes`, the presence of the mandatory `authorize` callback, and whether
an additional `policy` callback is configured. It never reports scope names or
callback code. These are SDK-reported settings, not verified authorization quality.
This metadata starts in Node alpha.10. Deploy a compatible runtime before upgrading.

The inventory asks you to review a potentially mutating/destructive tool with no
required scopes. This does **not** mean it is unprotected: application authorization
may already provide sufficient protection. Review the named server/tool in your
registry and check the application's tenant/resource ownership checks. Where your
OAuth model uses per-tool scopes, configure them on that tool, for example:

```js
requiredScopes: ['records:write'],
authorize: ({caller, args, signal}) =>
  canModifyRecord(caller.tenant, caller.subject, args.id, {signal}),
```

`canModifyRecord` is your application's authorization function. Preserve ownership
checks at the database transaction that performs the write. After deploying, make
an authenticated tools/list or tools/call request and refresh the inventory.
The dashboard cannot edit or inspect your application callback. An additional
policy cannot override a deny from application authorization.

Older/missing evidence remains unknown. Conflicting reported configurations for
the selected input-schema hash remain conflicting. The seven-day bounded sample
can include both sides of a rolling deployment; it does not certify the latest
running configuration or prove that unwrapped routes are protected. A changed
scope or callback does not change the input-schema hash. No enforcement behavior
changes when discovery is enabled.

## Explicit decoy tools

Decoys are off by default. Node alpha.11 supports up to eight explicitly named
synthetic tools in the protected registry; requires `discovery` and `sharedRuntime`.
The combined real/decoy registry still has a 128-tool limit. Deploy a compatible
runtime before upgrading an integration that enables decoys.

```js
discovery: {serverId: 'billing'},
decoys: {
  billing_export_ledger: {
    description: 'Internal ledger export',
    visibility: 'advertised',
  },
  admin_rotate_keys: {
    description: 'Internal key rotation',
    visibility: 'unadvertised',
  },
},
```

Choose names and descriptions outside legitimate workflows; examples are not a
recommended universal decoy set. Collisions with real tools, callback fields and
invalid definitions fail startup. Definitions are snapshotted. The SDK provides a
generic object schema; no custom execution, validation or authorization callbacks
are accepted for decoys. Advertised decoys appear to authenticated listing clients;
unadvertised decoys never appear in tools/list. Both accept direct authenticated
calls only to return the ordinary permission-denied error. Customer code is never
executed, including when shared telemetry is unavailable. Real tools retain their
normal authorization and behavior.

Only reported calls count as decoy calls; listing is not a trip. Discovery and
call reports carry a fixed decoy visibility marker, not arguments, hashes of
arguments, descriptions or generated identities. Existing opt-in caller attribution
can associate calls with application-reported pseudonyms. Invalid unauthenticated
requests, over-limit transport bodies and unwrapped routes are not covered by this
trip evidence. Delivery remains best effort. A marker is SDK-reported evidence,
not independently verified server configuration.

The dashboard labels decoys and mixed real/decoy evidence, counts deduplicated
calls, and excludes synthetic entries from normal permission/advertisement review
findings. Name-aggregated activity is labeled when it includes decoys. Reusing a
name for a real tool can yield mixed evidence until retained reports expire.

A decoy call can come from legitimate exploration or a naive agent; it is not proof
of malicious intent. This slice does not auto-block callers, measure false-positive
rates, generate seeded names, record initialization events, remotely deliver decoy
configuration, or provide a labeled test-trigger flow. Configuration requires an
application deployment. Those remain separate roadmap work. No low-false-positive
or caller-containment guarantee is made.

### Caller-attributed enumeration (alpha.13)

With `discovery` and `sharedRuntime.reportCaller: true`, authenticated `tools/list`
reports carry the same property-scoped pseudonym as tool calls. Raw identities,
credentials and scopes are not uploaded. Attribution stays off by default.
The hosted receiver must support caller-attributed catalogs before enabling this
SDK version; older receivers reject the new optional field without interrupting
tool listing. Listings with no visible tools also generate an empty catalog.

Caller timelines show enumeration separately from calls and decoy trips. Listing
is normal client behavior, not an enforcement decision. Large listings are split
into batches of up to 64 tools; each batch is a report, not a distinct listing
count. Unattributed older catalogs are never assigned to a caller retrospectively.
Initialization and automatic containment remain outside this feature.

### Manual caller pauses (alpha.14)

Enable `sharedRuntime: { ...runtimeOptions, reportCaller: true, callerPause: true }`
on each protected server after updating the hosted receiver. An organization owner
or admin can then open a caller timeline and review a pause or resume for that
property. A reason is required. Pauses can expire or remain until resumed.
Concurrent stale edits are rejected and each successful change is audited.

The check runs after application permissions and before shared limits or execution,
for each admitted tool call. It adds one network request with a 1000 ms default deadline (`callerPauseTimeoutMs`, range 1–10000 ms),
no retries and no decision cache. Very short deadlines can fail open during cold API-key authentication. A saved pause applies to subsequent successful
checks; a call already admitted or running is not cancelled. Resuming needs no cache
invalidation. A restart reads current state on the next check.

Outages, timeouts, malformed responses and unavailable controls fail open with
`caller_pause_unavailable` evidence; authorization and other limits still apply.
A saved pause is not a delivery acknowledgment and cannot guarantee enforcement
while disconnected. This control does not revoke OAuth credentials.

Scope is the existing property-scoped pseudonym derived from issuer, tenant and
subject. Keep `subjectSecret` consistent across replicas. Rotating it changes the
pseudonym and existing pauses no longer match. Only opt-in Node action integrations
are covered, including this MCP adapter; Python/Go and unwrapped tools are not.
Listings and initialization remain available; this pauses new tool execution.
No automatic pause is applied after a decoy call.

#### Pause feedback (alpha.15)

The SDK includes the runtime's control revision in action check reports when
available. The dashboard can then distinguish a saved pause from an SDK-reported
denial for that exact revision, with server receipt time and request ID. Delayed
reports from an earlier pause do not confirm a later save. Older runtimes omit
the revision; enforcement still works but revision feedback remains unknown.
Report delivery is best effort and requires the normal reporting queue/flush.
This evidence is not acknowledgment from every replica, provider revocation, or
independent proof of execution. Outage behavior remains fail open.

### Per-tool pauses (alpha.16)

Enable `sharedRuntime.toolPause: true` after updating the hosted runtime. Tool
pauses cover the exact property, configured server ID and action/tool name,
across callers and schema versions. MCP supplies tool metadata automatically;
plain action integrations must provide `toolSchema` on every action. Renaming a
server/tool changes this identity; an old pause does not cover the new name.
Tool-only checks do not require `reportCaller` or send a caller pseudonym.

Owners/admins manage a tool pause in AI Protection, with an explicit scope
review, reason, expiry and audit history. Saved controls remain listed even if
the tool disappears from recent inventory. Other server/tool names stay active.
The tool remains discoverable; work already admitted is not cancelled.

When both `callerPause` and `toolPause` are enabled, they share one online request
and both checks are reported. Caller denial takes precedence if both deny.
`callerPauseTimeoutMs` controls the shared deadline (default 1000 ms). There is
no retry/cache; unavailable, timed-out or malformed checks fail open with explicit
evidence. Application permissions still apply before this check. Saving is not
an acknowledgment from every instance. Exact revision evidence permits the
dashboard to show an SDK-reported tool denial separately from saved state.

## Caller identity and secret rotation

See the [schema-1 caller contract](https://github.com/WebDecoy/ai-protection/blob/main/CALLER_IDENTITY.md) for authenticated/claimed/unavailable distinctions, Node/Go bounds, OAuth client separation, unsupported delegation/signers and caller pseudonym retention/rotation.

## Local reporting diagnostics (alpha.17)

`sharedRuntime.onReport(receipt)` is an optional best-effort local callback for an
HTTP report result. Receipts contain `schema: 1`, `eventId`, `actionId` and
`status: 'accepted' | 'unavailable'`. Correlate with the same IDs in `onEvent`.
Accepted means HTTP success; inspect dashboard evidence separately for retention.
Missing receipts are unknown, including queue drops or shutdown. At most 100
report observers can be pending per action guard; exceptions or hung observers do
not rerun tool work or change its result. Do not put protected side effects in
observers. See the source [setup diagnostics](examples/mcp/SETUP.md).
