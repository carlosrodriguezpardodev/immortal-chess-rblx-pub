# Changelog

Progress notes, newest first. Each entry says what changed and what is still missing.

## December 21, 2026: first playable prototype

The rules engine is done: it generates every legal move, including castling,
en passant and promotion, and detects checkmate, stalemate, repetition, the
50-move rule and insufficient material. I verified it with perft tests, which
count every possible move sequence and compare the totals with published
results. It matches on all 7 standard positions (4,865,609 from the starting
board at depth 5).

On top of it there is now a playable 2D board: you can play against yourself
or against a simple bot, see the legal moves for each piece, undo moves and
flip the board.

**Still missing:** the pieces are placeholder letters, the bot only looks two
moves ahead (so it is weak), promotion always gives a queen, nothing is
validated on a server yet and there are no clocks.

**Next:** piece art, choosing the promotion piece, server-side move
validation, a stronger bot built on the same engine, and clocks.
