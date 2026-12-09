# Changelog

All notable changes to this project will be documented in this file.

## [1.3.2] - 2026-12-09

### Changed
- Picks up game-common 1.26.0: countdowns and timers measure fractions of a
  second (a round ends on time), and in the board zoom several short drags
  add up.

## [1.3.1] - 2026-12-09

### Changed
- Picks up game-common 1.25.0: board zoom with clue bands on every side,
  board refreshes through the screen.
- Thick grid lines from the shared Display setting (title-bar menu →
  Display) now reach the grid, the domino outlines, the barriers and the
  pair table. Thin grid lines draw exactly as before.

## [1.3.0] - 2026-12-09

### Added
- Records (menu → Records): puzzles solved, best time per size and level, and
  the streak of days with a puzzle solved. A puzzle solved with a hint or with
  the solution shown does not count. A Daily Challenge solved is reported to
  the Dashboard, which marks it done on the solve rather than on launch.

### Changed
- Picks up game-common 1.24.0: the shared Display setting (larger text,
  thicker grid lines, landscape controls on the left), Records and Daily
  Challenge solves, board zoom where cells are small.


## [1.2.9] - 2026-12-09

### Changed
- Picks up game-common 1.23.0: timers and play time stop while the reader
  sleeps, and a saved game that can no longer be read offers to start a new
  one instead of keeping the game from opening.

## [1.2.8] - 2026-12-09

### Changed
- Picks up game-common 1.22.1: the category table knows the games released
  on 2026-11-30. No change to this game.

## [1.2.7] - 2026-11-30

### Changed
- Picks up game-common 1.22.0: grid topology and hexagon drawing for the new
  board variants, and the Daily Challenge's board of the day. No change to
  this game.

## [1.2.6] - 2026-11-24

### Changed
- Picks up game-common 1.20.0: a deferred action no longer runs once the
  game is closed or a new game has started, and the game is saved a few
  seconds after a move instead of after every one, and at once on close,
  suspend or power-off.

## [1.2.5] - 2026-11-24

### Changed
- Picks up game-common 1.19.0: with the Dashboard installed, the title bar's
  close icon becomes a house that goes back to it.

## [1.2.4] - 2026-11-24

### Changed
- Picks up game-common 1.18.0: a status line cut off with "…" opens in full
  when tapped, so a long hint can be read.

## [1.2.3] - 2026-11-18

### Changed
- Picks up game-common 1.17.0 (a board redraw fix used by chess, binairo and
  tatami; no change in this game).

## [1.2.2] - 2026-11-18

### Fixed
- Tapping a cell shows the selection at once.

## [1.2.1] - 2026-11-12

### Changed
- Picks up game-common 1.16.0: games for two readers (new Two readers
  category) and the shared Start / Join dialog.

## [1.2.0] - 2026-11-05

### Changed
- Hard no longer needs a guess. Until now every Hard grid could only be
  finished by trying a domino and seeing it fail ("what if it were
  here?"). Hard now takes the same reasoning as Medium ("every place left
  for this pair uses this cell"), but several times as often: Medium needs
  it 1 to 3 times, Hard at least 3 to 7 times depending on the size.
- The hint only gives dominoes found by that reasoning. On a Hard game
  saved by an older version, when the reasoning finds nothing it reveals the
  next domino instead.
- Hard grids, and some Medium ones, differ from those of 1.1.x for the same
  seed, so the Daily Challenge may show a different Dominosa grid once.
- Faster generation: the grader keeps a work list instead of rescanning the
  grid, and reuses its tables from one try to the next. Worst case over 50
  seeds on a desktop: Hard ~0.1 s (up to ~1.8 s when LuaJIT's compiler
  thrashed) → ~35–60 ms; Medium under 11 ms. Same puzzles for the same seed.

## [1.1.2] - 2026-11-04

### Fixed
- A game no longer crashes when an outdated plugin is installed alongside:
  shared modules left behind by an older plugin are replaced by this
  plugin's own copy instead of being used as they are.

## [1.1.1] - 2026-11-04

### Changed
- Uses less memory: the game loads when you open it, not when KOReader
  starts, so it no longer takes memory or startup time while unplayed.

## [1.1.0] - 2026-11-04

### Changed
- Hard puzzles build about twice as fast (max digit 6: up to 0.3 s on a
  desktop, now under 0.07 s): the one-step trials go on from where they
  found something instead of starting over. Same puzzles as before.
- A "Generating puzzle…" progress bar shows when a puzzle takes more than a
  moment. Needs game-common 1.12.0.

## [1.0.3] - 2026-11-03

### Changed
- Picks up game-common 1.11.0: the shared on-screen keyboard (where used)
  gives every key the same letter size, and the no-repeat history helper.

## [1.0.2] - 2026-11-02

### Changed
- Picks up game-common 1.10.0: the shared Tools → Games menu also lists
  the games' new "· multiplayer" entries under Party & quiz.

## [1.0.1] - 2026-11-02

### Changed
- Listed under **Tools → Games**, grouped by category, instead of its own
  entry in the Tools menu (game-common 1.9.1).

## [1.0.0] - 2026-10-30

### Added
- First release: Dominosa with four sizes (digits 0-3 to 0-6) and three
  difficulty levels.
- Puzzles are generated with a guaranteed unique solution: the numbering is
  hill-climbed until a graded logical solver cracks it at exactly the chosen
  difficulty (singles / shared cell / one-step trial).
- Tap a border (or two neighbouring cells) to place a domino, hold a border
  to mark it as "no domino here".
- Pair table under the board showing used pairs and duplicates.
- Hint button driven by the solver: it offers a domino the logic forces from
  your current position, after first pointing out any wrong domino.
- Check, Undo, Clear All, timer, and auto-save of the game in progress.
