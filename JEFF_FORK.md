# Jeff's Multica Fork

## Purpose
This is a local fork of multica-ai/multica with improvements for self-hosted single-developer use.

## Changes from upstream

### Fix: Embed issue context in agent prompts
- **Files:** `server/internal/daemon/prompt.go`, `server/internal/daemon/types.go`, `server/internal/handler/daemon.go`, `server/internal/handler/agent.go`
- **Problem:** Agents need to make network calls to fetch issue context via `multica issue get`, which fails in Codex's sandboxed environment (DNS blocked)
- **Fix:** The claim API now returns `issue_title` and `issue_description` in the task response. `BuildPrompt()` embeds this context directly in the prompt so agents understand their task without network calls. Falls back to CLI hint when title is not available.
- **Status:** Complete

## Upstream sync strategy
- Keep changes minimal and well-documented
- Use git branches: `main` = upstream, `jeff/embed-agent-context` = our changes
- Before merging upstream: `git fetch upstream && git rebase upstream/main`
- Consider contributing fixes back upstream via PR

## How to rebuild after changes
```bash
cd /Users/jeff/multica
DOCKER_BUILDKIT=0 docker compose -f docker-compose.selfhost.yml build --no-cache --pull=never backend
docker compose -f docker-compose.selfhost.yml up -d backend
```

---

## [DESIGN] Feature: Codex Session Resumption on Issue Re-trigger

### Problem
Each `@Builder` comment trigger creates a fresh Codex session with no memory of prior work on the same issue. The agent starts from scratch — no knowledge of what files it changed, what decisions it made, or what it already tried.

### Current State — What Already Works

The infrastructure for session resumption is **almost entirely built**. Here's the full chain:

1. **Server (daemon.go:439-447):** `ClaimTask` looks up the last completed task for the same `(agent_id, issue_id)` pair via `GetLastTaskSession`. Returns `prior_session_id` and `prior_work_dir` in the claim response.

2. **Daemon (daemon.go:922-924):** When `PriorWorkDir` is set, calls `execenv.Reuse()` which wraps the existing workdir into an Environment and refreshes context files (CLAUDE.md, skills, issue_context.md). **This already works for Codex** — the agent sees the same repo checkout, same files it modified before.

3. **Daemon (daemon.go:997-1001):** Passes `ResumeSessionID: task.PriorSessionID` in `ExecOptions` to the agent backend.

4. **Daemon (daemon.go:1012-1024):** Fallback logic — if session resume fails (SessionID == ""), retries with a fresh session.

5. **Agent backends that support resume:**
   - **Claude:** `--resume <session-id>` flag (claude.go:356-358). Also captures `SessionID` from output events (claude.go:113-119) and returns it in `Result.SessionID` (claude.go:161).
   - **Gemini:** `-r <session-id>` flag (gemini.go:131-132).
   - **OpenCode:** `--session <session-id>` flag (opencode.go:45-46).
   - **Hermes:** passes `sessionId` in `thread/start` params (hermes.go:147-158).

6. **Codex session storage:** `codex_home.go` symlinks `sessions/` from shared `~/.codex/` into per-task CODEX_HOME. Codex writes JSONL session logs to `~/.codex/sessions/YYYY/MM/DD/<name>-<thread-id>.jsonl`.

### The Gap — What's Missing for Codex

The `codexBackend.Execute()` in `codex.go` has **two bugs**:

**Bug 1: Never captures SessionID.** The thread ID is extracted (`extractThreadID`) and used for `turn/start`, but it's never written to `Result.SessionID`. So the DB never stores a Codex session/thread ID, and `GetLastTaskSession` returns nothing for future tasks.

**Bug 2: Ignores `ResumeSessionID`.** The `opts.ResumeSessionID` field is never read. The `thread/start` call doesn't pass any resumption parameter.

Additionally, **Codex's JSON-RPC `thread/start` API does not appear to support a resumption parameter** (no `parentThreadId`, `priorThreadId`, or similar). The `persistExtendedHistory: true` flag writes session logs for observability but doesn't enable server-side conversation resumption. Codex's interactive CLI has `codex --resume <id>` but the `app-server` protocol doesn't expose this.

### Approach — Layered Strategy (3 phases)

#### Phase 1: Fix SessionID capture + workdir reuse (immediate, high value)
Workdir reuse already works. Just fix the SessionID gap so we have the data for Phase 2+.

- In `codex.go`, set `Result.SessionID = threadID` before sending the final Result
- This makes `GetLastTaskSession` return the Codex thread ID for future tasks
- **Workdir reuse is the primary continuity mechanism for Codex** — the agent sees the same repo state, same branch, same uncommitted changes. This is already 80% of the value.

#### Phase 2: Prompt-injected session context (short-term, medium effort)
Since Codex can't natively resume a thread, inject a summary of the prior session into the prompt.

- When `PriorSessionID` is set for a Codex task, read the prior session's JSONL from `~/.codex/sessions/`
- Extract key facts: files changed, commands run, final output/decisions
- Inject as a `## Prior Session Context` section in the prompt via `BuildPrompt()`
- The agent gets "fake continuity" — it knows what it did before, even though Codex starts a fresh conversation

#### Phase 3: Native thread resume (future, depends on Codex API)
If/when Codex's `app-server` protocol adds a thread resume parameter:

- Pass `opts.ResumeSessionID` as `parentThreadId` (or whatever the param is called) in `thread/start`
- True conversation continuity — Codex picks up where it left off with full message history

### Implementation Plan

#### Phase 1 (1 change in codex.go)
```go
// In the lifecycle goroutine, before sending Result:
resCh <- Result{
    Status:     finalStatus,
    Output:     finalOutput,
    Error:      finalError,
    DurationMs: duration.Milliseconds(),
    SessionID:  threadID,  // ← ADD THIS
    Usage:      usageMap,
}
```

#### Phase 2 (2 files)
1. **New function `summarizeCodexSession(sessionID string) string`** in `codex.go` or a new `codex_session.go`:
   - Locate JSONL file by thread ID in `~/.codex/sessions/`
   - Parse events, extract: files changed (from `patch_apply` events), commands run (from `exec_command` events), final agent messages
   - Return a markdown summary (capped at ~2000 chars to stay within prompt budget)

2. **Update `daemon.go` or `prompt.go`** to call the summarizer:
   - When `provider == "codex"` and `PriorSessionID != ""`, generate summary
   - Append to the prompt as prior context

### Files to Change

| Phase | File | Change |
|-------|------|--------|
| 1 | `server/pkg/agent/codex.go` | Set `Result.SessionID = threadID` |
| 2 | `server/pkg/agent/codex_session.go` (new) | `SummarizeCodexSession()` function |
| 2 | `server/internal/daemon/prompt.go` | Inject prior session summary for Codex |

### Risk Assessment

- **Phase 1:** Zero risk. Pure data capture, no behavior change.
- **Phase 2:** Low risk. Prompt injection is additive. Cap summary length to avoid prompt overflow. The fallback (no summary) is the current behavior.
- **Phase 3:** Unknown. Depends on Codex API evolution.

### Why Not Just Reuse Workdir?

Workdir reuse (Phase 0, already working) gives the agent the same files but **no memory**. It doesn't know:
- Why it made certain changes
- What approach it tried and abandoned
- What the user told it in comments
- What commands it ran and what they showed

Phase 2's prompt injection fills this gap cheaply. The agent reads "Last time you modified `src/auth.go` to add token refresh, ran tests (all passed), and pushed to branch `fix/token-expiry`" and can pick up intelligently.
