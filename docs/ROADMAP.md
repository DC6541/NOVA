# NOVA Roadmap

This roadmap is staged intentionally. Each phase should be tested before adding more autonomy. Dates are not fixed; progress depends on available time and measured results.

## Phase 0 — Foundation (current)

- [x] Create private GitHub repository.
- [x] Add project overview, architecture, roadmap, and contributor workflow.
- [x] Add Python package and test placeholders.
- [ ] Agree on the first prototype's exact scope.

**Exit criteria:** Repository structure and safety boundaries are understood.

## Phase 1 — Minimal working brain

- [ ] Set up Python environment and project configuration.
- [ ] Create a typed command-line interface.
- [ ] Implement a small orchestrator with clear request/response types.
- [ ] Add mocked tools and unit tests.
- [ ] Evaluate a small local model on target hardware.

**Exit criteria:** NOVA can accept a typed request, produce a response, and safely route a mock tool proposal without executing arbitrary commands.

## Phase 2 — Memory

- [ ] Add local storage with a documented schema.
- [ ] Separate temporary task context from durable preferences.
- [ ] Add inspect, edit, and clear controls.
- [ ] Add tests for data handling and privacy boundaries.

**Exit criteria:** The user can understand and control what NOVA remembers.

## Phase 3 — Windows tools

- [ ] Start with read-only system/app information.
- [ ] Add a small allowlist of low-risk actions.
- [ ] Add permission checks and confirmation prompts for modifications.
- [ ] Verify tool outcomes and record minimal, non-sensitive audit events.

**Exit criteria:** Each tool has a narrow schema, tests, and an explicit permission policy.

## Phase 4 — Voice and desktop interface

- [ ] Add speech-to-text and text-to-speech behind replaceable interfaces.
- [ ] Add push-to-talk before considering wake-word listening.
- [ ] Build a simple Windows desktop interface.
- [ ] Add visible microphone and listening controls.

**Exit criteria:** Voice use is user-controlled, understandable, and reliable enough for ordinary commands.

## Phase 5 — Android and optional sync

- [ ] Define platform-neutral request and memory APIs.
- [ ] Build an Android client around OS-supported permissions.
- [ ] Design authentication and encrypted transport before syncing.
- [ ] Make sync opt-in and allow users to disconnect/clear synced data.

**Exit criteria:** A user can deliberately connect devices without exposing local controls or memory by default.

## Ongoing quality gates

- Automated tests for core logic and tool policies.
- No secrets or private user data in Git.
- No unrestricted shell or administrator access.
- Explicit approval for consequential actions and external data sharing.
- Document limitations and failures honestly.
