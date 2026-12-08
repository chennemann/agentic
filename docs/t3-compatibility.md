# T3 Code compatibility

Agentic targets [T3 Code v0.1.15-fork.1](https://github.com/chennemann/t3code/releases/tag/v0.1.15-fork.1),
commit `08ad017c5ad075a94d7a259a7c4a5f0f66cba4ca`, based on upstream v0.1.15
(`4a68c84103da3859d8b363a009216590b1b795ed`). The machine-readable reference is
[`t3-contracts/upstream.json`](../apps/android/t3-contracts/upstream.json).
The release tag resolves to that fork commit; both the recorded compatibility and
release workflows succeeded at that commit.

Agentic consumes the authenticated HTTP and WebSocket APIs, using orchestration protocol 2.
`apps/t3code` is an ignored, independent development checkout, not a submodule, bundled server,
or Android build dependency. Updating compatibility does not require checking it out at the
release or replacing newer work there. The composer, diff viewer, and terminal's separate
`upstream.json` files record the provenance of vendored native code; they are not server pins.

## v0.1.4 changes

- Read settings from `server.getConfig.settings`. The removed `server.getSettings` RPC is no
  longer used by server settings, guest sharing, or usage refresh. Raw settings are retained
  for project override writes so unknown server fields survive.
- Subscribe only to `orchestration.subscribeShell`. Active and archived rows share its
  snapshot, updates, removals, and resume sequence. Replacement snapshots discard stale
  archived rows. The removed archive subscription is not attempted.
- Restart a terminal by awaiting `terminal.close` and then `terminal.open`, preserving the
  terminal ID, workspace, and runtime environment. The removed `terminal.restart` RPC is
  not attempted.
- Provider instance IDs and server-advertised models remain authoritative. The fork now uses
  upstream ACP Registry/local ACP support. Existing custom-connector settings remain readable
  on the server; old custom-connector sessions are not automatically converted. Select a
  server-advertised ACP instance for new conversations.

This update preserves the existing client behavior for shell selection, image comments and
galleries, client certificates, and unknown additive activities. It does not reinstate removed
fork JJ, to-do, recency, or managed Workspace features. New upstream product features are not
implied by protocol compatibility.

Upstream v0.1.5 adds an optional project-from-thread RPC, thread-detail display settings, and
optional update-track fields. Existing Agentic RPC payloads remain valid and additive fields
remain tolerated. This compatibility pin does not add those new controls to the Android UI.

## v0.1.6 changes

Side-chat lineage survives decoding and the local cache. Side chats stay beneath their parent
in the drawer and are excluded from top-level navigation and search, like delegated children.
Ordinary forks remain independent. This compatibility update does not add side-chat creation,
project pin/archive controls, 1Password configuration, or upstream mobile UI features.
The new RPCs and remaining wire fields are additive; the existing protocol-2 methods remain.

The fork.5 release aggregates GitHub profiles. Pull request rows retain their profile through
pagination, detail reads, and writes; viewer-based filters use that profile’s login.

Fork.6 uses rectangle annotations. Agentic draws matching rectangles, preserves optional source
image dimensions when reopening saved marks, and records original dimensions for new marks even
when its preview is downsampled. Older marks without dimensions remain readable. Android retains
one-finger drawing and two-finger zoom; the desktop Ctrl action switch does not change touch controls.
Gallery size-cap removal does not remove attachment upload limits.

## v0.1.7 changes

Tag updates replace the cached protocol-2 thread without advancing its activity timestamp,
including removal of the final tag. New optional model-switch metadata, steering capability
fields, managed-policy metadata and RPC methods are additive; the existing client RPCs remain
valid. The server handles attachment steering restarts for providers that take text-only steers.
This compatibility update does not add upstream mobile dictation, tag controls, Kiro-specific
UI, shareable-link handling or parent-thread child-approval controls to Agentic.

Fork.2 adds configurable PR-linking instructions in the server web/desktop Settings > Labs.
The new server setting is additive; Agentic preserves unknown settings when updating
project overrides. This pin does not add a native editor for that setting.

Fork.3 through fork.5 update the web/desktop project sidebar: bottom shelves, pinned-project
labels, and dragging thread references from project folders. These changes leave the server
contracts unchanged; Agentic keeps its existing native navigation.

## v0.1.8 changes

Protocol 2 remains supported. Existing Agentic subscriptions do not request the new
`httpSnapshotFallback` option, so the server continues to send socket snapshots after
an unreplayable gap. Fresh-context runs, prompt suggestions, text generators, model
mentions and transcription configuration add optional fields or methods; they do not
require a legacy fallback or a provider-specific Android branch. All production RPC
method names were checked against the exact release contract.

This pin preserves the existing Android image annotations, galleries, client certificate
selection, GitHub profile identity, tag projection updates and provider-neutral payloads.
It does not add upstream React Native layout, dictation, fresh-session controls or MCP
setup screens to Agentic. No local projection schema migration is required.

## v0.1.9 changes

Protocol 2 and all 52 production Agentic RPC methods remain supported. The new
native-goal capability, background-task details, background-wake flag, label
descriptions and PR-watch approval metadata are additive. Agentic preserves its
provider-neutral decoding and unknown activity payloads; no cache migration or
transport fallback is needed. Server-delivered push notifications incorporate the
upstream monitor-progress correction without a client-side completion heuristic.

This pin preserves the existing Android image annotations, galleries, client certificate
selection, GitHub profile identity, tag projection updates and provider-neutral payloads.
It does not add upstream React Native layout, voice-environment controls, native-goal
editing or hosted MCP approval screens to Agentic. Those are separate product UI
features, not requirements for continuing to use the authenticated protocol-2 API.

## v0.1.10 changes

Protocol 2 remains supported. Existing Agentic RPC names were audited against the
exact release contract. Assistant-response context, terminal viewer identity,
provider capability additions and source-control conversation metadata are additive.
Agentic preserves its provider-neutral decoding and unknown activity payloads; no
cache migration, provider-specific branch or legacy transport fallback is required.

The server retains editable image annotations, complete galleries, client certificate
selection, GitHub profile identity and the planning-fork database upgrade path. The
fork also keeps distinct profile rows while deduplicating the same PR across servers.
This pin does not port upstream React Native language controls, iOS image viewing,
web response-reply controls or theme background images into Agentic's native UI.
Agentic's direct token-based pairing remains unchanged. This pin does not add
the separate T3 Connect account/device approval flow.

## v0.1.11 and v0.1.12 changes

Protocol 2 and all 52 production Agentic RPC methods remain supported. Tracked
project folders, repository checkpoint scopes, provider startup details, typed run
outputs and workflow metadata are additive. Existing root/worktree launch payloads
remain valid. Chunked full snapshots change the optional HTTP response transport;
Agentic continues to request socket snapshots rather than HTTP snapshot fallback.

Workflow agent steps retain their `workflowStep` lineage flag through decoding and
the projection cache. They stay out of ordinary conversations and thread search,
including steps with no parent thread. Existing orphaned subagents remain accessible.
No projection schema migration or provider-specific fallback is needed.

This pin preserves image annotations, galleries, client certificates and GitHub
profile identity. It does not add native workflow management, multi-repository
selection, Issues, linked-thread browsing, Apple Speech or MCP sign-in controls.
Agentic's direct token pairing remains supported; it does not acquire the separate
device-key renewal flow merely by updating its server reference.

## v0.1.13 changes

Protocol 2 and all 52 RPC methods currently used by Agentic remain supported. The release
adds optional terminal paste phases, process-conditional writes and snapshot sequence-state
negotiation. Agentic does not opt into the new sequence-state format, so the server keeps its
compatible text replay. Existing nonempty writes remain valid. The existing turn-start queue
flag still goes through the server's explicit queue mode; new internal queue fields are additive.

Workflow subjects and concurrency pools, per-folder provider mode limits and approval push hooks
add fields or methods. Existing projection decoding tolerates them. This pin does not add native
workflow controls, the upstream Android inspector, device-stop controls, a provider-mode-limit
picker or the new terminal negotiation. The separately shipped upstream mobile app has its own UI.
Existing image annotations, galleries, ghx profile routing and workflow-step lineage are preserved.

## v0.1.14 changes

Protocol 2 and all 52 production RPC method names used by this compatibility client remain
supported at the exact release commit. Per-thread tool overrides, linked-environment handoff,
host-pressure notices, question selection limits and PR metadata add optional fields or methods.
Per-thread tool-switch events replace the cached thread, including returning to settings defaults,
without dropping message history or changing conversation recency. Opaque payloads and
unknown-field decoding tolerate the other additions; no cache schema migration or legacy
transport fallback is required. Agentic keeps its existing
terminal replay negotiation, queued-message editing, annotations, galleries, certificate
selection and GitHub profile identity.

This pin does not add upstream React Native font/model-favorite/sidebar UI, native MCP-server
management, the Labs MCP gateway editor, linked-environment handoff controls or drawing arrows
and text to Agentic. The vendored native primitive manifests remain provenance records rather
than server-release pins. The independent development checkout and unrelated Android work are
preserved.

The follow-up fork revision repairs foreign-MCP replay fixtures and makes complete credential-free
Claude and Codex request dry runs part of release validation.

The recorded compatibility run passed on the exact fork commit. Publication verification checked
the stable/latest release, tag SHA, Windows and Linux asset sizes and hashes, updater manifests,
packaged GitHub updater targets and bundled WSL runtime. Manual Browser verification is waived
for this maintenance task; automated Chromium and production web build/boot checks passed.

## v0.1.15 changes

Protocol 2 and all 52 production RPC method names used by this compatibility client remain
supported at the exact release commit. New compact shell rows and deltas, sparse settings,
streamed text deltas, compact settled item bodies and deferred full turns require separate
client opt-ins. Agentic keeps its existing bounded snapshot, compact turn-item, deduplicated
body and compact-ID negotiation; it does not request the new formats. Terminal attachment
continues to request the compatible full snapshot without incremental replay coordinates.

Environment names, active ordering metadata, subagent counts and checkpoint/handoff metadata
are additive. Unknown fields remain tolerated. No projection migration, provider-specific
branch or legacy transport fallback is required. Existing annotation, queued-edit, profile,
settings and connection contracts remain available. The vendored native primitive manifests
continue to record provenance rather than the target server release.

This pin does not port upstream mobile camera attachments, bulk triage, project folders,
read-aloud controls, streaming haptics or the T3 Connect approval/discovery UI into Agentic.
Those are separate client features. Source review confirms the new upstream wire formats
remain opt-in; local checks and exact-commit CI do not establish paid-provider or live-server
behavior. Manual Browser verification remains waived for this maintenance task.

## Validation and delivery

Use JDK 25, Android SDK 37, NDK `29.0.14206865`, and CMake `3.22.1`. The Gradle wrapper resolves
dependencies independently of T3. Local SDK configuration stays in ignored `local.properties`.

```bash
./apps/android/gradlew -p apps/android :t3-contracts:test
./apps/android/gradlew -p apps/android :app:testUitestUnitTest
./apps/android/gradlew -p apps/android ktlintFormat
./apps/android/gradlew -p apps/android ktlintCheck
./apps/android/gradlew -p apps/android build
```

The transport regression covers ordered terminal close/open and the single shell subscription;
service tests cover settings and sharing, and reducer tests cover archived deletion/reconnects.
Before installing on a physical phone, launch the debug APK on an isolated Android emulator,
including startup with a registered environment. A fresh pairing screen alone does not exercise
the chat composer. Its blur regression guards against moving focus into an unfocused native
editor during Compose layout, which can crash cached-state startup.
The send lifecycle regression covers clearing a focused draft and selecting the newly created
thread. Keep the native editor attached across draft identities: disposing a focused Android
view inside the pager can re-enter Compose layout during focus search. Reset document state
and undo history when switching drafts while preserving the native view's event sequence.
`UpstreamServerCompatibilityTest` is opt-in and requires a disposable server configured through
`AGENTIC_T3_TEST_URL` and `AGENTIC_T3_TEST_TOKEN_FILE`, plus an enabled model. Never point a test
server at live `~/.t3/userdata`. Unit checks do not establish real-model or live-server behavior.

Pushing an update branch runs CI verification. Signed APK publication is the existing workflow
triggered by pushes to `main`; a compatibility update does not install or redeploy a server.
The Stor Gradle plugin and updater SDK use published `0.4.1` artifacts. Both Gradle plugin and
dependency repositories require GitHub Packages read credentials; local Maven snapshots are
not sufficient evidence that a clean CI build can resolve these dependencies.

Stor [v0.4.1](https://github.com/chennemann/stor/releases/tag/v0.4.1) is pinned to source
`571f9b46a662bb9c0c85a9e1a5613a4f4f516fa9`; its certificate APIs are unchanged from 0.4.0.
