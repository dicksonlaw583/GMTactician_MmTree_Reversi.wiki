# Setup

`rm_init` initializes several important system-wide properties in its Room Creation Code:

- Calling `randomize()` (for choosing which player is black)
- Self-test the main `ReversiState` class
- Test-build a `ReversiMmTree` of depth 4 (hack for Runtime 2.3.0.401 to avoid garbage collector crash) 
- Setting up 15-20 instances of the background animation helper `obj_background_symbol` (which will persist throughout the game as decor and also as proof that the Minimax daemon is non-blocking)
- Initializing `global.mmPlies`
- Initializing the `global.userIsAi` and `global.userName` arrays, which describes the identity of the players

# UI

`System/UI` contains several objects that appear as GUI elements in the main menu.

- `obj_quitter`: Handles backspace/escape keystrokes via its overridable `onQuit()` method.
- `obj_text`: A simple text element. Text overridden using the Object Variables interface.
- `obj_text_button`: A simple text button. Text overridden using the Object Variables interface, and has an overridable `onClick()` method for triggering actions on click. The instances in `rm_menu` have these values overridden to go to `rm_game` with specified matchup settings or quit the game.