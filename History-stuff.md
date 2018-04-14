One thing that most people know about when they've used a shell for a little while is that the commands entered are stored in a history.

There's a lot of things that can be done with this command history, let's talk about some particularly useful things:

### Navigating through history to replay a command.

This will be known to most, but let's cover it anyway:

- Search backwards through the command history: 
    - <kbd>Ctrl</kbd> + <kbd>r</kbd> (or <kbd>s</kbd> to search forwards in time)
    - start typing a string to look for
    - (use `^` at the start if you want to find matches that start the string)
    - (use '$' at the end if you want to find matches that end with the string)
    - hit <kbd>enter</kbd> when you find what you want, you'll be able to edit it before hitting <kbd>enter</kbd> to run the command.

- Move up and down the history, one by one.
    - <kbd>up</kbd> (and <kbd>down</kbd>)
    - in Oh-my-zsh this is customized, so you can start typing before you press <kbd>up</kbd> and it'll be used as a `^` string.

### Working with the last command entered...

So I often want to copy things from the last command entered, here's a few tricks.

- Get the last argument from the previous command 
    - `!$` <kbd>TAB</kbd>

- Get the first argument from the previous command
    - `!^` <kbd>TAB</kbd>

- Get a specific argument from the previous command...
    - `!:2` <kbd>TAB</kbd> (this'll get the 2nd argument from the previous command)

### Working with the current command...

There's some occasions where we want to re-use an argument from the command we're actually writing. As we already know we can navigate and copy/paste, but we can also use history.

For example we want to copy a file to a similarly named file.

    cp /Path/That/is/really/complicated/to/get/to/a/file 

I really don't want to type `/Path/That/is/really/complicated/to/get/to/a/file` again (although Zsh has some really useful path completion stuff, so this example is actually redundant and quite silly, but bear with me!)

At the end of the line I can do: `!#$` <kbd>TAB</kbd>

This will copy the last argument at point (replacing `!#$`)

You can use `!#^` and `!#:2` (or any valid number) to similar effect.

By the way if we just want to copy the previous word we can also use <kbd>Alt</kbd> + <kbd>m</kbd> (which is faster than using `!#$`)

### History completion

One thing I really love about zsh is completion from history, any word that was entered (and is still stored in zsh history) is available as a completion candidate.

Start typing a word and then use <kbd>Alt</kbd> + <kbd>/</kbd> - you'll be presented with a list of candidate words.  Press <kbd>Alt</kbd> + <kbd>/</kbd> repeatedly to step through the list of candidates or continue typing to reduce the list of candidates and <kbd>Alt</kbd> + <kbd>/</kbd> to retry completion.

Of course, zsh has filename and command completion built in too, but history completion will often fill in the blanks, I recommend you give it a try.