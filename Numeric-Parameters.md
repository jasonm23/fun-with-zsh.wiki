In **zle** we often want to do things more than once, sometimes it's easy to just do it a few times, other times we do it that one time, and then decide it's not worth the bother and either don't do it or break out some other software to get the job done.

For example, if I wanted to draw a line of text with dashes... 

I could just sit here and bang on the dash key for a moment until I get approximately the number of dashes I want.

If I wanted exactly 80 of them, it'd be a pain to manually count them (I'd lose count because I'm demented.)

Instead I can do <kbd>Alt</kbd> + (<kbd>8</kbd>, <kbd>0</kbd>) and then dash. Readline will enter 80 dashes for me, it's nice like that.

This facility is especially cool if you think in terms of relative numbers in the shell, because any command can  have numeric arguments, entering a character is an command (it's called `self-insert`)

We'll get to some of those other actions in the section: [[Navigate and Edit in Readline]]