# MCP Server Timeout and Rate Limiting Plan

**Started:** 2026-06-21
**Status:** 🟢 Aligned - Decisions Confirmed

---

## Confirmed Design Decisions

| Decision | Choice |
|----------|--------|
| **Scope** | Server-side middleware |
| **Configuration** | Both decorator-level and server-level |
| **Error messages** | Include configured thresholds |
| **Rate limiting algorithm** | Sliding window |
| **Rate limit key scope** | Per-client |
| **Implementation order** | Pre-check rate limit, then async timeout |

---

## Implementation Plan

### Files to Modify

1. `src/mcp/server/mcpserver/tools/base.py` - Modify `_ToolRateLimiter` and `Tool.run()`
2. `src/mcp/server/mcpserver/context.py` - Add `session_id` property
3. `src/mcp/server/mcpserver/server.py` - Add server-level defaults (optional)

### Implementation Steps

1. Modify `_ToolRateLimiter` to use `_client_timestamps: dict[str, deque[float]]` keyed by session_id
2. Add fallback to empty string key when session_id is None (stdio/stateless)
3. Update `Tool.run()` to pass session_id to rate limiter before execution
4. Add `session_id` property to mcpserver Context class
5. Both timeout and rate limit errors return `isError=True` with threshold-aware messages

---

## Grill Me Questions (For Validation)

### 1. Per-Client Rate Limiter Memory Growth

**Point:** The plan proposes `_client_timestamps: dict[str, deque[float]]` keyed by session_id.

**Question for Grilling:**
With many clients creating unique session_ids, the dictionary grows unbounded. Each entry holds timestamps that expire after the window closes, but what if a malicious client opens many sessions? There's no cleanup mechanism. Is this acceptable, or do we need a background pruning task?

### 2. Session ID Availability

**Point:** Session ID is obtained from `request_context.session._connection.session_id`.

**Question for Grilling:**
For stdio transport and stateless HTTP, session_id is `None`. The plan falls back to empty string key for backward compatibility. But what does "per-client" actually mean for stateless connections where each request is independent? Should we use request_id instead, or treat stateless as a single anonymous client?

### 3. AnyIO Lock Contention

**Point:** `anyio.Lock()` protects all rate limit updates.

**Question for Grilling:**
This serializes all rate limit checks for a tool across all clients. With high concurrent traffic, the lock becomes a bottleneck. Should we consider per-client locks, or is this acceptable because rate limit checks are fast?

### 4. Timeout Controller Idempotency

**Point:** `_MoveOnAfterTimeoutController.run()` creates a new scope each call.

**Question for Grilling:**
If the tool completes before the timeout, AnyIO's `move_on_after` scope exits cleanly. But what if `cancel_called` is set after the tool returns? Could we ever raise `_ToolTimeoutError("<unknown>", ...)` incorrectly?

### 5. Rate Limit Check Ordering

**Point:** Rate limit is checked before timeout wrapper executes.

**Question for Grilling:**
What if the rate limit check itself blocks (e.g., waiting for lock) and causes overall request timeout? Should timeout protect the rate check too, or is that over-engineering?

### 6. Error Message Consistency

**Point:** Error messages include configured thresholds like "Tool X exceeded rate limit of 10 calls per 60 seconds. Retry after 45 seconds."

**Question for Grilling:**
The retry_after_seconds is calculated from real timestamps. If client clock is skewed, this could be negative or nonsensical. Should we sanitize to "0" in those cases, or remove the retry hint entirely?

---

## Responses

Responses will be added during grilling session.