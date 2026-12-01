# Assistance record (REFERENCE EXEMPLAR: complete only if assistance was used)

No specific AI tool is required; manual completion is equally valid.

| Field | Record |
|---|---|
| Tool category (chat assistant / agent / none) | Chat assistant |
| Prompt or request summary (no personal data, no credentials) | "Draft node:test cases for a hint endpoint: permitted move, valid-shaped illegal move, timeout fallback, no permitted action. Use node:assert/strict and import from ../dist." |
| Context supplied and context excluded | Supplied: the `Envelope`/`Outcome` type names and the reference board layout. Excluded: the rest of the repo, the evidence files, and any identifiers |
| Files the assistance changed (from the diff) | `tests/hint-flow.test.mjs` only (first draft) |
| What I inspected and the independent checks I ran myself | Read every assertion. Ran the tests against a deliberately broken validator to confirm they fail (red), then against the real code (green) |
| What I rejected or corrected, and why | Rejected one expected value that had been copied from the function's own output, because it was not independent. Replaced it with the move derived from the board. Removed a test that called a live model URL, because no live calls are allowed |

> **Look-for:** a prompt summary that contains no personal data; generated files named from the diff;
> evidence that the learner **checked** the output (red/green) and corrected it. If no assistance was
> used, write "none" and nothing else.
