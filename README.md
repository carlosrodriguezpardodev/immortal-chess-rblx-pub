# ♟ Immortal Chess

![Immortal Chess](images/banner.jpg)

A chess game for Roblox, built on a chess engine I'm writing from scratch in Luau.

This repo is where I share the idea, the roadmap and my progress. The game is for PC and mobile and is still in development.

**Status:** in development, being prepared for testers.

## The game today

- Online games in bullet, blitz and rapid, each with its own Elo, and 15 ranks from Wood to Immortal
- Computer opponents step in when a queue is quiet
- Six bots and a coach that explains what each move does
- Game review, free and unlimited: move grades, named openings and the reason behind the best and worst moves
- Puzzles from the Lichess database, with a puzzle of the day
- Watching friends and ranked players live
- A free season pass, piece and board skins, capture effects, daily rewards and missions
- Rematches, friend challenges and voice chat with your opponent
- Popensi Patrov Chess, an extra mode with silly rules

![Main menu](images/menu.jpg)

![Item shop](images/shop.jpg)

![Season pass](images/season-pass.jpg)

## Why I'm making this

I've played a lot of online chess, and the thing that always bugged me was game review. You finish a game, you want to know where it went wrong, and the full analysis is locked behind a subscription or a daily limit.

At the same time, Roblox has a huge audience of players who would enjoy chess, but most chess games there are pretty basic. So the idea is simple: a proper chess platform inside Roblox (ranked games, bots, tournaments, friends) with game analysis that is free and unlimited.

The name comes from the *Immortal Game*, the famous game Adolf Anderssen won in 1851 by sacrificing almost his whole army.

## The engine

The part I'm most excited about is that the game doesn't use Stockfish or any other existing engine. I'm writing my own, from scratch, in Luau. It knows every rule of chess, passes the standard perft tests, and also searches for moves: it powers the bots, the coach and the game review.

It's not going to rival Stockfish, and I'm upfront about that. The goal is a solid engine for beginner and intermediate players. Read more in [docs/ENGINE.md](docs/ENGINE.md).

## Built with

- **Luau** for everything, including a chess engine written from scratch (0x88 board, packed integer moves, make/unmake, alpha-beta search)
- **Perft testing** to prove the move generator is correct, run with **Lune** outside Roblox Studio
- **Rojo and Git**, so the whole game lives in source files instead of a single Studio place
- **ComfyUI running locally on my PC** to generate and edit piece art and menu illustrations with AI
- **ChatGPT** for the promotional thumbnails
- AI-assisted development, directed and reviewed by me

## Where to look

| | |
|---|---|
| [ROADMAP.md](ROADMAP.md) | What I plan to build, phase by phase |
| [CHANGELOG.md](CHANGELOG.md) | What has been done so far |
| [docs/ENGINE.md](docs/ENGINE.md) | How the engine works and how I test it |

## Feedback

If you have ideas or find something broken, open an [issue](../../issues).

---

<sub>Immortal Chess is an independent project, not affiliated with Roblox Corporation.</sub>
