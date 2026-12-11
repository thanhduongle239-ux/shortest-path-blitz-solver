# Shortest Path Blitz — Fastest Exact Solver

[![make.fun · u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6](https://make.fun/badge/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6.svg)](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)
[![rank](https://make.fun/badge/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6/thanhduongle239-ux/shortest-path-blitz-solver/rank.svg)](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)
[![reward](https://make.fun/badge/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6/thanhduongle239-ux/shortest-path-blitz-solver/reward.svg)](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)

Entry for the make.fun bounty
[Shortest Path Blitz: Fastest Solver Wins](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)
— a Python 3.13 exact single-source shortest path solver (stdlib only, no network).

## Run

```bash
python3 main.py < input.txt
```

## Input / output

- Input: first line `N M Q`, then `M` lines `u v w` (directed edge, non-negative
  integer weight), then `Q` lines `s t` (query: shortest distance from `s` to `t`).
- Output: one line per query — the exact minimum total weight, or `-1` when `t`
  is unreachable from `s`.

Example:

```
4 4 2
0 1 3
0 2 1
2 1 1
1 3 2
0 3
2 3
```

Output:

```
4
3
```

## Method

- **Parse:** whole-stdin parse via the `json.loads()` trick (translate whitespace
  to commas) — fastest parser benchmarked here (~124 ms vs ~249 ms for
  `map(int, data.split())` on a 7.3 MB input).
- **Graph:** CSR (compressed sparse row) built in two linear passes.
- **Queries:** grouped by source; one Dijkstra per distinct source, with early
  exit once every target of that source is settled.
- **Core:** Dial's bucket algorithm (bucket width = max edge weight + 1) with a
  min-heap of *active bucket distances*, so empty distance ranges are jumped
  over instead of scanned one by one. Plain Dial beats heapq on dense random
  graphs but explodes on sparse/chain graphs (empty-bucket scan); the heap of
  active buckets keeps it fast on both.

## Measured times (best of 3, `time.process_time`, this VM)

| Case | N / M / Q (sources) | Time |
| --- | --- | --- |
| c1 | 200 / 1k / 20 (5) | 1.4 ms |
| c2 | 1k / 5k / 50 (10) | 11.6 ms |
| c3 | 5k / 25k / 100 (10) | 66.0 ms |
| c4 | 10k / 50k / 200 (20) | 238.8 ms |
| single | 50k / 250k / 1 (1) | 252.2 ms |
| tiny weights | 20k / 100k / 500 (20) | 500.9 ms |
| big | 100k / 500k / 1000 (10) | 2,993 ms |

Reference: live leaderboard 11/12/2026 — 1st 73.5 ms, 3rd 87.6 ms
(4,741 entries). This solver is competitive on small/medium cases but not on
large ones, so it was **not submitted**.

## Correctness

Cross-checked against Floyd–Warshall on 200 random small graphs (including
zero-weight edges, self-loops, unreachable pairs, `s == t`) plus edge cases
(`Q = 0`, `M = 0`, `N = 1`): 0 mismatches. Output also agrees with an
independent heapq Dijkstra on every large benchmark input.
