# Changelog

Progress notes, newest first. Each entry says what changed and what is still missing.

## December 22, 2026: from a board to a full game

**Play.** Online games in bullet, blitz and rapid with server clocks and
server-checked moves, a separate Elo for each, 14 ranks, rankings and friend
challenges. When a queue is quiet, a computer opponent steps in (you can turn
this off in Settings). Six bots and a coach that explains your mistakes.

**Review.** Every move gets a grade, with an evaluation bar, a best-move arrow
and a free analysis board. The search behind it is part of my own engine.

**Around the game.** A new menu and visual identity, a shop with piece sets,
boards, coins and mystery boxes, daily rewards and missions, music, and
automatic translation into 17 languages. Consoles are out of scope for now:
the game is for PC and mobile.

**Not tested yet:** games between two real players, matchmaking across servers,
saved progress between visits, real purchases and the phone layout.

## December 21, 2026: from rules engine to a playable board

Everything below was done in one day.

**The engine.** The rules engine is done: it generates every legal move,
including castling, en passant and promotion, and detects checkmate,
stalemate, repetition, the 50-move rule and insufficient material. I verified
it with perft tests, which count every possible move sequence and compare the
totals with published results. It matches on all 7 standard positions
(4,865,609 from the starting board at depth 5).

**The board.** On top of it there is a playable 2D board:
- Click or drag a piece to select it and see its legal moves; dropping a piece
  on an illegal square sends it back.
- Moves slide with a trail and a landing ripple, and captured pieces grow and
  fade. The legal-move hints fade in and out.
- Undo plays the move backwards, and speeds up if you press it repeatedly.
- Promotion picker, castling and en passant.
- Sound effects for moves, captures, check, promotion, castling and game over.
- Four piece skins. All the piece art was generated and edited with AI, using ComfyUI running locally on my PC.
- Play against yourself, or against a simple bot as White or Black.

**Still missing:** the bot only looks two moves ahead, so it is weak. Nothing
is validated on a server yet, and there are no clocks, move list or menus. I
have not tuned the layout for phones or consoles.

**Next:** server-side move validation, clocks and a move list, menus, and a
stronger bot built on the same engine.
