## Ncurses Boilerplate
Grumah uses the Ncurses library in order to easily interface with the terminal window.  When you start a new Grumah project,  you will need to provide some basic Ncurses boilerplate code in order to display your game properly.

Most Linux distributions include Ncurses by default. Simply adding #include <ncurses.h> is all that is required to use Ncurses.  Also, make sure to link the Ncurses library with -lncurses.
For more details including download information, check out [the author's website](https://invisible-island.net/ncurses/).

The following is a list of recommended Ncurses initialization routines.

### initscr()
In order to start Ncurses,  you must begin your program with initscr().  This is usually the first Ncurses routine called.

### cbreak()
Disables tty line-buffering.  Calling this routine is a must!

### curs_set(0)
Makes the cursor invisible.

### noecho()
Normally, the terminal echos all user input; calling noecho() disables it.

### newwin()
```C
WINDOW* newwin(int num_rows, int num_columns, begin_y, begin_x)
```

Returns a new WINDOW pointer of num_rows high and num_columns wide at position begin_y, begin_x.  All windows created reside in the stdscr (the standard screen) that is created by initscr().  Make sure to de-allocate all the windows you create by calling `endwin(WINDOW *win)` at the end of your program.

#### keypad(WINDOW *win, bool bf)
Enables the keypad for the specified window when bf = TRUE.