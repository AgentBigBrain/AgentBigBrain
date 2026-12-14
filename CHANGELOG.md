# Changelog

This file records release-relevant changes to AgentBigBrain in a concise, operator-facing format.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and version headings
stay aligned with `package.json`.

## [Unreleased]

### Added

### Changed

- Point Claude Code and Codex users to Tedd for local project memory. Clarify support for
  the separate AgentBigBrain runtime and how to check interrupted actions when receipts are missing.
- Added a typed principal, subject, and access boundary across memory, Source Recall, learning,
  workspace/resource control, projection review actions, and evidence surfaces so display names,
  usernames, prompt text, source refs, graph refs, and approval-looking text cannot prove owner
  authority.

### Fixed

- Strengthened direct-chat current-user identity grounding so transport/profile name references
  keep recent first-person context attached to the current speaker without adding lexical
  meaning classifiers.

### Security

- Obsidian review-action write-back now requires explicit local trusted mode plus a typed
  `projection_review_action` access envelope before projected notes can mutate profile memory or
  continuity.

## [0.3.1] - 2026-05-10

### Added
- Added the Source Recall Archive contract, test-only storage seam, quoted-evidence retrieval,
  media/conversation capture metadata, projection-safe read models, and a synthetic evidence
  matrix proving recall quality stays separate from memory truth, approvals, safety, and completion
  proof.
- Added an operator-facing Source Recall production contract covering encrypted storage, explicit
  latches, capture boundaries, retrieval budgets, projection policy, delete behavior, and
  non-authority guarantees.
- Added a Source Recall Telegram/Desktop live-smoke command that runs the real Telegram desktop
  workflow with encrypted Source Recall capture enabled and writes redacted proof.
- Added a Dynamic Pulse authority/privacy evidence matrix that proves scheduler authority,
  respond-only pulse metadata, public-mode minimization, Source Recall prompt exclusion, and
  dynamic-reason fail-closed behavior.

### Changed
- Expanded the public README and docs map with clearer positioning, authority-boundary diagrams,
  and concepts references for new readers.
- Ollama media transcription now uses the working local `/v1/audio/transcriptions` path for
  Gemma-style audio models instead of the responses surface, with FFmpeg-backed OGG/Opus to WAV
  conversion for Telegram voice notes.
- Profile-memory, semantic-memory, workflow-learning, media-artifact, and projection surfaces can
  now cite Source Recall ids as evidence without granting write, truth, approval, or proof
  authority.
- Agent Pulse delivery now routes through typed authority metadata, keeps public prompts
  data-minimized, constrains pulse jobs to respond-only execution, and requires explicit Dynamic
  Pulse reason allowlists before dynamic reasons can emit.

### Fixed
- Direct conversation prompts now ground transport/profile name mentions as references to the
  current user when appropriate, preventing the model from treating the current speaker's name as
  an unrelated third party during ordinary memory recall.

### Security

## [0.3.0] - 2026-05-03

### Added
- Added source-labeled media interpretation layers, optional policy-gated document meaning, and a
  Telegram completion matrix smoke that writes review-safe PASS/FAIL/BLOCKED evidence.
- Added governed skill lifecycle actions for updating, approving, rejecting, and deprecating
  runtime skills.
- Added touched-file lexical-boundary reporting and plan-specific lexical cleanup evidence for the
  remaining route, planner, memory, pulse, and trust surfaces.
- Added profile-memory source-family and ingest-lane policy tests so document/media summaries,
  broad relationship patterns, and broad episode patterns start candidate/support-only by default.
- Added a semantic-language evidence matrix that separates runtime-observed proof from CI-safe
  schema-only coverage for relationship, identity, media, build, skill, workflow, prompt, mission,
  organization, bridge, model-fallback, and compatibility-boundary scenarios.

### Changed
- Media memory ingest now prefers structured layer authority over rendered prompt text, keeping raw
  document and model-derived meaning candidate-only for durable profile memory.
- Agent-suggested skills now default to a reviewable pending state until operator approval.
- Conversation follow-up routing now requires typed session context or an explicit reminder shape
  before contextual cue words can influence status, memory, or workflow continuation.
- Conversation profile-memory writes now route media-only turns through source lanes instead of
  inheriting direct user-text extraction authority.
- Markdown skill guidance now carries selection provenance, advisory authority, and exact matched
  terms before planner consumption.
- Prompt, routing, memory, pulse, graph, and user-facing continuity paths now prefer typed authority
  or receipts over lexical candidate evidence and rendered assistant prose.

### Fixed
- Runtime skill manifests now fail closed when a same-name runtime override is malformed instead
  of silently re-enabling the built-in skill.
- PDF document extraction now applies page and text budgets during extraction and releases parser
  resources after each parse.
- Mission diagnostics now classify skill lifecycle actions as tier-three side effects.
- Obsidian media projection now surfaces interpretation-layer authority and redacts review-safe
  extracted text consistently.
- Unanchored contextual cue wording now preserves ordinary chat instead of falling through to the
  generic local intent model and accidentally becoming execution work.

### Security
- Review evidence for the Telegram completion matrix rejects unredacted local paths and
  identifier-shaped values before writing artifacts.

## [0.2.0] - 2026-05-01

### Added
- Added a projection subsystem under `src/core/projections/` with a generic sink boundary, an
  Obsidian vault sink, and a JSON mirror sink for external memory inspection.
- Added canonical runtime-owned media artifact persistence so Telegram uploads can be mirrored as
  evidence artifacts with stable identity, provenance, derived meaning, and optional owned asset
  copies.
- Added operator tooling for manual Obsidian projection rebuilds, guarded review-action apply
  batches, and exact-path Obsidian open helpers.

### Changed
- Rewrote the top-level README and architecture reference to better match the actual runtime
  contracts, operator surfaces, and governance flow in code.
- Expanded the README and architecture reference again to spell out the graph-backed temporal and
  relational profile-memory model, the boundary between profile memory and Stage 6.86 continuity,
  the inbound-versus-outbound federation split, and the role of connector receipts.
- Removed the two decorative images from the top-level README and replaced them with a cleaner
  GitHub-first layout.
- Expanded `docs/SETUP.md` to match the current code paths for inherited media backends,
  modality-specific media routing, graph-backed profile memory, Stage 6.86 continuity, Telegram
  media limits, and cross-platform interface continuity requirements.
- Expanded the README, architecture reference, setup guide, command examples, and the Obsidian
  projection plan to document the new projection layer, media artifact mirror model, review-action
  write-back lane, and operator commands.
- Tightened profile-memory writes so explicit source-lane policy is applied before broad extraction,
  while direct identity and relationship memory remains available.

### Fixed
- Shared runtime wiring now owns the entity graph, Stage 6.86 runtime-state adapter, and
  projection-service fanout together so the external mirror does not miss live continuity state.
- Obsidian rebuilds now preserve operator-authored review-action notes instead of wiping the entire
  mirror subtree during full rebuilds.
- Obsidian entity notes now suppress low-signal lexical artifacts, keep real standalone entities,
  and render richer overview details so clicked notes do not collapse into nearly empty pages.
- Obsidian entity notes now keep duplicate canonical names distinct and label continuity-only
  evidence separately from durable current temporal claims.
- Stage 6.86 entity extraction now strips more conversational glue before durable graph writes, and
  operators can run a bounded low-signal cleanup pass against older entity-graph residue.
- Memory review corrections now validate replacement values by family before creating successor
  truth, and preferred-name validation no longer carries mojibake in its token pattern.

### Security

## [0.1.0] - 2026-03-04

### Added
- Initial public baseline for the governed AgentBigBrain runtime.
- Multi-interface execution support across CLI, Telegram, Discord, and federation entrypoints.
- Governed execution, recovery, memory, and evidence infrastructure as the starting release
  contract.
