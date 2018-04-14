This is the meaty stuff.  Most people are less than happy in the command line because it seems like you can't do much.

Well, we already know we can use undo, which is powerful in itself, but we can do a whole lot more. 

I'm going to cover some basics.

### Movement

- Navigate by word left (or right)
    - <kbd>Alt</kbd> + <kbd>Left</kbd> (or <kbd>Right</kbd>)

- Move to the start (or end) of the line
    - <kbd>Ctrl</kbd> + <kbd>a</kbd> (or <kbd>e</kbd>)

- Move to the start (or end) of multiple lines...
    - <kbd>Alt</kbd> + <kbd><</kbd> (or <kbd>></kbd>) (i.e. <kbd>Alt</kbd> + <kbd>Shift</kbd> + <kbd>,</kbd> (or <kbd>.</kbd>)

- Search backwards (or forwards) on the line or in history
    - <kbd>Ctrl</kbd> + <kbd>r</kbd> (or <kbd>s</kbd>)

### Cut / Delete / Copy

- Delete (cut) by word left (or right)
    - <kbd>Alt</kbd> + <kbd>Backspace</kbd> (or <kbd>d</kbd> (or <kbd>DEL</kbd>))
    - <kbd>Ctrl</kbd> + <kbd>w</kbd> will delete (cut) the word to the left too.

- Delete (cut) the whole line (zsh)
    - <kbd>Ctrl</kbd> + <kbd>U</kbd>
    - in Bash <kbd>Ctrl</kbd> + <kbd>U</kbd> will cut backwards from point to the beginning of line
    - if you want Zsh to behave like Bash use: `bindkey "^U" backward-kill-line`

- Select a region
    - <kbd>Ctrl</kbd> + <kbd>space</kbd>
    - Now move around you'll see the region selecting from your original mark to the current point.
    - if you want to adjust the selection from the mark (where you started) you can move there with <kbd>Ctrl</kbd> + (<kbd>x</kbd>, <kbd>x</kbd>) 
    - use <kbd>Alt</kbd> + <kbd>Shift</kbd> + <kbd>w</kbd> to copy
    - if you want to cut instead of copy, use <kbd>Alt</kbd> + <kbd>w</kbd>

### Pasting ... (called yank in Readline/Zle.)

- To paste what you just copied you can use <kbd>Ctrl</kbd> + <kbd>y</kbd>

### Notes on readline / zsh cut and paste.

The pasteboard used by zsh and readline is not the system pasteboard, in fact, it's not even shared between different shells.  However because zsh is so customisable we can add some functions which will interface between system clipboards and Zsh/zle.

[[Linking to the system pasteboard (Macos)]]