---
id: DOC-mod-studyruntime
type: doc
title: StudyRuntime module
status: current
visibility: public
date: 2026-10-28
summary: Shared study sessions, settings, local data locations and bundled dictionary bootstrap.
scope: ["Sources/StudyRuntime/**"]
tags: []
---

## Responsibilities

StudyRuntime composes learning, storage and assistant services for both frontends. It owns study session effects, ordinary settings, data locations and bundled vocabulary bootstrap.

## Not responsible for

Scheduling and pure round transitions belong to StudyCore; SQL and migration transactions belong to StudyStorage; provider protocols and credentials belong to StudyAssistant. AppKit, WebKit messages, animation timing, terminal parsing and output belong to the frontends.

## Interface

### Study session

StudySession runs on the main actor and exposes a typed StudyRound snapshot. begin selects the configured language and workload, with injectable time and shuffle for tests. reveal and grade accept only the current card; a failed grade write leaves it ungraded. navigate(to:) lets a presentation acknowledge its selected identity; navigate(offset:) wraps manual movement in either view. advanceAfterGrade follows the sequence and then pending assessments; it returns false when no assessments remain. Frontends choose when to finish or display the result.

`browse`, `returnToStudy` and `practice` preserve round-local identities. `question` requires a revealed current card and emits request-identified ConversationBook events. `cancelCurrentReply` stops the current request and retains earlier successful exchanges. Replacement, finishing and import preparation discard obsolete work. During terminal shutdown, `shutdown` awaits cancelled session tasks before the frontend waits for provider processes. Callbacks from an ended or replaced round cannot mutate the current session.

### Word completion

`enrich` reuses a saved result unless a frontend confirms regeneration and passes `force`. Each word has at most one queued or active request. `WordCompletion` distinguishes a reused result from a newly saved one.

Beginning study queues unique uncached round words in study order, including upcoming reading, recall and review cards. Default concurrency is one; assistant.enrichmentConcurrency sets a shared limit from one to eight for automatic and manual completion. Increasing the limit fills free slots without restarting work; decreasing it lets existing requests finish before starting more. Navigation retains in-flight work. Explicit browsing adds only the selected entry, never the whole result set. Each queued entry rechecks persisted enrichment before making a request, so another client's completed result can be reused.

Complete validated output is cached before updating all matching round cards. No partial JSON enters the display or database. Individual invalid results remain failed without automatic retry; unavailable services, configuration, authentication and rate-limit errors stop pending background attempts. Manual completion can retry, and a forced regeneration failure preserves the previous saved result. Provider configuration changes reset failed attempts; merely adjusting concurrency does not cancel work. Ordinary library panels pause preparation and resume missing round entries when closed. Explicit cancellation stops the round's queue until a manual action, configuration change or a new round. Replacement queues wait for cancelled tasks to settle before using new slots.

preparationState exposes idle, queued, loading, ready and failed states. preparationChanged coalesces changed word keys per actor turn, follows frontend navigation publication and retains round ownership. Persisted cache status determines completion across sessions; source entries that happen to contain definitions are not treated as AI-generated.

### Settings and data

StudyEnvironment resolves the shared application-support directory or a caller-specified directory.

StudySettings.save(to:replacing:) compares the caller's previous snapshot with its edits, reloads the latest file under a sidecar lock and merges changed top-level and assistant fields. Unknown fields and unrelated concurrent edits survive. The merged configuration is validated before atomic replacement. GUI and CLI use the same JSON shape, database location and Keychain account rules; live rounds remain process-local.

### Bundled vocabulary

Both clients install the same versioned English and Japanese resources. An installed marker skips parsing. The conversion tool consumes original local source files and records provenance; sample resources exist only for conservative migration. Native packaging places Vocabulary beside the paper resources; terminal packaging carries the same directory with its libraries. Resources resolve from the loaded executable, following symlinks, so invoking the terminal command through PATH does not depend on the working directory. Swift Package Manager uses the runtime's resource bundle.

## Dependencies

StudyCore, StudyStorage, StudyAssistant, Foundation and Darwin file locking. No AppKit, WebKit or frontend dependency. Both frontends depend on this module.

## Invariants

Each selected language has its own workload. A round's random order remains fixed after creation. Reading and manual navigation never write progress. Persistence succeeds before in-memory grading; temporary conversation data never enters settings or SQLite. Separate processes share saved state but never share a live round.
