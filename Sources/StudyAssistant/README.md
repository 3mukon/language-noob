---
id: DOC-mod-studyassistant
type: doc
title: StudyAssistant module
status: current
visibility: public
date: 2026-10-26
summary: Streaming CLI and API adapters with Keychain credentials and temporary card-isolated conversations.
scope: ["Sources/StudyAssistant/**"]
tags: []
---

## Responsibilities

StudyAssistant owns executable discovery, capability checks, provider configuration, cancellable CLI and HTTP streaming, Keychain access, enrichment validation and ordered per-card conversations.

## Not responsible for

StudyStorage owns saved vocabulary and progress. StudyRuntime coordinates study rounds and schedules enrichment. The frontends own rendering and configuration entry.

## Interface

### Local configuration

Automatic discovery selects an available local Codex or Claude Code installation. Explicit providers retain their selected destination. Executable discovery checks an explicit path first, then PATH and common standalone directories. Claude Code can also use the newest complete versioned executable from the Claude desktop installation, skipping partial updates. An invalid explicit path ends discovery for that selection.

Model and effort resolve independently. A saved application override takes precedence over a readable local preference. An effort with neither an override nor a readable preference is left to the local service. The five explicit effort values are `low`, `medium`, `high`, `xhigh` and `max`.

`LocalAssistantPreferencesReader` reads the effective Codex `config/read` result, including new-thread defaults where available. A successful read-only handshake provides settings. If it fails, the usual capability check determines availability. Claude Code reads allowed fields from its user configuration, including model, `effortLevel`, a matching model-specific level and corresponding environment overrides. Its CLI receives those values while remaining isolated from project hooks and tools.

The display cache coalesces concurrent reads and retains at most 16 snapshots for 30 seconds. It checks configuration, executable and provider-reported source files by identity, modification time and size. Unavailable providers are cached for one second. `LocalAssistantPreferencesLoad` supports a 150-millisecond first-paint budget and discards cancelled deliveries. Requests still perform fresh capability, configuration and isolation checks.

### CLI streaming

Codex uses a dedicated stdio App Server process per request. It disables discovered MCP servers and plugins through thread-local overrides, then verifies the ephemeral read-only thread and that remaining server records are disabled with an empty tool inventory. Agent-message deltas provide incremental text. Final snapshots contribute any unreceived suffix. Unexpected tool or approval activity, incomplete turns, limits and cancellation terminate the process. Claude Code uses a transient, tool-disabled stream-json process.

### API connections

Explicit Messages API and Responses API connections use native ephemeral HTTP sessions. Endpoints use HTTPS, with HTTP allowed for loopback development. The adapter canonicalizes the base URL or matching complete endpoint and rejects embedded credentials, query strings, fragments and redirects. Keychain accounts are scoped by protocol and endpoint. The settings UI checks existence, and the request transport retrieves the saved value.

API connections use only their own configuration. An unset effort omits effort controls from the request. Explicit Messages API effort enables adaptive thinking, sets `output_config.effort` and raises the total output cap from 4,096 to 16,384 tokens. Responses uses `reasoning.effort`. The selected endpoint and model must support the chosen level. Thinking and signature events stay out of answer text. [Messages effort](https://platform.claude.com/docs/en/build-with-claude/effort), [Messages thinking](https://platform.claude.com/docs/en/build-with-claude/thinking)

SSE framing preserves split Unicode and LF, CRLF or CR boundaries. Messages requires `message_stop` after a successful stop reason. Responses requires `response.completed` with completed status and sends `store: false`. An incomplete response, error, truncation or empty answer fails the exchange. Each API request is limited to 120 seconds, 2 MB of transport data and 100 KB of answer text.

### Conversations and cancellation

`AssistantClient` implements `AssistantServing`. `ConversationBook` runs on the main actor and emits request-identified events. Each submission owns its snapshot, configuration, question and callback. Requests run in order within a card and independently across cards. Up to five can be outstanding per card, and duplicate identifiers execute once. Cancelling a card's pending exchanges keeps its earlier successful answers. `endRound` returns cancelled tasks to callers that await shutdown. `AssistantClient.waitForIdle` waits for request tasks and owned child processes, including the forced-termination fallback. Desktop cancellation stays nonblocking.

## Dependencies

StudyCore, Foundation networking, Security, LocalAuthentication and Darwin process signals. The module has no frontend or storage dependency.

## Invariants

Prompts contain the selected word and successful exchanges on that card. Failed partial replies stay out of subsequent context, and discarded contexts cannot resume work. CLI prompts travel over stdin, diagnostics are drained without retention, and temporary directories are removed after process termination. API requests omit tools and persistent conversation identifiers. Local cancellation has no effect on the provider's operational record retention.

Settings, logs, prompts and bridge data contain no credentials. Configuration snapshots and conversation transcripts are kept in memory. The shared enrichment concurrency field is validated here and enforced by StudyRuntime, independently of provider request payloads.
