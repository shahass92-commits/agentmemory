---
name: save
description: Short-form command that saves an insight, decision, or learning to agentmemory's long-term storage with searchable concept tags. Use when the user types "/save" or gives a terse "save" instruction with no other context, and a fuller "remember"-style phrasing was not used.
argument-hint: "[what to save]"
user-invocable: true
---

The user wants this saved to long-term memory: $ARGUMENTS

## Quick start

```json
memory_save {
  "content": "We rotate JWT refresh tokens on every use; the old token is revoked server-side in auth/refresh.ts.",
  "concepts": "jwt-refresh-rotation, token-revocation, auth-flow",
  "files": "src/auth/refresh.ts"
}
```

Expected output:

```text
Saved memory abc12345 with 3 concepts: jwt-refresh-rotation, token-revocation, auth-flow.
```

## Why

`/save` is the shortest possible entry point into memory: one word, no framing.
Because the trigger carries so little context, lean on the surrounding
conversation to recover the insight rather than asking the user to restate it.

## Workflow

1. If `$ARGUMENTS` is empty, pull the core insight, decision, or fact from the
   immediately preceding conversation turn instead of asking the user to repeat it.
2. Extract 2-5 lowercased concept phrases. Prefer specific over generic
   (`jwt-refresh-rotation` beats `auth`).
3. Extract referenced file paths (absolute or repo-relative). Empty if none.
4. Call `memory_save` with `content`, `concepts` (comma-separated string), and
   `files` (comma-separated string). In a multi-agent setup pass `agentId` so
   the memory lands in the right agent's scope.
5. Confirm the save and echo the concepts so the user knows the retrieval terms.
6. To update a fact, save the corrected version outright: near-duplicate content
   supersedes the old record, which leaves recall but stays in the version chain.

## Anti-patterns

WRONG: asking "save what?" when the prior turn already states the fact to save.

RIGHT: inferring content from the prior turn and confirming the saved concepts afterward.

## Checklist

- Content preserves the user's phrasing, not a paraphrase.
- Concepts are specific, lowercased, 2-5 items.
- File paths are real references, not guesses.
- Confirmation echoes the exact concepts tagged.

## See also

- `remember`: the full-phrasing form of this same save operation.
- `recall`: retrieve what you save here.
- `forget`: remove a memory you saved by mistake.
- `memory-discipline`: when to save unprompted.

## Troubleshooting

See ../_shared/TROUBLESHOOTING.md if `memory_save` is not available.
