# Session lifecycle vs MCP transport — research note (2026-12-26)

Context: during a real IP-rotation job driven over MCP (OpenCode → remote
`http://127.0.0.1:3132/mcp`), the acting session was found in `terminated`
before any work, `session_resume` could not recover it, and each `desktop_act`
required a fresh `desktop_observe` because reusing the envelope returned
`Stale observation`. Recovery required killing `deskdive.exe` so a supervisor
respawned a fresh daemon. This note maps why, from source at `e80f974`.

## Architecture (relevant slice)

- One long-lived daemon owns one global control session (owner actor).
- MCP transports reach it through the `Host` trait (`src/host/mod.rs:206-231`):
  `LocalHost` in-process (`src/host/local.rs`), `IpcHost` over daemon IPC
  (`src/host/ipc.rs:236` sends `IpcRequest::Resume`).
- Session states: `Ready|Listening|Running|Paused|Editing|Reviewing|Terminated`
  (`src/control/mod.rs:358-366`). `blocked()` = Paused|Terminated|Editing|Reviewing
  (`src/control/mod.rs:481-489`); every MCP tool except status/stop/resume-check
  is refused while blocked (`src/mcp.rs:415-418`).

## RC1 — `session_stop` poisons a shared daemon; MCP cannot resume

- MCP `session_stop` calls `host.stop()` (`src/mcp.rs:400-402`) →
  `interrupt(Terminated)` in the owner. Terminated is terminal for that daemon
  instance: `reset_session` preserves it (`src/control/owner/session.rs:94-98`).
- Core *can* revive it: `resume()` maps Terminated|Paused|Editing → Ready
  (`src/control/owner/session.rs:131-144`), reached via `Control::Resume`
  (`src/control/owner.rs:558-559`), daemon IPC `Resume`
  (`src/daemon/server.rs:599`), interactive TUI `/resume`
  (`src/interactive.rs:174`).
- But the MCP layer deliberately refuses: `session_resume` is a read-only check
  (`src/mcp.rs:264` description; `src/mcp.rs:404-408` — "Never send a local
  Resume command. A physical stop can arrive even between reading the state and
  queuing such a command."). Even the HUD path excludes Terminated:
  `ResumeClicked` only resumes Paused|Editing (`src/control/owner.rs:642-651`).
- Net effect: after any MCP `session_stop`, *every* later client of the shared
  daemon is blocked until the daemon process restarts. The kill-respawn
  workaround works because a fresh process starts a fresh owner in Ready.

### Proposed fix (safety-preserving)

Track stop origin in the owner (new status field, e.g. `stop_origin:
Option<StopOrigin>` with `McpStop | PhysicalStop | ErrorStop`):

- Set `McpStop` only on the MCP `session_stop` path (new `Control::StopFromMcp`
  command or a flag set by the daemon Stop handler before interrupt).
- Physical paths keep winning: HUD StopClicked (`owner.rs:631-633`), double-Esc
  (`owner.rs:705`), error interrupts — all set `PhysicalStop`/`ErrorStop`.
- MCP `session_resume`: if `blocked(state) && stop_origin == McpStop`, call
  `host.resume()`; otherwise keep today's read-only refusal.

This preserves the physical-stop race protection while letting an agent undo
its own stop. Touch points: `src/control/mod.rs` (status/command),
`src/control/owner.rs` (handlers), `src/mcp.rs:396-410`, tests in
`tests/mcp_suite.rs` / `tests/control_suite.rs`.

Until then (operational): do not call `session_stop` on a shared daemon at job
end — leave it Ready. Recover a Terminated daemon via interactive `/resume`
or process restart, in that order.

## RC2 — Envelope is one-shot; `act` result carries no next envelope

- Owner rejects any envelope whose `observation_id != local_observation_id()`
  (`src/control/owner.rs:1158-1164`). Each successful act ends with a verify
  capture that advances the observation id, so the consumed envelope is stale
  immediately. Reusing it returns NACK `Stale observation`
  (`src/control/owner.rs:1017-1019`).
- MCP mitigates partially with an implicit envelope from the last sent view
  (`src/mcp.rs:419-425`), but `last` is only updated by observe — after an act
  it still holds the pre-act id, so chained implicit acts also nack.
- `submission_result` (`src/mcp.rs:496-559`) returns `receipt.observation_id`
  but not the full next envelope (seq/generation/revision), forcing a fresh
  observe (screenshot) before every subsequent act.

### Proposed fix (additive, low risk)

After a successful submit, fetch `host.status()` and embed the next envelope
(`envelope(&status)` already exists in mcp.rs) in the act result alongside
`receipt.observation_id`. Clients can then chain acts; observe remains
available whenever fresh pixels are needed.

## RC3 — `wait` action requires both `secs` and `nanos`

Schema marks both required (`src/mcp.rs:240`). Make `nanos`
`#[serde(default)]` and drop it from `required` so `{wait:{secs:2}}` is valid.

## Verification plan for the fixes

1. `cargo test --test mcp_suite` + targeted `control_suite` tests for:
   MCP stop → MCP resume → observe works; physical stop → MCP resume refused.
2. Act-chaining test: observe → act → act with returned envelope succeeds
   without intermediate observe; stale explicit envelope still nacks.
3. Manual: `session_stop` → `session_resume` → `desktop_observe` on the
   long-lived daemon, no process restart.
