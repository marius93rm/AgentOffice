# EGM-Lite Checklist — Agent Lobby mobile and reliability fixes

## Scope

Assumption from the request: “correct everything” means review and complete the existing Agent Lobby mobile, chat, settings, directory, and subscription changes, plus fix defects directly found in those flows. Preserve the current worktree as the baseline. Do not broaden this into a redesign or unrelated feature work.

## Baseline

- Starting commit: `c9f45036ed778512538809e84ae2b3de3f5461f4`.
- Before this checklist, these files already had uncommitted changes: [chat.tsx](/Users/marius93rm/Documents/Paseo/AgentOffice/client/chat.tsx), [crew-view.tsx](/Users/marius93rm/Documents/Paseo/AgentOffice/client/crew-view.tsx), [detail.tsx](/Users/marius93rm/Documents/Paseo/AgentOffice/client/detail.tsx), [directory-controller.ts](/Users/marius93rm/Documents/Paseo/AgentOffice/client/directory-controller.ts), [feed-hub.ts](/Users/marius93rm/Documents/Paseo/AgentOffice/client/feed-hub.ts), [header-buttons.ts](/Users/marius93rm/Documents/Paseo/AgentOffice/client/header-buttons.ts), [lobby-sheets.tsx](/Users/marius93rm/Documents/Paseo/AgentOffice/client/lobby-sheets.tsx), and [use-directory.ts](/Users/marius93rm/Documents/Paseo/AgentOffice/client/use-directory.ts).
- These pre-existing edits are task input, not changes introduced by EGM-Lite. Later review must identify any new edits separately and keep all eight baseline changes visible.
- No `AGENTS.md` or existing EGM-Lite checklist was found in the repository.

## Change targets

- [x] Review and correct the chat selection, scroll anchoring, code-copy completeness, and touch-link behavior in [chat.tsx](/Users/marius93rm/Documents/Paseo/AgentOffice/client/chat.tsx). Assistant text is now redacted outside fenced code, so copied code preserves its original source. Native position still needs the empirical check below.
- [x] Keep a selected working agent's chat connected without manual refresh when timeline capacity is temporarily full. The sheet now distinguishes connecting from live and retries the live lease with a capped backoff while it remains visible. A replaced Paseo connection clears the old transcript before paint and loads the new host's history.
- [x] Verify the mobile agent sheet bounds its conversation scroller and presents privacy states and recovery actions correctly in [detail.tsx](/Users/marius93rm/Documents/Paseo/AgentOffice/client/detail.tsx). The hidden-chat message leads to the appropriate settings or retry action.
- [x] Review the mobile navigation, zoom, filters, directory status, and settings recovery in [crew-view.tsx](/Users/marius93rm/Documents/Paseo/AgentOffice/client/crew-view.tsx). Touch controls remain reachable, empty filtered views say so, refresh and retry actions are visible, and transitions preserve the selected agent and return path.
- [x] Make settings loading and failure states actionable in [lobby-sheets.tsx](/Users/marius93rm/Documents/Paseo/AgentOffice/client/lobby-sheets.tsx). Unavailable preferences are explained even when no room is selected, and retry is available after a recoverable settings error.
- [x] Verify agent and workspace pagination termination, cursor validation, and partial-result reporting in [directory-controller.ts](/Users/marius93rm/Documents/Paseo/AgentOffice/client/directory-controller.ts). Tests cover missing and repeated cursors, the agent truncation bound, the workspace page limit, and independent workspace errors.
- [x] Verify the workspace error state is surfaced independently from agent loading in [use-directory.ts](/Users/marius93rm/Documents/Paseo/AgentOffice/client/use-directory.ts).
- [x] Review subscription lease handoff and pending-ready behavior in [feed-hub.ts](/Users/marius93rm/Documents/Paseo/AgentOffice/client/feed-hub.ts). A transferred pending lease rejects its old readiness; if an attempted takeover fails, the original readiness follows the reopened subscription.
- [x] Review overlapping workspace-button synchronization and disposal in [header-buttons.ts](/Users/marius93rm/Documents/Paseo/AgentOffice/client/header-buttons.ts). Older successful results can recover from a newer failed sync, while an older result cannot overwrite a newer successful one.

## Verification plan

- [x] Run `npm run typecheck` and `git diff --check` after implementation.
- [x] `npm run typecheck`, `git diff --check`, and the focused suites passed before the live-chat retry change (74 tests passed).
- [x] Run `npm run typecheck` and `git diff --check` after the live-chat retry and host-reset changes. No tests were rerun, per user instruction.
- [x] Reload the local Paseo plugin `lobby`; `paseo plugin ls lobby` reports `running`, and its logs end with `Plugin ready`.
- [ ] Visually inspect the UI in Paseo at wide and compact sizes. **[⚠️ UNVERIFIED]** The computer-use host reported that its native-app and browser services are unavailable.
- [ ] Manually verify chat selection, scroll position, zoom controls, and sheet scrolling on an iPhone or iOS simulator. **[⚠️ UNVERIFIED]** `xcrun simctl list devices available` cannot run because `simctl` is unavailable; the RN layout and scroll measurements still need device confirmation.

## Deferred empirical tests and risks

- **[⚠️ UNVERIFIED]** Native iOS sheet gestures and `measureLayout` positioning; verify on an iPhone or simulator before claiming native chat behavior is confirmed. This environment reports `xcrun: error: unable to find utility "simctl", not a developer tool or in PATH`.
- The listed unit suites cover model/controller behavior but do not replace native device validation.

## Goldfish review resolution

- [x] Feed lease handoff: made readiness stable across a fallback reopen, reject it when its lease is revoked or errors before becoming live, and use entry identity to ignore callbacks from a stopped subscription. Added regression tests for pending handoff and failed takeover recovery.
- [x] Workspace-button synchronization: preserve the last applied successful revision when a newer fetch fails, and prevent an older success from replacing a newer success. Added both overlap cases as tests.
- [x] Directory coverage: added tests for missing/repeated cursors, agent truncation, workspace page limits, and independent workspace error recovery.
- [ ] Native iOS validation remains outstanding because no iOS simulator or device is available in this session.
- [ ] Paseo visual inspection remains outstanding because the computer-use host could not access apps or browsers.

## Pre-review exclusions

- Do not redesign unrelated screens, modify provider/protocol contracts, or attempt to infer a “report delivered” signal that Paseo does not expose.
- Preserve the eight pre-existing changes as the recorded baseline; do not stage, commit, or discard them to simplify review.

---

### 🔍 Assumption Lifecycle Legend:

- `[⚠️ UNVERIFIED]`: Siloed external contract. Requires indisputable evidence to verify.
- `[⏳ ACK]`: Acknowledged assumption. Factual evidence unavailable; risk accepted and opaque-box empirical test strictly scheduled.
