# Changelog

Progress notes, newest first. Each entry says what changed and what is still missing.

## December 26, 2026: puzzles, spectating and a lot more to collect

**Puzzles.** More than 3,000 positions from the
[Lichess puzzle database](https://database.lichess.org/#puzzles) (CC0), by
rating and theme, with a puzzle of the day and their own ranking.

**Watching.** Watch friends and ranked players while they play, see how many
are watching you and cheer with confetti.

**Collecting.** New piece sets, boards and capture effects, a new mythic
rarity with its own sounds and animations, a featured bundle and an optional
VIP pass. The season pass has many more missions.

**Playing.** A new top rank, Immortal. The bots were rebalanced because they
played stronger than their rating showed, and draw offers are now a card in
the side panel.

**Popensi Patrov Chess** grew: more rules, animated scenes and a host who
comments on the game.

**Tested.** Online play and the mobile layout are tested and working.

## December 23, 2026: deeper analysis, a season pass and more ways to play

**A stronger engine.** Game review now runs on a new, deeper search that I
added next to the rules engine. It recognises named openings, and for the best
and worst moves it explains why, using only what is on the board and in the
line it calculated. Moves have their own grades: Immortal, Masterful, Solid,
Shaky, Slip and Disaster.

**Smarter bots and coach.** Bots no longer play random moves: they search and
then make mistakes that fit their level. The coach says what each move does in
plain words.

**Progression and cosmetics.** A free season pass with 30 levels,
capture effects with their own sounds, win streaks, holiday gifts and a
guaranteed new item after several duplicates in a row.

**Playing with people.** Rematches, friend challenges across servers, voice
chat only with your opponent, fairer matchmaking and a way to report suspected
cheating, which the engine checks before anyone reviews it.

**Just for fun.** Popensi Patrov Chess, a separate mode with its own silly
rules.

**Also new.** A move list, a viewer for earlier moves during a game, and
Spanish texts written by hand.

**Not tested yet:** games, voice chat and matchmaking between two real
players, real purchases and the phone layout.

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
