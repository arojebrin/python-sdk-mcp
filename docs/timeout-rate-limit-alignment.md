# Alignment: MCP Server Timeout and Rate Limiting

**Source:** Implementation plan for MCP servers exceeding timeout and rate limiting calls
**Started:** 2026-06-21
**Status:** 🟢 Aligned
**Aligned on:** 2026-06-21

---

## Items

### 1. Rate limiter must be keyed by client/session to enforce per-client limits
**Claim:** The current `_ToolRateLimiter` uses a single shared `deque` for all clients; we need a dict mapping session IDs to rate limiters per tool.
**Prerequisites:** Rate limiter structure `[taught]` | Session ID access `[taught]`

- [x] Accepted

---

### 2. Per-client rate limiting requires session_id from Context
**Claim:** For StreamableHTTP/Sse transports, `session_id` provides a unique client key; for stdio/stateless, rate limiting falls back to tool-global.
**Prerequisites:** Error handling flow `[taught]`

- [x] Accepted

---

### 3. Both timeout and rate limit compose independently on the same tool
**Claim:** Pre-check rate limit before timeout; timeout controls execution duration; both raise `ToolError` subclasses caught by `_handle_call_tool` to produce `isError=True` responses.
**Prerequisites:** Error handling flow `[taught]`

- [x] Accepted

---

## Q&A Log

### 2026-06-21 [basics] item-1, prereq 1.1: Rate limiter structure
`_ToolRateLimiter` in `base.py` has a single `deque[float]` shared across all callers. To make it per-client, we need a dict keyed by session_id.

### 2026-06-21 [basics] item-1, prereq 1.2: Session ID access
`context.request_context.session._connection.session_id` gives the session ID, but may be `None` for stdio. Fallback strategy needed.

### 2026-06-21 [basics] item-1, prereq 1.3: Error handling flow
`Tool.run()` catches `_ToolExecutionControlError`, re-raises with formatted message. `_handle_call_tool()` catches all other exceptions and returns `is_error=True`.

---

## Architecture Summary

### Existing Timeout/Rate Limiting Implementation

The SDK already includes timeout and rate limiting functionality in `src/mcp/server/mcpserver/tools/base.py`:

| Component | Purpose | Implementation |
|-----------|---------|----------------|
| `_MoveOnAfterTimeoutController` | Cancels tool execution after N seconds | Uses `anyio.move_on_after()` - fires-and-forgets cleanup |
| `_ToolRateLimiter` | Limits call frequency | Single `deque[float]` shared across all clients (needs change) |
| `_ToolTimeoutError` | Raised when timeout exceeded | Extends `_ToolExecutionControlError` |
| `_ToolRateLimitError` | Raised when rate limit exceeded | Extends `_ToolExecutionControlError` |

### Key Classes and Files

| File | Class | Role |
|------|-------|------|
| `mcpserver/tools/base.py` | `Tool` | Wraps user function; holds `timeout_seconds`, `rate_limit` config |
| `mcpserver/tools/base.py` | `_ToolRateLimiter` | Per-tool rate limit tracking (identified as needing change) |
| `mcpserver/tools/base.py` | `_ToolTimeoutError`, `_ToolRateLimitError` | Exception types for control-flow errors |
| `mcpserver/tools/tool_manager.py` | `ToolManager` | Registers tools; `call_tool()` invokes `Tool.run()` |
| `mcpserver/server.py` | `MCPServer` | Provides `@server.tool()` decorator; `_handle_call_tool()` converts `ToolError` to `isError=True` |

### Error Handling Pattern

1. Tool execution raises `_ToolTimeoutError` or `_ToolRateLimitError`
2. Both inherit from `_ToolExecutionControlError` → `ToolError`
3. `Tool.run()` catches and re-raises with formatted message including tool name and limits
4. `MCPServer._handle_call_tool()` catches non-`MCPError` exceptions and returns:
   ```python
   CallToolResult(content=[TextContent(type="text", text=str(e))], is_error=True)
   ```

### Backward Compatibility Considerations

| Transport | session_id | Rate Limiting Behavior |
|-----------|------------|---------------------|
| StreamableHTTP (stateful) | UUID per session | Per-client limits enforced |
| SSE | UUID per session | Per-client limits enforced |
| StreamableHTTP (stateless) | None (per-request) | Fallback to single-client behavior |
| stdio | None | Fallback to single-client behavior |

### Design Decisions (Accepted)

1. **Per-client rate limiting keyed by session_id** - Each client gets independent rate limit counters
2. **Fallback for transports without session_id** - Use empty string ("") as client_id to maintain backward compatibility
3. **Sliding window algorithm** - Timestamps removed after window expires; accurate rate limiting
4. **Pre-check rate limit before timeout** - Rate limit checked first, then timeout wraps execution
5. **Error messages include configured thresholds** - "Tool X exceeded rate limit of N calls per Y seconds"

---

## Problem Statement

### Why Timeout and Rate Limiting Are Needed

MCP servers expose tools that can be called by any connected client. Without safeguards:

1. **Cascading failures**: A slow or hanging tool can block server resources indefinitely, preventing other clients from being served
2. **Resource exhaustion**: Aggressive clients can overwhelm the server, consuming CPU, memory, or external API quota
3. **Noisy neighbor problem**: One misbehaving client degrades service quality for all other clients
4. **Cost control**: Rate limiting prevents runaway charges from paid external services

### Risks of Not Having These Controls

- Server becomes unresponsive under load
- Single client can DoS the entire server
- Resource costs can spiral unbounded
- No observability into abusive patterns

---

## Repository Understanding

### Existing Tool Execution Architecture

```
Client Request (JSON-RPC)
         ↓
MCPServer._handle_call_tool()
         ↓
ToolManager.call_tool()
         ↓
Tool.run()
         ↓
┌─────────────────┬──────────────────┐
│   Rate Limit    │    Timeout       │
│   Check         │    Controller    │
└─────────────────┴──────────────────┘
         ↓
User Function Execution
```

### Request Flow

1. JSON-RPC request enters via transport (stdio, SSE, or StreamableHTTP)
2. `JSONRPCDispatcher` routes to `MCPServer._handle_call_tool()`
3. `ToolManager.call_tool()` looks up registered `Tool` by name
4. `Tool.run()` checks rate limit → executes with timeout → returns result
5. Result wrapped in `CallToolResult` with `is_error=True` on failure

### Error Propagation

| Source | Exception Type | Handler Location | Result |
|--------|----------------|------------------|--------|
| Tool function raises `ValueError` | `ToolError` | `_handle_call_tool()` | `isError=True` |
| Rate limit exceeded | `_ToolRateLimitError` | `_handle_call_tool()` | `isError=True` |
| Timeout exceeded | `_ToolTimeoutError` | `_handle_call_tool()` | `isError=True` |
| URL elicitation | `UrlElicitationRequiredError` | Re-raised, becomes MCPError | JSON-RPC -32042 |

---

## Codebase Components Studied

### Relevant Files

| File | Purpose |
|------|---------|
| `src/mcp/server/mcpserver/tools/base.py` | Core `Tool` class, `_ToolRateLimiter`, timeout controller |
| `src/mcp/server/mcpserver/tools/tool_manager.py` | Tool registration and invocation |
| `src/mcp/server/mcpserver/server.py` | `MCPServer` class, `@tool` decorator, error handling |
| `src/mcp/server/context.py` | Low-level `Context` with `session_id` property |
| `src/mcp/server/connection.py` | Per-connection state including `session_id` |
| `src/mcp/server/session.py` | `ServerSession` for client communication |
| `src/mcp/server/runner.py` | `ServerRunner` orchestrates per-connection lifecycle |

### Key Class Responsibilities

| Class | Responsibility |
|-------|----------------|
| `Tool` | Wraps callable; holds timeout/rate-limit config; executes with controls |
| `_ToolRateLimiter` | Sliding window rate limit tracking (needs per-client scoping) |
| `_MoveOnAfterTimeoutController` | AnyIO-based timeout wrapper |
| `ToolManager` | Tool registry; routes `call_tool()` to `Tool.run()` |
| `MCPServer` | User-facing server; provides decorator; handles `ToolError` |
| `Connection` | Per-client connection state including `session_id` |
| `ServerRequestContext` | Request context passed to handlers |

### AnyIO Usage Patterns

- `anyio.move_on_after(seconds)`: Cancels scope after timeout, doesn't kill task
- `anyio.Lock()`: Async lock for thread-safe rate limit updates
- `anyio.current_time()`: Monotonic time source for rate limiting
- `anyio.fail_after(seconds)`: Raises `TimeoutError` on timeout (not used currently)

---

## Architectural Constraints

### Existing Design Patterns That Must Be Preserved

1. **ToolError is not MCPError**: Tool execution errors return as `isError=True` in the tool result, not as JSON-RPC errors
2. **Timeout is best-effort**: `move_on_after` cancels work but doesn't raise; handler must check `scope.cancel_called`
3. **Rate limit is checked before execution**: Prevents wasted work
4. **Configuration via decorator**: `@tool(timeout_seconds=5.0, rate_limit=10, rate_limit_window_seconds=60)`

### Backward Compatibility Requirements

- Existing decorator API unchanged
- Existing error format preserved (include tool name and thresholds)
- Transports without session_id continue to work (stdio, stateless HTTP)
- Non-racy concurrent access to rate limit state

### Error Handling Conventions

- Use `logger.exception()` for caught exceptions (per AGENTS.md)
- Catch specific exceptions (`TimeoutError`, not generic `Exception`)
- Error messages include configured thresholds, not measured values
- All tool errors return `isError=True` with text content

---

## Design Decisions and Rationale

### Per-Client Rate Limiting Chosen

**Decision**: Each client gets independent rate limit counters keyed by session_id.

**Rationale**: One aggressive client should not affect others. Session ID is stable for stateful HTTP connections.

### Session ID Used as Client Key

**Decision**: Use `session_id` from connection for rate limit key.

**Rationale**: Unique per client-connection, available on StreamableHTTP/SSE, stable across requests.

### Sliding Window Algorithm Selected

**Decision**: Sliding window (not fixed window or token bucket).

**Rationale**: More accurate rate limiting, handles burst patterns better, already implemented.

### Rate Limit Checked Before Timeout

**Decision**: Rate limit check happens first, before any tool execution.

**Rationale**: Prevents wasted work on rate-limited requests; maintains existing code order.

### Independent Controls

**Decision**: Timeout and rate limit remain separate and composable.

**Rationale**: Allows tools to have either, both, or neither control; simpler mental model.

---

## Edge Cases Considered

### Missing session_id

When `session_id` is `None` (stdio, stateless HTTP), use fallback key ("") to maintain single-client behavior.

### Concurrent Requests

`anyio.Lock()` protects the `_client_timestamps` dictionary from races during updates.

### Expired Timestamps Cleanup

Sliding window removes timestamps older than window_seconds before each check. No additional cleanup needed.

### Tool Cancellation Behavior

`anyio.move_on_after()` cancels the scope but the task continues; `scope.cancel_called` indicates timeout.

### Multiple Tools with Different Configurations

Each `Tool` has its own `_ToolRateLimiter` instance, so different limits per tool work independently.

### Memory Growth

Dictionary grows with unique session_ids. Sessions expire naturally via `session_idle_timeout` in StreamableHTTP, freeing entries.

---

## Testing Alignment

### Existing Test Structure

- Unit tests: `tests/server/mcpserver/test_tool_manager.py`
- Integration tests: `tests/interaction/mcpserver/test_tools.py`
- Uses `anyio` for async test support (not `asyncio`)
- Snapshot testing for error message format

### New Tests Required

- Per-client rate limiting (different clients don't affect each other)
- Session_id propagation through Context
- Concurrent request handling
- Fallback behavior for stdio/stateless

### Backward Compatibility Tests

- Existing tests in `tests/interaction/mcpserver/test_tools.py`:
  - `test_call_tool_rate_limit_rejects_excess_calls`
  - `test_call_tool_timeout_and_rate_limit_can_be_combined`

---

## Risks and Mitigations

| Risk | Mitigation |
|------|------------|
| Memory leak from stale session IDs | Sessions expire via idle timeout; orphaned entries cleaned on rate limit window expiry |
| Deadlock if tool awaits on same session | `anyio.Lock` is not reentrant; document that rate limiting blocks |
| Inconsistent error format | Match existing `_ToolRateLimitError` message format exactly |
| Breaking existing users | Preserve decorator API, fallback key for no-session-id transports |

---

## Future Improvements

1. **Rate limit cleanup**: Background task to prune expired client entries
2. **Per-user rate limiting**: Integrate with OAuth bearer token client_id when available
3. **Rate limit headers**: Return `Retry-After` header on rate limit errors
4. **Metrics**: Prometheus/OpenTelemetry counters for rate limited requests
5. **Configurable default**: Server-level defaults with tool-level overrides