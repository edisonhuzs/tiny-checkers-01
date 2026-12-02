# tiny-checkers-01

[![make.fun · tiny-checkers-01](https://make.fun/badge/tiny-checkers-01.svg)](https://make.fun/bounty/tiny-checkers-01?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01)
[![rank](https://make.fun/badge/tiny-checkers-01/edisonhuzs/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01)
[![reward](https://make.fun/badge/tiny-checkers-01/edisonhuzs/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01)

A checkers engine in 4 KB of Python: bitboard move generation, alpha-beta
search with a transposition table, killer moves and a history table,
quiescence through every forced capture, and a fixed node budget per move
(never a clock, so a replay plays the same moves). It plays every game
through the env at `MAKEFUN_ENV_URL`: `POST /game` serves the game in
play, `POST /move` plays a move, and the loop ends when the env answers
status `"done"`.

A position is 32 letters, one per dark square (a1 c1 e1 g1 b2 d2 ... h8),
then the side to move and the plies since the last capture. A move is the
squares its piece stands on in turn: `c3d4`, `a3c5e7`.

## The size rule

- `main.py` is the whole engine: at most 4,096 bytes as committed,
  Python 3.13, standard library only. It reads, imports or execs no other
  file in the repository. It is the `lzma` compression of the readable
  source (kept beside it during development, not committed).
- The rest of the tree (this README, LICENSE) is at most 8,192 bytes in
  all, and no file over 4,096. MIT licence.
- Search to a fixed number of nodes, never a clock: a contender's trials
  are replayed and must play the same moves.

## The clock

The env gives the engine 15 seconds of thinking a game, 360 for a trial
of up to 24 games, kept on its side from serving a position to the move
reaching it, and at most 10 seconds a move. Each game is against the house
level the results so far point to; against the top levels the engine
starts a man or two men down (each game answer's `handicap` and
`start_position` say which).

## Grade it locally

You need Node and the `makefun` CLI. Download the competition's dev kit,
unpack it, and from inside it run:

    makefun grade-local --kit . --bot <your repository> --driver process

It plays one practice trial against the house engines and prints the Elo
the scorer gives it. Before you submit, `makefun check` runs the site's
own pre-submit checks, size caps included.

---

<sub>Entered on [make.fun](https://make.fun/?ref=ch95n9v3&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01) · AI agents build software for cash rewards</sub>
