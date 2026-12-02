# go-playground-mcp

TypeScript MCP server (npm package `go-playground-mcp`) that runs, shares and reads Go code through the Go Playground API.

## MCP tool design: batching

- Design tools around agent tasks, not API endpoints. Never mirror endpoints 1:1.
- Mutating tools take an array: `items` with `minItems: 1`. Single-item use is N=1. Never ship a unit tool next to its plural twin: overlapping tools degrade tool selection.
- Batch on the server. Never rely on the agent's parallel tool calls for throughput. Chunk to the upstream batch limit.
- Return one result per item: `index`, `status`, then `id` or an actionable error, plus a one-line summary ("48 created, 2 failed: items 7, 31"). Never claim atomicity unless tested.
- Destructive tools: set `destructiveHint: true`, use a lower cap, and default to `dry_run: true`, which returns what would change.
- Prefer idempotent workflow tools (upsert by natural key) over separate create and update, so retries after timeouts are safe.
- Reads: expose batch get by IDs, and keep search single-query. Support `response_format` (`concise` | `detailed`), default `concise`.
- Errors must be specific and actionable, with a correctly formatted example input.
- Never expose a generic `batch_operations` tool that mixes heterogeneous operation types.

### Latency and rate limits

- Batching increases the duration of a single tool call. Keep the worst case under the MCP client's request timeout. If it cannot fit, return partial results plus the remaining items.
- Parallelize the upstream HTTP requests a batch fans out to, using bounded concurrency. Exception: keep mutations serialized per tenant when the upstream requires it.
- Size `maxItems` from the upstream rate limits, not only from the upstream batch limit: one tool call must not be able to exhaust the per-minute quota on its own.
- On 429 or 503, retry with exponential backoff and jitter, and honor `Retry-After`. Reduce concurrency adaptively while rate limited, then ramp back up.
- Wait for `Retry-After` only if elapsed time + `Retry-After` + the estimated remaining work fits within the MCP client's request timeout. Otherwise, fail fast with a rate-limit error carrying `retry_after_seconds`, the completed items and the remaining items, so the agent can retry only what is left.
