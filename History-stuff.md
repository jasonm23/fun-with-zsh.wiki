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
