# Plan out game UI
  + Figure out tech
  - [looked up someone else's implementation](https://github.com/gabrielecirulli/2048/)
  - the original one uses css animations and so will I
## ToDo
  + Board
  + Pieces
    + Colors for each piece value
  + Victory/loss screen
  + Reading from board
  + Animations
    + Sliding a piece
    + Combining pieces

- kay I just found out there's no smooth animating a grid item into another grid spot. So that's out the window.
- implement the board with absolute positioning instead of grid
- the thing were looking for is called optional chaining (?. )
+ need to provide hooks in the engine for the ui to work

- how to focus a div
  1. give it a tabIndex to enable focusing it
  2. create a ref to it like `this.exampleRef = React.createRef()` in the constructor;
  3. put a `ref={ this.exampleRef }` in the div when rendering it
  3. call `.current.focus()` on it when adequate (perhaps `componentDidMount` or `componentDidUpdate`)

Design notes
------------
- gotta think about how to make it testable from the start, as part of the architecture
  - i got bogged down when i started to test Ten24Board and then changing previous tests was a pain
- try enforcing a top-down approach next time
  - implementing from bottom to top makes testing a bit messier... i think
- go for any size board next time (Game and Ten24Board only really support size 4)
- find a good logging solution and throw exceptions



- [✓] add `combined` to `number` structure
- [✓] update `slideNumber`
- update scss
  - [✓] change slide_dir classes
    - [✓] change to `slide_from_<dir>`
  - [✓]add `combined` class
  - [✓]enable animations
  - change tile background on number value
    - done up to 1024

- [✓] `combineNumbers`

- engine hooks
  - on_reset

- fix focus onto board permanently

- scoreboard

- [✓] add scss support