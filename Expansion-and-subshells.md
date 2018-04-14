In zsh <kbd>TAB</kbd> is a super powerful thing.  Many users of zsh know we get command and filename expansion from <kbd>TAB</kbd> when we've entered a part of it's name.

It's also possible to add customized completion for various commands, if you've ever used **git** with zsh, you may know that it's possible to complete all the **git** sub-commands and options.

I'm going to assume you know this, and we'll dig into some other things that <kbd>TAB</kbd> can expand instead.

### Environment variables

If you are wondering what the value of an environment variable is, you may have a few ways of finding that out... 

Perhaps you do: `echo $VARIABLE` you can save a huge number of keystrokes.

`$VA`<kbd>TAB</kbd> (completing the name) then <kbd>TAB</kbd> again to show the value.

### Expressions

If you need to do a quick math expression you never need to go anywhere other than the shell. 

`$((1 + 3))`<kbd>TAB</kbd>

It's good for regular arithmetic `$((21.0 / 4.0))`<kbd>TAB</kbd> or you could use Spotlight, that's fine too, except you'll probably have to copy and paste to get your result into the shell.

### Subshell expansion

If you want the result of a command pasted into the command line, that can be pretty involved, but we can use zsh subshell expansion to get that done.

Let's say we want the last line of somefile... 

`$(cat somefile | tail -1)`<kbd>TAB</kbd>

Will replace itself with the result. 

### Directory/file name expansion

You can expand any file name (even over ssh if you're authorised by a key) using parts of a name, partial folder names and wildcards.

If I want to edit one of my launch plists, I can do...

open ~/Lib/Lau/<kbd>TAB</kbd> and then pick the launch agent plist I want.

### When to use these tricks...?

It's pretty likely that you have ways to most of these tricks using standard copy and paste. Productivity gains only happen when you've internalised these features of zsh, but when you do you'll know what's worth changing context for and what's not.

If you're happy using Finder, or browsers and other applications arrive at the same outcomes, that's ok too.  The nice thing about these tricks is that you can stay in the terminal context to do a lot more things than maybe you realised, that may speed up things and keep your mind focussed on what you want to do.  In all things. balance.