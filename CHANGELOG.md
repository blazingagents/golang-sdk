# Changelog

## 0.15.0 (2026-11-29)

### Changed

- The SDK sends the four Turn operations to `/v1/turns/agents/...`. Chat create, chat resume, the tool approval continuation and generation send these requests, and no method or signature changes.

  | Operation | Was | Now |
  | --- | --- | --- |
  | Chat create | `POST /v1/agents/{agentId}/sessions` | `POST /v1/turns/agents/{agentId}/sessions` |
  | Chat resume and regenerate | `POST /v1/agents/{agentId}/sessions/{sessionId}` | `POST /v1/turns/agents/{agentId}/sessions/{sessionId}` |
  | Tool approval continuation | `POST /v1/agents/{agentId}/sessions/{sessionId}/tool-approvals/continue` | `POST /v1/turns/agents/{agentId}/sessions/{sessionId}/tool-approvals/continue` |
  | Generation | `POST /v1/agents/{agentId}/generation` | `POST /v1/turns/agents/{agentId}/generation` |

  Steering, stopping, forking, reading and deleting a Session stay where they were. This SDK needs a platform that serves the new paths.

## 0.14.0 (2026-11-28)

### Added

- Usage buckets and totals now carry `costUsd` and `unpricedTurnCount`, as `CostUSD` and `UnpricedTurnCount` on `UsageBucket` and `UsageTotals`.

## 0.13.0 (2026-11-21)

The API's shapes now follow one rule per subject, so a list, a record, a retry and a missing record read the same on every resource. Every list returns its records under `data`, and a single record comes back bare. The SDK's methods decode those envelopes into the values they returned before, so only the changes below touch your code.

### Changed

- `MerchantBindings.List` and `MerchantUsageEvents.List` return `*Page[MerchantBinding]` and `*Page[MerchantUsageEvent]`, the page every cursor list returns, with the records in `Data`. `MerchantBindingList`, `MerchantUsageEventList` and their `Bindings` and `Events` fields are gone. `All` is unchanged.

  ```go
  page, err := client.MerchantBindings.List(ctx, ba.ListMerchantBindingsParams{})
  for _, binding := range page.Data { // was page.Bindings
  	fmt.Println(binding.UserID)
  }
  ```

- `DeleteAgentParams.IncludeArtifacts` is `DeleteArtifacts`, the name `DeleteSessionParams` uses.

  ```go
  err := client.Agents.Delete(ctx, agentID, ba.DeleteAgentParams{DeleteArtifacts: true})
  ```

- `CreateTaskParams.IdempotencyKey` and `SubmitTaskParams.IdempotencyKey` are a `string`, where they were a `*string`. The SDK sends the key as the `Idempotency-Key` header, as it does for skills and forks, and sends no header when it is empty. `Tasks.Submit` sends no body.

  ```go
  task, err := client.Tasks.Create(ctx, ba.CreateTaskParams{
  	IdempotencyKey: "nightly-report-v1", // was new("nightly-report-v1")
  	AgentID:        agentID,
  	Name:           "Nightly report",
  	Prompt:         "Summarise yesterday's refunds.",
  })
  ```

- `Agents.Update` and `Workspaces.Update` send `PATCH`, since they change only the fields you send.
- Encoding an `Artifact` writes its ID as `id`, where it wrote `artifactId`, and encoding a `SubmitInputResult` writes `input`, where it wrote `data`. The methods still take an `ArtifactID`.
- A record the path names answers `404 not_found` when it is missing: a provider, a workspace, a skill, the merchant connection, a merchant binding or a merchant usage event. `Sessions.List` answers `404 not_found` for an agent that does not exist, where it returned an empty page. A record a request reaches through another keeps its own code, such as `ErrorCodeProviderNotFound` for an agent's provider on a turn. An MCP connection that `Agents.Create` or `Agents.Update` lists answers `404 mcp_connection_not_found`, and a model its provider does not offer answers `422 model_not_found`, where it answered `400`.

### Added

- `ListArtifactsParams.Limit` sets the page size, from 1 to 100.
- `TenantID` on `Provider`, `ProviderSummary`, `MCPConnection`, `SessionSummary` (which `Session` and `LatestSession` embed), `MerchantConnection` and `MerchantUsageEvent`, like every other record.
- `ErrorCodeMCPConnectionNotFound` (`mcp_connection_not_found`).

### Removed

- The error codes `ErrorCodeSkillNotFound`, `ErrorCodeMerchantConnectionNotFound`, `ErrorCodeMerchantBindingNotFound`, `ErrorCodeMerchantEventNotFound` and `ErrorCodeAgentMCPConnectionNotFound`. Compare with `ErrorCodeNotFound`, or with `ErrorCodeMCPConnectionNotFound` for an agent's MCP connection.

  ```go
  var apiErr *ba.APIError
  if errors.As(err, &apiErr) && apiErr.Code == ba.ErrorCodeNotFound { // was ErrorCodeSkillNotFound
  	// the skill does not exist
  }
  ```

## 0.12.0 (2026-11-21)

### Removed

- `AgentConfig`, the configuration a session or task run saved, no longer has `Metadata`: the API stopped saving the agent's metadata with it. The session and the task run keep their own `Metadata`. For the agent's, read the agent with the task run's `AgentID`, or the agent ID you read the session with.

### Changed

- `Metadata` sent to the API is at most 128 KiB as JSON on every resource that takes it. The API answers a larger value with `validation_failed`.

## 0.11.0 (2026-11-18)

### Added

- `CreateSkillParams.IdempotencyKey`, `UploadSkillParams.IdempotencyKey` and
  `CopySkillParams.IdempotencyKey` set the optional `Idempotency-Key` header of
  `Skills.Create`, `Skills.Upload` and `Skills.Copy`: 1 to 200 characters, sent
  only when not empty. Retrying with the same key and the same request returns
  the Skill the first request created, and for a copy each destination reports
  the copy it already has as created. The same key with a different request
  answers `idempotency_conflict`, and for a copy that destination is `failed`
  with that code. A key belongs to one Agent and lasts as long as its Skill.
  Before, a retry of a create whose answer was lost could answer
  `skill_name_conflict` for the Skill the first request had made.

  ```go
  skill, err := client.Skills.Create(ctx, agentID, ba.CreateSkillParams{
  	Content:        content,
  	IdempotencyKey: "refunds-skill-v1",
  })
  ```

- `ErrorCodeToolApprovalOutdated` (`tool_approval_outdated`). When an agent's
  connections, skills or workspace change while a tool approval waits,
  `Chat.Continue` still answers with a `200` stream, and the approved tool does
  not run. The stream sends a `data-ba-error` event whose `data.code` is this
  code before its `error` chunk, and both carry the same message. Send the
  user's message again. Before, the stream had only an `error` chunk that said
  the agent hit an error during generation.

## 0.10.1 (2026-11-13)

### Fixed

- `ChatStream.WriteTo` now flushes the status and headers to an
  `http.ResponseWriter` before it waits for the first event. A browser's
  `fetch` used to stay pending until the API sent its first frame, so
  `Location` (the new Session ID), `X-BA-Turn-Id` and the stream start reached
  it late and it could not steer or Stop in the meantime. `NewChatRelay` and
  hand-written relays that call `SetRelayHeaders`, `WriteHeader` and `WriteTo`
  both get the fix.

## 0.10.0 (2026-11-13)

### Added

- `Agent.AutoApprovalModel` and `AgentConfig.AutoApprovalModel` return the model
  that reviews the Agent's tool calls whose approval is `auto`; it is nil when
  the Agent's own model reviews them. `CreateAgentParams.AutoApprovalModel` and
  `UpdateAgentParams.AutoApprovalModel` set it as a `Nullable[string]`: `Value`
  names a model on the Agent's provider and `Null` returns to the Agent's model.
  `Create` and `Update` reject an `AutoApprovalModel` when `ProviderID` is
  `Null`. Changing `ProviderID` on an update without sending `AutoApprovalModel`
  resets it to nil.

  ```go
  agent, err := client.Agents.Update(ctx, agentID, ba.UpdateAgentParams{
  	AutoApprovalModel: ba.Value("openai/gpt-6-luna-mini"),
  })
  ```

## 0.9.0 (2026-11-13)

### Added

- `NewChatRelay` returns an `http.Handler` that serves the browser chat relay,
  the one endpoint that `useBlazingAgentsChat` and `BlazingAgentsChatTransport`
  post to. Its `chat`, `history` and `steer` operations replace the handler
  that a Go backend had to write by hand. You supply the client and a function
  that signs the request in and picks the Agent as a `RelayContext`; the relay
  scopes every API request to `RelayContext.UserID` with `ForUser`, relays the
  Turn with its `Location`, `X-BA-Turn-Id` and `X-Request-Id` headers, cancels
  the Turn when the browser disconnects, and answers errors as the relay
  contract says. `examples/chat_relay` now uses it.

  ```go
  mux.Handle("POST /api/chat", ba.NewChatRelay(client, func(r *http.Request) (*ba.RelayContext, error) {
  	userID, ok := signedInUser(r) // your own sign-in
  	if !ok {
  		return nil, nil // the relay answers 401
  	}
  	return &ba.RelayContext{AgentID: agentOf(userID), UserID: userID}, nil
  }))
  ```

## 0.8.0 (2026-11-09)

### Added

- `ErrorCodeMCPConnectionNeedsAuth` (`mcp_connection_needs_auth`). A chat
  turn, resume, tool-approval continuation or generation whose agent has an
  attached MCP connection with status `needs_auth` fails with
  `409 mcp_connection_needs_auth` before the model runs. The message names the
  connection, and `APIError.Details["connections"]` lists each one as
  `{connectionId, status}`. Reconnect the connection; retrying fails until
  then. A task run that fails this way ends `blocked` with this error code. A
  turn's `502 mcp_connection_discovery_failed` now names its connection the
  same way, with `status` `error`.

## 0.7.0 (2026-11-09)

### Added

- `ErrorCodeAgentDeleting` (`agent_deleting`). While a delete of an agent that
  also deletes its artifacts runs, a new chat turn, resume, tool-approval
  continuation, generation or task run for that agent fails with
  `409 agent_deleting`. If that delete failed, the agent keeps refusing work
  until you send the delete again, which finishes it.

### Fixed

- A credential-bearing call now fails with `CredentialEchoError` (empty `Field`)
  when the response contains a submitted secret: anywhere for secrets of 8+
  bytes, as the whole string for shorter ones. Previously only credential field
  names were checked.

## 0.6.0 (2026-10-27)

### Added

- `AgentToolWebFetch` (`web_fetch`) joins the Agent tool catalog (`AgentTools`). It reads a public web page or text document by URL and returns markdown, and needs no Workspace. Like every tool it is off until you list it in `Tools`, and an approval policy can name it. `web_fetch` is now a reserved function name. The `web` group description now reads "Search the public web and read pages by URL."

### Removed

The platform has no production users yet, so both removals ship in one release without a deprecation step.

- Tenant quotas. The API no longer has a monthly token or request limit on Tenant settings, so `TenantSettings.Quota`, `TenantQuota`, `QuotaInput`, `UpdateTenantParams.Quota` and `ErrorCodeQuotaExceeded` are gone. Delete the field from any update and stop handling `quota_exceeded`. Model spending limits (`client.SpendingLimits`) stay:

  ```go
  // Before
  _, err := client.Tenant.Update(ctx, ba.UpdateTenantParams{
  	Name:  new("Acme"),
  	Quota: ba.Value(ba.QuotaInput{MonthlyTokenLimit: new(5000000), ResetDay: 1}),
  })
  // After
  _, err := client.Tenant.Update(ctx, ba.UpdateTenantParams{Name: new("Acme")})
  ```

- The MCP connection `oauth_client_credentials` auth type. `MCPAuthOAuthClientCredentials` and `MCPAuthTypeOAuthClientCredentials` are gone. Connect the server with `MCPAuthBearer` and a token you issue, or with `MCPAuthOAuthAuthorizationCode`, which is saved as `needs_auth` until an administrator signs in from the dashboard and keeps its optional `ClientID`, `ClientSecret` and `Scope`:

  ```go
  // Before
  auth := ba.MCPAuthOAuthClientCredentials{ClientID: "cid", ClientSecret: ba.NewSecret("cs")}
  // After
  auth := ba.MCPAuthBearer{Token: ba.NewSecret(token)}
  ```

## 0.5.0 (2026-10-22)

### Removed

- `MerchantUsageEvent.WorkflowIssue` and the `MerchantWorkflowIssue` type and
  constants. The API no longer sends `workflowIssue`, and the SDK ignores it
  if it appears. Read `NextAction` instead. It is
  `MerchantUsageEventActionRetry` for a `pending` event whose automatic
  delivery has stopped, which is when `WorkflowIssue` was set:

  ```go
  // Before
  if event.WorkflowIssue != nil {
  	_, err = client.MerchantUsageEvents.Retry(ctx, event.ID)
  }
  // After
  if event.NextAction == ba.MerchantUsageEventActionRetry {
  	_, err = client.MerchantUsageEvents.Retry(ctx, event.ID)
  }
  ```

### Fixed

- `ChatStream.SetRelayHeaders` now also copies the API response's `Location`
  and `X-Request-Id`. A browser that starts a Session through a relay reads the
  new Session ID from `Location`, as the TypeScript `useChat` transport does. A
  resumed turn has no `Location`, so none is set.

## 0.4.1 (2026-10-22)

### Removed

- `SessionInputStateDelivered` and `SessionInputStateUncertain`. A steer
  receipt is now `accepted`, `committed` or `not_placed`. Replace
  `SessionInputStateDelivered` with `SessionInputStateAccepted`, and
  `SessionInputStateUncertain` with `SessionInputStateNotPlaced`: send a
  `not_placed` input again as ordinary chat.

### Changed

- The vendored contract now matches the platform, which no longer sends the
  merchant connection `status` or the usage summary counts `uncertain` and
  `unmapped`. The SDK stopped reading them in 0.4.0.

## 0.4.0 (2026-10-22)

The API dropped these shapes, so this release removes them without a
deprecation step. The SDK has no users yet.

- Removed the chat delivery feed and repair: `ChatConnections.ListDeliveries`,
  `ChatConnections.AllDeliveries`, `ChatConnections.RepairDelivery`,
  `Client.ChatDeliveries` (`ChatDeliveriesService`), `ChatDelivery`,
  `TenantChatDelivery`, `ChatDeliveryResult`, their params types,
  `ChatDeliveryID`, `ChatDeliveryKind` and `ChatDeliveryStatus`. The Turn
  that runs a Slack or Telegram conversation now posts its own reply or
  approval card, with a bounded retry. A reply that still fails stays in the
  Session transcript, so read it with `Sessions.ListMessages`. Delete code that
  lists or repairs deliveries.
- `Workspaces.Delete` returns only an `error`: the API deletes the Workspace
  at once and answers 204. `WorkspaceDeletion`, `WorkspaceDeletionPending` and
  `WorkspaceDeletionCompleted` are removed. Migrate with
  `if err := client.Workspaces.Delete(ctx, id); err != nil { … }`. A
  Workspace an Agent still uses fails with `ErrorCodeWorkspaceInUse`, as
  before.
- Removed `SpendingLimitPeriod.ReservedUSD`. Spending is no longer reserved
  ahead of a model request: each running Turn may finish one request past the
  limit, and `AvailableUSD` is the amount minus `SpentUSD`, never below zero.
- Removed the merchant connection's `disconnected` state:
  `MerchantConnection.Status`, `UpdateMerchantConnectionParams.Status` and
  `MerchantConnectionStatus`. To pause billing, turn monetization off with
  `Tenant.Update` and `MonetizationEnabled: new(false)`.
- Removed the `uncertain` usage event status (`MerchantUsageEventStatusUncertain`
  and `MerchantUsageCounts.Uncertain`). An event whose delivery attempts run
  out ends `failed`, and `MerchantUsageEvents.Retry` sends it again safely.
- Removed `MerchantUsageEvents.Release`, the `unmapped` status
  (`MerchantUsageEventStatusUnmapped`, `MerchantUsageCounts.Unmapped`),
  `MerchantUsageEventActionBindAndRelease` and
  `ErrorCodeMerchantBindingRequired`. Usage of an End-user with no customer
  binding is recorded once as `discarded`, with `LastErrorCode`
  `MERCHANT_CUSTOMER_UNMAPPED`, and is never billed later. Bind End-users with
  `MerchantBindings.Set` before their first Turn, or enable the guard so an
  unbound End-user's Turn fails with `ErrorCodeMerchantCustomerUnmapped`.
- Removed `ErrorCodeCheckoutEvidenceMismatch`: the API never returns it.
  Delete a comparison or `case` that names it.
- Added `ErrorCodeAgentBusy`: `Agents.Delete` fails with it while the Agent
  has a running Turn or a queued or running Task run.
- `MerchantConnection.Retire`, and `MerchantConnection.Create` when it
  replaces a connection, fail with `ErrorCodeMerchantConnectionInUse` while a
  request admitted on the connection is still running or one of its usage
  events is `pending`. On success the connection's `failed` events are
  discarded and its credential is deleted at once, so nothing more is
  delivered through it.

## 0.3.0 (2026-10-19)

- `TaskRun.ErrorCode` is the `ErrorCode` a `blocked` or `failed` run ended
  with, such as `ErrorCodeUsageCreditRequired`, `ErrorCodeQuotaExceeded` or
  `ErrorCodeProviderRequired`. It is nil for every other run and for a
  failure without a code; `Error` still carries the message. `Tasks.GetRun`,
  `Tasks.ListRuns` and `Tasks.AllRuns` return it.

## 0.2.0 (2026-10-19)

- `AgentTools` and `AgentToolGroups` list the built-in tools an Agent can
  enable, with each tool's description, whether it needs a Workspace, its
  `AgentToolGroupTag` and its `AgentToolFileAccessTag`. They are generated
  from the API contract, as in the Rust and Python SDKs.

## 0.1.0 (2026-10-17)

- Initial release.
- `Client` and `UserClient` scopes: `client.ForUser(userID)` sends the end
  user's ID on every request and has only the services an end user may call,
  so a tenant administration call does not compile.
- One method for each of the 114 `/v1` operations across agents, skills,
  sessions, memories, prompts, tasks, workspaces, artifacts, providers, MCP
  connections, chat connections and deliveries, merchant, usage, spending
  limits and tenant. Every method takes a `context.Context` and per-call
  `RequestOption`s: `WithRequestTimeout`, `WithRequestHeader`,
  `WithClientRequestID` and `CaptureResponse`.
- `Chat.Send`, `Chat.Regenerate` and `Chat.Continue` stream AI SDK UI message
  stream events. `SetRelayHeaders` and `WriteTo` relay them to `useChat`.
  `ChatParams.Functions` attaches backend functions built with `Function` or
  `FunctionJSON`, which run in your process with deadlines and retries
  handled. `Continue` takes an approval round's `Approve` and `Deny`
  decisions.
- `UserMessage` decodes a browser message, checking its role, id and parts,
  and keeps fields the SDK does not model, such as `providerMetadata`, so
  relaying a message loses nothing.
- `Generation.Completion` and `Generation.CompletionStream` generate text.
  `Object` and `StreamObject` generate a typed object whose schema
  `SchemaFor` derives from a Go type, or `RawSchema` supplies.
- `Workspaces.Delete` returns a `WorkspaceDeletion`:
  `WorkspaceDeletionCompleted` once the workspace is gone, or
  `WorkspaceDeletionPending` while cleanup continues in the background.
- `All` methods iterate a list across pages. Uploads go through `Upload` and
  downloads stream through `Download`.
- `Nullable[T]` sends a PATCH field as omitted, `null` or a value.
- Typed errors: `*APIError` with a generated `ErrorCode` for every declared
  code, `*TimeoutError`, `*ConnectionError`, `*StreamError`, `*ObjectError`,
  `*DecodeError`, `*ArgumentError` and `*CredentialEchoError`. Credentials
  are `Secret` values that never print, log or re-encode, and error text
  redacts them.
- `WithObserver` observes every response and `WithLogger` logs through
  `log/slog`.
