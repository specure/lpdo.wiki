# Move-quality marks, Replies & Strong

The Games page **engine panel** shows a small table of candidate moves. Beyond the
evaluation, each move can carry a **quality mark** (`!` / none / `?`) and — for
each move — two counts, **Replies** and **Strong**, that describe the *opponent's*
options after that move. This is the signal some strong players value in
chessdb.cn: at a glance you see not just the best move, but how **forcing** it is
(how few good replies the opponent has).

LPDO shows this for **both** engine sources:
- **chessdb.cn** — the values come straight from chessdb.
- **Lichess (Stockfish)** — LPDO **reconstructs** the same lens from Stockfish
  cloud evaluations, using the constants below.

## What the columns mean

- **Mark** (`!` / *nothing* / `?`) — the quality of *this* move.
- **Replies** — how many replies the opponent has in the database/cache after this
  move.
- **Strong** — how many of those replies are *good* (not losing ground). A **low
  Strong** number means a **forcing** line — the opponent has few real options.
- **Eval** — the evaluation after the move (side-to-move perspective for chessdb;
  White-relative for Lichess, shown as `+0.30` / `-1.15` / `M3`).

## chessdb.cn's rule (reverse-engineered)

chessdb's logic is **not documented**. Its author states the scoring parameters
are chosen *"from experience"* and that *"the code speaks for itself"* — so the
following was measured by experiment against the live API, not read from a spec.
**It may change on chessdb's side without notice.**

The mark comes from chessdb's `rank` field (`2` = `!`, `1` = normal, `0` = `?`),
and it is based on the **eval loss versus the best move** (delta), **not** the
absolute evaluation:

| Move is… | Mark | Rule |
|---|---|---|
| **Best / near-best** | `!` | the top move(s), within ≈ **0.01** |
| **Normal** | *(none)* | within **0.05** of the best |
| **Weak** | `?` | more than **0.05** behind the best |

It is genuinely this strict, and it is purely relative: in a **winning** position
(e.g. up a rook, +6.00), a move only **0.10** behind the best is still `?`. The
strong/normal line is a little fuzzy right around **0.01** — chessdb will sometimes
mark a second move that's only 0.01 behind the top move as `!` as well (two
practically-equal best moves).

### The lost-position gate

There is one absolute rule on top of the delta logic: once the position itself is
**lost**, chessdb marks **every** move `?` — there's no point implying the opponent
has good replies when you're already lost. Measured, the gate sits at roughly:

> **best move worse than ≈ −0.70** (chessdb win% below ≈ **45%**) → all moves `?`.

(This is *not* around −1.6, as one might guess — chessdb gives up on `!` much
earlier. At −0.37 the best move is still `!`; by −1.00 everything is `?`.)

### The `(xx-yy)` note

chessdb's raw note looks like `! (35-06)`. The parenthetical is
`(opponent's replies − opponent's strong replies)` after the move: here the
opponent has **35** replies, of which **6** are strong. That's exactly the
**Replies** and **Strong** columns.

## LPDO's Lichess (Stockfish) port

Lichess/Stockfish gives finer, continuous centipawn evals (and only for cached
positions). LPDO applies the same lens with these constants — **our choices**,
matched to chessdb, adjustable later (and a candidate for user settings):

| Constant | Value | Meaning |
|---|---|---|
| `STRONG_MARK_CP` | **1** (0.01) | within 0.01 of best ⇒ `!` (strong) — catches equal-best near-ties |
| `STRONG_CP` | **5** (0.05) | within 0.05 of best = normal; beyond = weak (`?`); also the "Strong" reply-count band |
| `LOST_CP` | **−70** (−0.70) | best move worse than this ⇒ lost: all moves `?`, Strong = 0 |

Applied as:
- **Mark** — `!` within **0.01** of the best line, *no mark* within 0.05, `?`
  beyond 0.05; **everything `?`** if the position is lost (`best < LOST_CP`).
- **Replies** — the opponent's replies **Lichess has cached** in the child
  position (Stockfish cloud only covers popular positions, so this is often
  blank — shown as `—`).
- **Strong** — replies **within 0.05** of the opponent's best; **0** if the
  opponent is lost after the move. (chessdb's Strong counts only moves *tied* for
  best; Stockfish's continuous evals rarely tie, so LPDO counts the "within 0.05"
  band instead — the meaningful analog of "the opponent's non-losing replies".)

Evals are perspective-corrected (Lichess reports White-relative; LPDO flips for
Black so "best" is always from the side to move).

## Caching & the reload button

Both sources are **cached for 24 hours** by the daemon (keyed by position), because
a position's evaluation is stable for far longer than that — re-querying every few
minutes just wastes requests and risks rate limits. Consequences:

- Requests are also **throttled** (spaced out) per source, so a burst of the
  per-move Replies/Strong lookups can't trip Lichess's rate limit. (Lichess 429s a
  burst; if that happens the daemon returns "unavailable" and **does not** cache
  it, so it self-heals — it is never pinned as "not in cloud".)
- The engine panel has a **reload (⟳) button**: it discards the cached result for
  the current position and re-queries the source. Use it if you think chessdb has
  recomputed the position, or to retry after a temporary "unavailable".
- A **deepen watch** also busts the cache automatically the moment chessdb revises
  the evaluations.

## Why these values may change

These constants replicate chessdb's *current, undocumented, self-described
"from experience"* behaviour. They are deliberately kept as named constants so we
can tune them — or expose them as user preferences — if the strict 0.05 weak
cutoff or the −0.70 lost gate prove too aggressive in practice.

## Sources

- [chessdb.cn API documentation](https://chessdb.cn/cloudbookc_api_en.html) — field names + `queue` only.
- [noobpwnftw/chessdb README](https://github.com/noobpwnftw/chessdb/blob/master/README.md) — "parameters … from experience", "the code speaks for itself".
- [Lichess cloud evaluation API](https://lichess.org/api#tag/Analysis/operation/apiCloudEval).
