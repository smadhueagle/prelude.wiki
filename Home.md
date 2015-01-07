# Snippets


### ECB Layouts

- Creating new layouts: http://ecb.sourceforge.net/docs/Creating-a-new-ECB_002dlayout.html

***
### Emacs and Shells

- http://www.masteringemacs.org/article/running-shells-in-emacs-overview

***

### Scrolling inside emacs terminal

From http://stackoverflow.com/questions/5981151/how-to-scroll-up-in-emacs-ansi-term


In general, if you don't need full screen terminal emulation, shell-mode or eshell are better choices.

However, if you decide to stick with ansi-term, press <kbd>C-c C-j</kbd> to go into line mode.  Then you can move around normally with the usual cursor movement keys.  Press <kbd>C-c C-k</kbd> to get back into char mode to interact with the terminal.

Alternatively, you can scroll backwards a screen at a time with <kbd>C-c C-v</kbd> and just enter text to scroll back to the terminal input point.

Take a look at the [Emacs documentation on `term-mode`](https://www.gnu.org/software/emacs/manual/html_node/emacs/Terminal-emulator.html#Terminal-emulator) (most of which applies equally to `ansi-term`) for more for more information.

***

### ECB Keyboard Navigation

From http://stackoverflow.com/questions/4293554/in-ecb-in-emacs-how-can-i-switch-to-the-browser-window-using-the-keyboard

Keyboard navigation:

ECB windows from bottom to top.

 - Go to history: "C-c . g h"
 - Go to methods: "C-c . g m" 
 - Go to sources: "C-c . g s" 
 - Go to directories: "C-c . g d"

Main buffer: "C-c . g 1"
***

### Customizing the size of ECB Frames

From http://stackoverflow.com/questions/4987760/how-to-change-size-of-split-screen-emacs-windows

With the mouse, you can drag the window sizes around.

Click anywhere on the mode line that is not otherwise 'active' (the buffer name is safe, or any unused area to the right hand side), and you can drag up or down.

Side-to-side dragging requires a very precise click on the spot where the two mode lines join.

<kbd>C-x</kbd>&nbsp;<kbd>-</kbd> (`shrink-window-if-larger-than-buffer`) will shrink a window to fit its content.

<kbd>C-x</kbd>&nbsp;<kbd>+</kbd> (`balance-windows`) will make windows the same heights and widths.

<kbd>C-x</kbd>&nbsp;<kbd>^</kbd> (`enlarge-window`) increases the height by 1 line, or the prefix arg value. A negative arg shrinks the window. e.g. <kbd>C--</kbd>&nbsp;<kbd>C-1</kbd>&nbsp;<kbd>C-6</kbd>&nbsp;<kbd>C-x</kbd>&nbsp;<kbd>^</kbd> shrinks by 16 rows, as does <kbd>C-u</kbd>&nbsp;<kbd>-</kbd>&nbsp;<kbd>1</kbd>&nbsp;<kbd>6</kbd>&nbsp;<kbd>C-x</kbd>&nbsp;<kbd>^</kbd>.

(There is no default binding for `shrink-window`.)

<kbd>C-x</kbd>&nbsp;<kbd>}</kbd> (`enlarge-window-horizontally`) does likewise, horizontally.  
<kbd>C-x</kbd>&nbsp;<kbd>{</kbd> (`shrink-window-horizontally`) is also bound by default.

Following one of these commands with `repeat` (<kbd>C-x</kbd>&nbsp;<kbd>z</kbd> to initiate, and just <kbd>z</kbd> for continued repetition) makes it pretty easy to get to the exact size you want.

If you regularly want to do this with a specific value, you could record a keyboard macro to do it, or use something like  
`(global-set-key (kbd "C-c v") (kbd "C-u - 1 6 C-x ^"))`

Or this:  
`(global-set-key (kbd "C-c v") (kbd "C-x o C-x 2 C-x 0 C-u - 1 C-x o"))`

Which is a smidgen hacky, so this would be better:

    (defun halve-other-window-height ()
      "Expand current window to use half of the other window's lines."
      (interactive)
      (enlarge-window (/ (window-height (next-window)) 2)))

    (global-set-key (kbd "C-c v") 'halve-other-window-height)


Tangentially, I also love `winner-mode` which lets you repeatedly 'undo' any changes to window configurations with <kbd>C-c</kbd>&nbsp;<kbd>left</kbd> (whether the change is the size/number/arrangement of the windows, or just which buffer is displayed). <kbd>C-c</kbd>&nbsp;<kbd>right</kbd> returns you to the most recent configuration. Set it globally with `(winner-mode 1)`
***