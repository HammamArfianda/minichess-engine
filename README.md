# MiniChess Engine (6×5)

A game-search engine in **C++20** for MiniChess, a chess variant on a 6×5 board. It plays through a UCI-style protocol (UBGI) and ships with a Python GUI and CLI. With alpha-beta pruning it searches 6 moves ahead about **14× faster** than plain minimax.

Final project for *Introduction to Programming II* at National Tsing Hua University (2026). The course provided the framework: the protocol layer, bitboard move generator, Zobrist hashing and GUI. I implemented the evaluation, move generation and search on top of it.

## What I built

- **Evaluation function**: material balance, plus optional piece-square tables, king tropism and mobility terms
- **Naive move generator** for every piece, checked against the bitboard generator by a differential unit test (12/12 passing)
- **Minimax** (negamax form): the correctness baseline
- **Alpha-beta pruning**: same result as minimax while skipping branches that can't change the decision
- **Principal Variation Search (PVS)** with **quiescence search**: searches captures and promotions past the depth limit so the engine doesn't stop evaluating in the middle of a trade. This is the engine's default algorithm.

## Benchmark

Time to search a position to depth 6 (`make benchmark`):

| Position | Minimax | Alpha-beta | PVS + quiescence |
| --- | --- | --- | --- |
| Opening | 283 ms | 20 ms | 55 ms |
| Middlegame | 1,764 ms | 114 ms | 883 ms |
| Endgame | 109 ms | 2.3 ms | 2.2 ms |

Alpha-beta cuts search time by about 14–15× in the opening and middlegame. PVS is slower than plain alpha-beta here because quiescence search also explores every capture sequence past depth 6. It spends that time on more accurate evaluations in tactical positions, not on a deeper main search.

<sub>Measured on a 2-core Linux machine, g++ -O3. Your numbers will differ.</sub>

## Build and run

Requires `g++` with C++20 support.

```bash
make all                     # engine, benchmark and unit tests
./unittest/build/state_test  # move-generation differential test
./build/minichess-benchmark  # per-depth timing of every algorithm
```

Play against it:

```bash
python gui/main.py                                                   # GUI with eval bar and live best line
python cli/cli.py --white human --black build/minichess-ubgi --time 2000
python cli/cli.py --white build/minichess-ubgi --black build/minichess-ubgi \
    --white-algo alphabeta --black-algo minimax --games 100 --time 2000
```

## How it's organised

```text
src/state/base_state.hpp      Abstract game interface (moves, evaluation, hash)
src/games/minichess/          MiniChess rules: move generation (naive + bitboard), evaluate(), Zobrist hash
src/policy/                   Search algorithms: minimax, alphabeta, pvs, random; registry picks one at runtime
src/ubgi/                     Protocol loop and iterative deepening
gui/, cli/                    Python front-ends that run the engine as a subprocess
unittest/                     Differential move-generation test
```

The search code never refers to pieces or squares. It only talks to `BaseState`, so the same algorithms can drive a different game.

## Rules

Standard chess pieces on a 6×5 board. Pawns move one square and promote to a queen. There is no castling, en passant or double pawn step. Capturing the king wins, and a position repeated 4 times is a draw.

```text
   a  b  c  d  e
6  k  q  b  n  r
5  p  p  p  p  p
4  .  .  .  .  .
3  .  .  .  .  .
2  P  P  P  P  P
1  R  N  B  Q  K
```

## Author

Muhammad Hammam Arfianda · Computer Science, National Tsing Hua University
