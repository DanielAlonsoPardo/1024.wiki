Ten24
=========
## Game
  + user input
    + [✓] moves
    + [✓] reset
  + [✓] game replay
  + [✓] rng seeding
  + [✓] game state
## Game_replay
## Engine
  + Hooks
    + [✓] on_slide
    + [✓] on_combine
    + [✓] on_place
    + [✓] on_

Ten24Board
========
  - This provides the element that contains the game and all controls for it
  - It must have user input handling and it must update the game with it.
  - so on construction, you set up a new game, hook it up to the display,
      then wait for input and execute it.
## Game
## Display
  - the best way to update the display is probably via hooks on the actual game.
  + Shows the game
    + numbers
    + score
  + Defines animations for sliding, combining, etc
    + [✓] sliding
    + combining
    + appearing


scoreboard
==========
  - api -> input user, run input log, run seed. get score.


accounts
========
  - email verification
    - email sending
    - verification link
  

hosting
=======
- server
- domain

