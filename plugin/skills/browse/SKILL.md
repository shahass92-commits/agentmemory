---
name: browse
description: List or page through saved memories without a search query, optionally filtered to the latest version of each or scoped to one agent. Use when the user asks to "list memories", "show what's saved", "browse memory", or wants an overview of stored memories rather than a targeted search.
argument-hint: "[limit N | latest | agent <id>]"
user-invocable: true
---

No MCP tool lists memories unfiltered; call the REST endpoint directly.

## Quick start

```bash
curl -s "http://localhost:3111/agentmemory/memories?limit=20&latest=true"
```

Expected output:

```json
{ "memories": [ { "id": "abc12345", "content": "...", "concepts": ["jwt-refresh-rotation"], "createdAt": "..." } ], "total": 214, "offset": 0, "limit": 20 }
```

## Why

`memory_recall` and `memory_smart_search` both require a `query` — they cannot
return "everything" or "the last N saved." `GET /agentmemory/memories` is the
only surface built for that: an unfiltered, paginated list.

## Workflow

1. Parse `$ARGUMENTS`: `limit <n>` sets page size (default 20); `latest`
   (default on for a browse) restricts to each memory's current version,
   dropping superseded ones; `agent <id>` filters to one agent's scope,
   `agent *` opts out of the caller's own agent-scope filter.
2. Call `GET /agentmemory/memories` with `limit`, `offset`, `latest`, and
   `agentId` as query params. Add `Authorization: Bearer $AGENTMEMORY_SECRET`
   when a secret is configured (see agentmemory-config).
3. For a bare count instead of a listing, pass `count=true` and skip the rest
   of this workflow — the response has no `memories` array in that mode.
4. Render each result as id (first 8 chars), a one-line excerpt of `content`,
   and its `concepts`. Show `total` and whether more pages remain
   (`offset + limit < total`).
5. On a follow-up "more" or "next page", repeat with `offset` advanced by the
   prior `limit`.

## Anti-patterns

WRONG: calling `memory_recall` with an empty or generic query (`"everything"`)
to fake a browse — it ranks by relevance to that string, not recency or completeness.

RIGHT: calling `GET /agentmemory/memories` directly, which returns the actual
stored set with real pagination.

## Checklist

- No query invented to force `memory_recall`/`memory_smart_search` into browse mode.
- `latest` defaults on so superseded versions don't clutter the list.
- Pagination state (`offset`, `total`) carried across "next page" turns.
- Auth header included when `AGENTMEMORY_SECRET` is set.

## See also

- `recall`: targeted search by concept or keyword, the counterpart to this unfiltered list.
- `recap`, `session-history`: browsing sessions rather than individual memories.
- `agentmemory-rest-api`: the endpoint reference this skill calls into.

## Troubleshooting

See ../_shared/TROUBLESHOOTING.md if the memory server is not reachable.
