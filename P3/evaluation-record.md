# P3 advice evaluation record (REFERENCE EXEMPLAR)

Automatic checks (shape, legality, unchanged state) and human usefulness judgments are recorded
separately. A local stub validates the application flow; it does not establish real model quality. Label
any previously recorded model example explicitly as **recorded**.

Reference board: start (0,0), wall (1,1), treasure t1 (2,0), exit (2,2), 6 moves. Shortest win:
E, E, S, S (4 moves).

| Case | State (position, moves, collected, status) | Mode | Actual suggestion + explanation | Legal? (automatic) | Helpful? (human) | Why (board fact / consequence) |
|---|---|---|---|---|---|---|
| Initial state | (0,0), 6, [], playing | success | east: "Treasure is two squares east" (EXAMPLE text; paste yours) | Yes | Yes | East starts the shortest route (E, E, S, S = 4 moves). South is legal but costs extra moves around the wall |
| Beside a wall | (1,0), 5, [], playing | success | east: "Continue east to the treasure" | Yes | Yes | South would hit the wall at (1,1) and be rejected. East reaches t1 next move |
| Near goal | (2,1), 3, [t1], playing | success | south: "Exit is directly south" | Yes | Yes | South wins with t1 held. North is legal but wastes a move |
| Completed game | (2,2), 2, [t1], won | success | null: "No action available" | Yes (null expected) | Yes | No move is permitted after a win. Showing a move would mislead |
| Deliberately irrelevant explanation | (0,0), 6, [], playing | irrelevant | east: explanation unrelated to the board (paste it) | **Yes** | **No** | The move is legal, but the explanation gives the player no board fact. Legality alone is not usefulness |

Source of each row: **local stub** (deterministic adapter response). No row is a live model result. Any
earlier real-model example would be added here labelled **recorded**.

> **Look-for:**
> * At least the four required states plus the irrelevant case.
> * Legal (automatic) and Helpful (human) kept in **separate** columns, with at least one row where they
>   disagree.
> * "Why" cites a board fact (wall, treasure, exit, budget), not "seems good".
> * No claim about real model quality from stub output.
