# ♟ Immortal Chess

A chess game for Roblox, built on a chess engine I'm writing from scratch in Luau.

This repo is where I share the idea, the roadmap and my progress. The game itself is still early.

**Status:** playable prototype. 2D board with animations, sounds and piece skins; play against yourself or a simple bot.

## Why I'm making this

I've played a lot of online chess, and the thing that always bugged me was game review. You finish a game, you want to know where it went wrong, and the full analysis is locked behind a subscription or a daily limit.

At the same time, Roblox has a huge audience of players who would enjoy chess, but most chess games there are pretty basic. So the idea is simple: a proper chess platform inside Roblox (ranked games, bots, tournaments, friends) with game analysis that is free and unlimited.

The name comes from the *Immortal Game*, the famous game Adolf Anderssen won in 1851 by sacrificing almost his whole army.

## The engine

The part I'm most excited about is that the game doesn't use Stockfish or any other existing engine. I'm writing my own, from scratch, in Luau. It already knows every rule of chess and passes the standard perft tests, which count millions of move sequences and compare them with published results.

It's not going to rival Stockfish, and I'm upfront about that. The goal is a solid engine for beginner and intermediate players. Read more in [docs/ENGINE.md](docs/ENGINE.md).

## Built with

- **Luau** for everything, including a chess engine written from scratch (0x88 board, packed integer moves, make/unmake search-ready design)
- **Perft testing** to prove the move generator is correct, run with **Lune** outside Roblox Studio
- **Rojo and Git**, so the whole game lives in source files instead of a single Studio place
- **ComfyUI running locally on my PC** to generate and edit all the piece art with AI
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
