In zle we often want to do things more than once, sometimes it's easy to just do it a few times, other times we do it that one time, and then decide it's not worth the bother and either don't do it or break out some other software to get the job done.

For example, if I wanted to draw a line of text with dashes... 

I could just sit here and bang on the dash key for a moment until I get approximately the number of dashes I want.

If I wanted exactly 80 of them, it'd be a pain to manually count them (I'd lose count because I'm demented.)

Instead I can do `M-80` and then `-` and readline will enter 80 dashes for me, it's just nice like that.

This facility is pretty cool when you start to think in terms of numbers more in the shell (that might be a superpower (it is!)) but you don't have to be made of magic to get a lot of awesome little hacks out of readline, when you use numeric arguments.

Actions can also have numeric arguments, in fact entering a character is an action (it's called `self-insert`)

We'll get to those other actions in the section [[Navigate and Edit in Readline]]