# The engine

Immortal Chess runs on a chess engine I'm writing from scratch in Luau. It doesn't use Stockfish or any
other existing engine: Roblox can't run them, and I wanted to build my own.

The same engine will power the rules, the bots, the game analysis and the coach.

## What works today

- Board representation and legal move generation
- Castling, en passant, promotion, pins and checks
- Checkmate, stalemate, threefold repetition, the 50-move rule, insufficient material, resignation, draw by agreement and timeouts
- FEN import and export, and undoing moves
- A simple bot that looks two moves ahead and only counts material (it still lives in the game code, not in the engine)

## Under the hood

- **0x88 board:** a 16x8 array where `square & 0x88` tells in one operation whether a square is off the board. It keeps move generation simple and fast.
- **Packed moves:** each move is a single integer (from, to, promotion, flags), so move lists stay cheap in Luau.
- **Make and unmake:** moves are played and undone on one position, with no copying. This is what a search needs later.
- **Pure Luau:** the engine has no Roblox dependencies, so the same code runs on the server, on the client and in the test runner.
- **Tests outside Studio:** the suite runs with Lune from the command line, so correctness is checked without opening Roblox.

## How I check it is correct

Chess rules have a lot of special cases, so I test the move generator with **perft**. Perft counts every
legal move sequence from a position to a given depth and compares the total with published results. If
anything is wrong with castling, en passant, promotion, pins or checks, the numbers don't match.

It currently matches all 7 standard test positions, for example 4,865,609 positions from the starting board
at depth 5.

## What is planned

- Minimax search with alpha-beta pruning and move ordering
- A hand-written evaluation function (material, piece positions, king safety, pawn structure)
- Bots at different levels, from beginner to intermediate
- Game analysis that labels each move (brilliant, best, good, inaccuracy, mistake, blunder)
- A coach that gives hints while you play

## Limits

Luau scripts run with limited computing power, so this engine won't come close to Stockfish. My goal is a
solid engine for beginner and intermediate players, and analysis that catches the mistakes most of us
actually make. I'll post its estimated strength here once I can measure it properly.
