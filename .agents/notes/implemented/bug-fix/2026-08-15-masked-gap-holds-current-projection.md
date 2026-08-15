# Agent Note: Masked list gaps keep projecting and persisting the staged session

Status: implemented

English | [中文](2026-08-15-masked-gap-holds-current-projection.zh.md)

## Problem

A reconnect re-pull or any transient list baseline can leave the selected session's row momentarily absent. `list.current` then masks to `undefined` by design, but two consumers treated the mask as a genuine clear:

1. `SessionProvideChannel.resolveCurrent` read only `list.current`, so during the mask the whole provide channel flipped to the no-session projection: every session-scoped slot unmounted (the conversation body renders null) and the composer went inert (a draft being typed appears to lose its text), then everything remounted when the row returned. Mid-chat this reads as the chat frame vanishing and typed text losing its color.
2. `projectList` wiped the persisted selection cell (`dsh.sessions.current`) whenever `current === undefined` — a reload during the gap landed on the empty state instead of the session the user was in.

The staged-scope machinery already kept the session instance alive across the gap (`watched` defers teardown until the stage moves), so the fix aligns the projection and the persistence with the existing frozen-view contract.

## Decision

1. **The projection follows the stage, not the mask.** `resolveCurrent` falls back to `watched` (the staged session) while `current` is masked and the manager still holds the selection (new `manager.selectedSessionId`); a genuine `clear()` still projects the no-session kit.
2. **The persisted cell is wiped only on a genuine clear.** `projectList` clears it only when `manager.selectedSessionId === undefined`; a masked gap keeps it, so a reload mid-gap rehydrates onto the same session (validated against the live list as before; a row that never returns still lands on empty).
3. **One new signal tells the two apart.** `SessionManager.selectedSessionId` exposes the in-memory selection — it survives masks and is undefined only after `clearSelection()` or a genuine move — as the single criterion distinguishing a transient gap from a genuine clear.

## Consequences

During a masked gap the conversation body, the composer, and every session-scoped slot stay mounted — the frozen-view contract holds end to end, so typing and streamed rendering are no longer interrupted by a transient list state. The list snapshot still masks `current` and hides the sidebar row, unchanged. Removal semantics are unchanged: a genuinely removed staged session stays frozen (grayed, input disabled) until the stage moves; its persisted cell keeps the id, but rehydration validation still lands on empty when the row never returns. Two tests added (projection held across a gap; persisted cell kept across a gap / wiped on clear); `client/runtime` passes 345/345.

## Alternatives considered

- **Not masking `current` during the gap.** Rejected: the mask is the list snapshot's deliberate contract; sidebar row hiding and `clear()` semantics depend on it.
- **Projecting `watched` unconditionally on an undefined `current`.** Rejected: a genuine `clear()` must show the no-session empty state (covered by an existing test).
- **Wipe-then-rehydrate repair.** Rejected: destroys the session instance mid-stream for no recovery benefit.
