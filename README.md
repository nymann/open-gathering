# open-gathering

An open-source gym for Magic: The Gathering — a rules engine and game-state representation built for reinforcement learning and search-based agents (minimax, MCTS, ISMCTS).

Inspired by chess engine architecture: build the game-state representation first, then the move generator, then validate it with `perft`, then layer search and learning agents on top.

## Status

Scaffolding only. No rules implemented yet.

## Development

Requires Python 3.13+ and [uv](https://docs.astral.sh/uv/).

```bash
uv sync
uv run pytest
uv run ruff check
uv run ruff format --check
uv run pyright
```
