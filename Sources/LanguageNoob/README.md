---
id: DOC-mod-languagenoob
type: doc
title: LanguageNoob module
status: current
visibility: public
date: 2026-10-26
summary: AppKit window, bundled WebKit presentation and the typed message bridge.
scope: ["Sources/LanguageNoob/**"]
tags: []
---

## Responsibilities

LanguageNoob owns the macOS application lifecycle, native menus and dialogs, the transparent study window, the bundled paper presentation and the bridge between AppKit and WebKit. `StudyController` translates shared session actions and snapshots for the desktop and coordinates background library queries.

## Not responsible for

StudyCore owns learning rules. StudyStorage owns SQLite, vocabulary queries and saved progress. StudyAssistant owns provider protocols and Keychain access. StudyRuntime owns shared session effects, settings persistence, data locations and bundled dictionaries.

## Interface

### Native menus

`AppMenus.swift` builds two flat menus with consistently sized system symbols. The application menu groups About, usage help, learning settings, AI settings and Quit. The About item and dialog show the version from the application bundle. The Study menu groups round actions, current-card actions, library search and import, statistics, and language selection.

AppKit shows the selected round mode and language with checkmarks. End-round and card actions are disabled when unavailable. The AI completion action names the queued or active state when appropriate. All existing keyboard equivalents remain registered. Hidden menu items preserve native editing and window shortcuts. `StudyWebView` filters its contextual menu's Reload item and keeps native editing actions.

### AI settings

Automatic local selection displays the resolved model, effort and executable as selectable read-only text. Explicit connections offer the levels `low`, `medium`, `high`, `xhigh` and `max`. The control displays the effective level when one is available and stays blank until there is a configured level. Saving the displayed local value without selecting a level keeps the saved override empty. A level reported by the local service outside the selectable set is displayed for reference. See the [provider configuration contract](../StudyAssistant/README.md#local-configuration).

An explicit CLI shows detected model and path values in editable fields. Saving an untouched field retains inheritance. Clearing the model or executable field restores inheritance. The executable tooltip shows the full path. Every connection mode can edit the enrichment concurrency limit, and switching providers retains it and the dialog's non-secret drafts.

A secure field accepts new API keys. A blank field preserves a saved key, and an explicit checkbox removes it on Save. Switching providers clears unsaved key input. StudyAssistant stores the key for the selected protocol and endpoint.

Preference reads run off the UI thread. The form waits up to 150 milliseconds for the initial model, effort and path snapshot. A slower read updates the three values together in the modal run loop. Starting a provider change, editing the model or path, and closing the form invalidate older deliveries. Finishing an edit refreshes the dependent preferences and preserves any other live draft.

### Presentation bridge

`StudyPage` normalizes the resource path and validates navigation. The bridge accepts a fixed `BridgeMessage.Operation` enum from the main frame. State-changing commands and replies carry a round ID. Card snapshots acknowledge successful writes, expose the first pending assessment, and carry an ordered `visibleIDs` list and view kind. Only the visible sequence is painted and interactive. Covered DOM nodes retain their draft and request identity.

### Study rounds and word completion

Startup opens the selected workload directly. Manual navigation wraps between the first and last cards, independently of grades. A single-card round stays in place and acknowledges the action. Introduction cards are for reading and have no action footer. After a saved grade, the UI advances in sequence, returns to pending assessments at the tail or completes the round. The summary counts recorded grades and distinguishes completed, unfinished and empty workloads.

The desktop displays the shared queue's status on the paper and in the Study menu. Queued and active entries have distinct labels. Failures retain source content and offer a retry. A saved entry opens a confirmation before regeneration, bound to the current round and word. Visible paper content updates after the shared runtime persists enrichment and the paper can settle. Hidden answers and the current prompt direction are preserved. The shared queue and persistence rules belong to [StudyRuntime](../StudyRuntime/README.md#word-completion).

### Library and import

Library queries use the storage search actor. The 120-millisecond debounce waits for input composition to finish and discards stale query results by request and round ID. Pending rows are inert. The controller opens a word from the saved result snapshot, which contains pronunciation and part of speech when present. Imports and enrichment invalidate the snapshot and refresh an active query.

A result opens the selected word in the ordered result stack, which wraps in both directions. Returning to study restores the selection, drafts and replies. Practicing a result reuses unfinished assessments when possible. Switching language in an open library keeps the query, focus and selection, removes the old rows and loads the new language. Opening the library pauses preparation until the panel closes or a result opens.

The native vocabulary import picker is application-modal so transparent study-window space stays clear. Cancelling leaves the current round and view intact, and the picker closes before the app reports a result. The library header supports window dragging, while its controls and text inputs retain normal interaction.

### Paper interaction

#### Navigation and round entrance

`paper.js` retains card DOM nodes, serializes navigation and defers snapshots during motion. Only moving papers exchange layers. Manual wrapping uses the same directional placement as neighboring cards. The layer handoff retains a visible turning face, and the attached note tucks inward as the paper nears the window boundary. Release and cancellation preserve the current paper, note and shadow poses. Geometry is shared with the testable functions in `paper-motion.js`. [Motion containment](../../docs/lessons/L-0002-contain-projected-paper-motion.md), [layer preparation](../../docs/lessons/L-0003-stable-stationary-layers.md), [turning face](../../docs/lessons/L-0005-visible-turning-face.md)

A requested round transition turns an inert image of the current paper into the first card or empty summary. `paper-round.js` spreads covered cards in shared layers and brings in the attached note during the spread when the destination is revealed. Repeated activation and navigation are held until settlement. Replacing the round, opening the library, resizing or enabling reduced motion settles or discards its temporary effects.

#### Answer reveal and reading zoom

Unrevealed assessments omit the note from layout, focus and native hit geometry. The centered reveal button lifts an inert prompt face, and `paper-reveal.js` turns it into the live answer. The contact shadow fades during pickup and returns on landing. A moving footprint carries the lifted shadow. Only the current face participates and the live editor survives. The follow-up note becomes prominent after the answer lands. [Continuous paper motion](../../docs/lessons/L-0001-continuous-paper-handoff.md)

`paper-reader.js` keeps one text layout scale through reading zoom. The active card temporarily moves to a foreground host and returns to its logical order on close. Its editor, draft, selection and scroll positions survive. Interrupted restoration starts from the currently painted state. Reduced motion skips transitions, and resizing or replacing a round restores the original layout. [Reading layout](../../docs/lessons/L-0004-stable-reading-layout.md)

#### Follow-up editor

The native textarea keeps a full-width writing line from the invitation through typing and clearing. Drafts expand to three visible lines before the editor scrolls. The note keeps its dimensions and the conversation keeps its scroll position when the reader has moved away from the latest reply.

Enter sends a nonempty draft and Shift+Enter inserts a newline. Active input composition retains control of its keys. When the queue is full, the card explains the wait and keeps the draft. Retrying a failed reply queues its original question and preserves the current draft and selection.

#### Text and window input

Inline selectable spans give native selection the rendered text lines. Blank paper supports gestures, the header supports dragging, and modified gestures and arrows remain available for editing. When WebKit owns focus, Command-A selects the focused input or the visible text on the active paper. Native dialogs retain the normal responder action. [Gesture ownership](../../docs/lessons/L-0006-text-gesture-ownership.md)

`WindowControls` positions minimize and close near the active paper. Pointer activity reveals controls, and hover or keyboard focus keeps them visible. Minimizing retains the round and drafts, Command-0 restores the window, and closing ends the round while preserving saved progress. The library's search panel temporarily hides those controls.

`paper-surfaces.js` reports the outlines of visible surfaces from transformed corner markers, following exposed faces during motion and stopping while idle. `PaperWindow` validates the outline layout and includes revealed controls when routing events. Transparent space passes clicks to the underlying application, and a gesture retains its input owner until release. The native window retains the mouse-down event for an asynchronous header drag until release or drag consumption. [Native hit regions](../../docs/lessons/L-0007-native-paper-input-boundary.md)

## Dependencies

StudyRuntime, StudyCore, StudyStorage, StudyAssistant, AppKit, WebKit and UniformTypeIdentifiers. This executable is the desktop composition root.

## Build and verification

The app bundle contains the paper resources, StudyRuntime vocabulary, and `AppIcon.icns` generated from `Resources/AppIcon.png`. The build sets the About version through `CFBundleShortVersionString`. The application harness exercises the controller, native AI settings, WebKit gestures, rendered motion and window input routing through the standard check command.

## Invariants

The web view uses a nonpersistent store, bundled files and a restrictive content policy. Imported vocabulary and assistant text enter the page as text. UI copy uses Simplified Chinese. Hidden answers and covered papers stay outside the active input boundary. Papers retain opaque surfaces and consistent layer ownership through motion. Settings contain no credentials.
