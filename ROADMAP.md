# Roadmap

Where Immortal Chess is going, phase by phase. The order can change as I learn what works.
For what has already been done, see the [changelog](CHANGELOG.md).

**Legend:** `[x]` done, `[ ]` not yet.

### Phase 0: Foundations (done)
- [x] Rules engine with full chess rules
- [x] Perft test suite
- [x] 2D board with animations and sounds
- [x] Local games on one device
- [x] Piece art, with several skins

### Phase 1: First playable version (done)
- [x] Online games against other players, with moves and clocks checked by the server
- [x] Bullet, blitz and rapid, each with its own Elo rating
- [x] Six bots
- [x] Resign, draw offers and reconnecting
- [x] Challenges between friends, rematches and matchmaking across servers (built, not tested yet)
- [x] Voice chat with your opponent (built, not tested yet)
- [x] Reports for suspected cheating
- [x] Online play tested
- [x] Mobile layout tested

### Phase 2: Analysis and coach
- [x] Game review, free and unlimited
- [x] Move labels: brilliant, best, good, inaccuracy, mistake, blunder
- [x] Evaluation bar, best-move arrow and free analysis board
- [x] Coach mode with explanations during the game
- [x] A stronger search for game review, with openings and explanations
- [ ] Measure the playing strength of the engine and the bots

### Phase 3: Progression
- [x] 15 ranks, from Wood to Immortal
- [x] Puzzles, with a puzzle of the day and their ranking
- [x] Watching friends and ranked players
- [x] Daily missions, daily rewards and playtime rewards
- [x] Rankings

### Phase 4: Shop and season pass
- [x] Piece sets and boards, coins and mystery boxes with listed odds
- [x] Season pass, free for everyone
- [x] Optional VIP pass
- [x] Capture effects

### Extra modes
- [x] Popensi Patrov Chess, a mode with joke rules

### Phase 5: Tournaments
- [ ] Arena and Swiss tournaments
- [ ] Scheduled daily and weekly events
- [ ] Private tournaments for friends and clubs

### Later, maybe
Lessons for beginners, Chess960 and clubs.

## Tech

- Roblox and Luau
- Custom chess engine, see [docs/ENGINE.md](docs/ENGINE.md)
- Elo rating
- `MemoryStoreService` and `TeleportService` for cross-server matchmaking
- `DataStoreService` for profiles, ratings and items
