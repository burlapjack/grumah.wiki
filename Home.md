# Ncurses Boilerplate

Grumah uses the Ncurses library in order to easily interface with the terminal window.  When you start a new Grumah project,  you will need to provide some basic Ncurses boilerplate code in order to display your game properly.

Most Linux distributions include Ncurses by default. Simply adding #include <ncurses.h> is all that is required to use Ncurses.  Also, make sure to link the Ncurses library with -lncurses.
For more details including download information, check out [the author's website](https://invisible-island.net/ncurses/).

The following is a list of Ncurses initialization routines.

## Required Commands

### initscr()
Starts Ncurses by initializing the standard screen, aka, stdscr.  Usually this is the first function that is called.

### endwin()
Ends Ncurses.  Call this right before the program ends.

## Optional Commands

### cbreak()
Disables tty line-buffering.  Strongly recommended.

### curs_set(0) 
Makes the cursor invisible.

### noecho()
Normally, the terminal echos all user input; calling noecho() disables it.

### newwin(int nrows, int ncols, int y, int x)
Returns a new WINDOW pointer of nrows high and ncols wide at position y, x.  All windows created reside in the stdscr (the standard screen).  Make sure to de-allocate all the windows you create by calling `endwin(WINDOW *win)` at the end of your program.  Though you could run an entire game in the stdscr,  having sub-windows might be useful for things such as pop-up messages and menus.

### keypad(WINDOW *win, bool bf)
Enables the keypad for the specified window when bf = TRUE.