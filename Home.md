# Snippets

### Scrolling inside emacs terminal

From http://stackoverflow.com/questions/5981151/how-to-scroll-up-in-emacs-ansi-term

***

In general, if you don't need full screen terminal emulation, shell-mode or eshell are better choices.

However, if you decide to stick with ansi-term, press <kbd>C-c C-j</kbd> to go into line mode.  Then you can move around normally with the usual cursor movement keys.  Press <kbd>C-c C-k</kbd> to get back into char mode to interact with the terminal.

Alternatively, you can scroll backwards a screen at a time with <kbd>C-c C-v</kbd> and just enter text to scroll back to the terminal input point.

Take a look at the [Emacs documentation on `term-mode`](https://www.gnu.org/software/emacs/manual/html_node/emacs/Terminal-emulator.html#Terminal-emulator) (most of which applies equally to `ansi-term`) for more for more information.

***

### ECB Keyboard Navigation

From http://stackoverflow.com/questions/4293554/in-ecb-in-emacs-how-can-i-switch-to-the-browser-window-using-the-keyboard

***
Keyboard navigation:

ECB windows from bottom to top.

 - Go to history: "C-c . g h"
 - Go to methods: "C-c . g m" 
 - Go to sources: "C-c . g s" 
 - Go to directories: "C-c . g d"

Main buffer: "C-c . g 1"
***