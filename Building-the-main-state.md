# Data-Oriented Game Development

With action-oriented games, most GM users will likely be used to the model where object instances drive the main logic of a game. However, Reversi is not an example of one. Its focus is on the *abstract data* that underlies the visual presentation --- it is a *data-oriented* game. **As a result, the project begins by developing the self-contained, purely abstract game state class.** Only after this is complete do input detectors, controllers and "dumb" visual elements (i.e. containing no game logic) get introduced.

# The Accessory Types

Recall from [the documentation for GMTactician: Minimax Devkit](https://github.com/dicksonlaw583/GMTactician_MmTree/wiki/Defining-Your-Game) that the main state should implement 5 types to describe the game. The first 4 types are as follows:

## `Move`
A move is denoted by a board square number (see the scheme for the board below).

## `Player`
Black will be denoted as +1 and white as -1. Then the opponent of `p` will be denoted `-p`. Also, blank squares will be denoted 0.

## `Memo`
With 8x8=64 cells on the board and 1 last cell for the current player, a memo will take the form of a 65-entry array.

## `PlayoutResult`
The playout result is simply a numeric sum of all squares on the board. Notice that this is a positive number when black wins, a negative number when white wins, and 0 in case of a tie.

# The Main State (`ReversiState` in `Reversi_classes`)

The main state has a `board` field for the current board layout, and a `player` field for the current player.

While a naive implementation would naturally use a 2D array for `board`, it is much more efficient instead to use a 1D array in row-major order. For a standard 8x8 Reversi board, the 1D array index representing each square is shown below:

| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
| 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
| 24 | 25 | 26 | 27 | 28 | 29 | 30 | 31 |
| 32 | 33 | 34 | 35 | 36 | 37 | 38 | 39 |
| 40 | 41 | 42 | 43 | 44 | 45 | 46 | 47 |
| 48 | 49 | 50 | 51 | 52 | 53 | 54 | 55 |
| 56 | 57 | 58 | 59 | 60 | 61 | 62 | 63 |

## Test-Driven Development

Each of the [9 required methods for randomness-free games](https://github.com/dicksonlaw583/GMTactician_MmTree/wiki/Defining-Your-Game#state) was developed with a corresponding test in `reversi_test_all`. This helps reduce the incidence of errors and omissions, which often cascade out of control if called hundreds or thousands of times by the MCTS engine. The testing framework is provided by [GMAssert 2](https://github.com/dicksonlaw583/gmassert2/).

This table shows the 9 required methods and their corresponding test scripts, in the order that I chose the implement them:

| Method | Test | Comment |
| --- | --- | --- |
| `readMemo` | `reversi_test_read_memo` | Easy to do due to 1D row-major format. |
| `getMemo` | `reversi_test_get_memo` | Natural follow-up to `readMemo`. |
| `clone` | `reversi_test_clone` | Natural follow-up to memo methods. |
| `getCurrentPlayer` | `reversi_test_get_player` | Very easy for full-information, randomness-free games. |
| `getPlayoutResult` | `reversi_test_get_playout_result` | Usually the second most complicated, but due to the +1/0/-1 scheme, it is just a simple sum over a 1D array. |
| `isLegal` | `reversi_test_is_legal` | At this point, the helper method `_probe` is implemented to help check for flips in a given direction (recall that a piece placement is only legal when it causes at least one flip). `isLegal` Happens to be its most trivial application, looped over 8 compass directions. |
| `getMoves` | `reversi_test_get_moves` | Looped application of `isLegal` over the board, simply return an array of moves that get verified by `isLegal` as legal. **Very important to test thoroughly, especially edge cases.** |
| `isFinal` | `reversi_test_is_final` | Simple variation of `getMoves`. |
| `applyMove` | `reversi_test_apply_move` | Usually the most complicated of all the methods, but here is just a variation of `isLegal` plus flipping affected pieces, adding the played piece and changing the player. **Very important to test thoroughly, especially edge cases.** |

# The Inherited Minimax Tree (`ReversiMmTree` in `ReversiTree_classes`)

Because `PlayoutResult` is numeric and also a good heuristic at all stages of the game, it turns out that no custom additions are needed. For future-proofing purposes, the project inherits `ReversiMmTree` off `MmTree` and uses `ReversiMmTree`, instead of using `MmTree` directly in-game.

```
function ReversiMmTree(_state, _maxDepth) : MmTree(_state, _maxDepth) constructor {
}
```
