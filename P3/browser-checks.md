# P3 real-browser checks (REFERENCE EXEMPLAR)

| Check | Steps | Expected | Observed (date, browser) |
|---|---|---|---|
| Loading | `MODE=timeout`; click Hint | "Loading advice..." and Hint disabled; move buttons still work | EXAMPLE 2026-xx-xx, Chromium: "Loading advice..." shown, Hint greyed out; East moved (5 moves left) while loading. Screenshot `loading.png` |
| Unavailable server | Load page, stop the server (Ctrl+C), click Hint, then East | "Advice unavailable; keep playing."; East still moves | Message shown; East moved (0,0)→(1,0). Screenshot `unavailable.png` |
| Stale state | `MODE=timeout`; click Hint, then move or Reset before it returns | "State changed while waiting; request fresh advice."; old advice not shown | Tested **both** a move and a Reset during the wait. The stale message appeared both times and the old suggestion never rendered |
| Advice does not move | Note moves remaining; click Hint | Same moves remaining, position, score, collected | Before: (0,0), 6, 0, []. After Hint: (0,0), 6, 0, [] (from the "Complete state" panel) |
| Your visible change | Allowed moves + why the hint is permitted | At (1,0): lists east, west; says the hint "east" is permitted because it is in the server's allowed list | Matched. Screenshot `allowed-moves.png` |

> **Look-for:** observations written as what was actually seen (state values, exact messages), dated,
> with the browser named. The stale check is shown for a Reset, not only a move. These are real-browser
> checks; the fixed suite does not cover the new DOM component.
