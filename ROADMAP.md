# Roadmap

Where Immortal Chess is going, phase by phase. The order can change as I learn what works.
For what has already been done, see the [changelog](CHANGELOG.md).

**Legend:** `[x]` done, `[ ]` not yet.

### Phase 0: Foundations (in progress)
- [x] Rules engine with full chess rules
- [x] Perft test suite
- [x] 2D board with animations and sounds
- [x] Local games on one device
- [x] Piece art, with several skins
- [ ] Layout tuned for phone, PC and console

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
- Custom chess engine, see [docs/ENGINE.md](docs/ENGINE.md)
- Glicko-2 rating
- `MemoryStoreService` and `TeleportService` for cross-server matchmaking
- `DataStoreService` for profiles, ratings and items
