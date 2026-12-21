# Immortal Chess

A chess game for Roblox, built on a chess engine I'm writing from scratch in Luau.

This repo is where I share the roadmap and progress. The game itself is still early, so expect this page to change a lot.

## Why I'm making this

I've played a lot of online chess, and the thing that always bugged me was game review. You finish a game, you want to know where it went wrong, and the full analysis is locked behind a subscription or a daily limit.

At the same time, Roblox has a huge audience of players who would enjoy chess, but most chess games there are pretty basic. So the idea is simple: a proper chess platform inside Roblox (ranked games, bots, tournaments, friends) with game analysis that is free and unlimited.

The name comes from the *Immortal Game*, the famous game Adolf Anderssen won in 1851 by sacrificing almost his whole army.

## The engine

This is the core of the project and the part I'm most excited about.

Immortal Chess doesn't use Stockfish or any other existing engine. Roblox can't run them, and honestly, I wanted to build my own. The same engine handles:

- **Rules:** legal move generation, castling, en passant, promotion, checkmate and every kind of draw.
- **Bots:** different difficulty levels, from beginners up to intermediate players.
- **Analysis:** reviewing your games and pointing out blunders, missed tactics and better moves.
- **The coach:** hints and explanations while you play.

How it works, at least for now:

- Board representation and move generation written in Luau
- Minimax search with alpha-beta pruning, plus move ordering to search faster
- A hand-written evaluation function (material, piece positions, king safety, pawn structure)
- Correctness checked with **perft** tests, which count every reachable position to a given depth and compare them against known results

To be clear about its limits: Luau scripts run with limited computing power, so this engine won't come close to Stockfish. My goal is a solid engine for beginner and intermediate players, and analysis that catches the mistakes most of us actually make. I'll post its estimated strength once I can measure it properly.

## Progress

**December 21, 2026: first playable prototype**

The rules engine is done: it generates every legal move, including castling,
en passant and promotion, and detects checkmate, stalemate, repetition, the
50-move rule and insufficient material. I verified it with perft tests, which
count every possible move sequence and compare the totals with published
results. It matches on all 7 standard positions (4,865,609 from the starting
board at depth 5).

On top of it there is now a playable 2D board: you can play against yourself
or against a simple bot, see the legal moves for each piece, undo moves and
flip the board. The pieces are still placeholder letters and the bot only
looks two moves ahead, so it is weak.

Next up: piece art, choosing the promotion piece, move validation on the
server, a stronger bot built on the same engine, and clocks.

## Roadmap

### Phase 0: Foundations (in progress)
- [x] Rules engine with full chess rules
- [x] Perft test suite
- [x] 2D board (placeholder pieces for now)
- [x] Local games on one device
- [ ] Piece art and a layout tuned for phone, PC and console

### Phase 1: First playable version
- [ ] Online games against random players, with matchmaking across servers
- [ ] Private games with friends
- [ ] Bots at a few difficulty levels
- [ ] Bullet, Blitz and Rapid time controls
- [ ] Rating with Glicko-2
- [ ] Moves and clocks checked by the server, so you can't cheat by editing the client
- [ ] Reconnect after a disconnect, resign, offer a draw

### Phase 2: Analysis and coach
- [ ] Game review for every finished game, free and unlimited
- [ ] Move labels: brilliant, best, good, inaccuracy, mistake, blunder
- [ ] Evaluation bar and best-move suggestions
- [ ] Coach mode with hints during the game

### Phase 3: Progression
- [ ] Ranks from Bronze to Grandmaster
- [ ] Daily and weekly missions
- [ ] Rewards for playtime and daily streaks
- [ ] Levels and leaderboards

### Phase 4: Shop and battle pass
- [ ] Piece sets, boards and move effects
- [ ] Seasonal battle pass with a free track
- [ ] Cosmetic only. Nothing you buy will help you win.

### Phase 5: Tournaments
- [ ] Arena and Swiss tournaments
- [ ] Scheduled daily and weekly events
- [ ] Private tournaments for friends and clubs

### Later, maybe
Puzzles, lessons for beginners, Chess960, clubs, spectating top games, translations.

## Tech

- Roblox and Luau
- Custom engine (see above)
- Glicko-2 rating
- `MemoryStoreService` and `TeleportService` for cross-server matchmaking
- `DataStoreService` for profiles, ratings and items

## Feedback

If you have ideas or find something broken, open an [issue](../../issues).

---

<sub>Immortal Chess is an independent project, not affiliated with Roblox Corporation.</sub>
