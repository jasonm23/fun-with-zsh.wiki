```
pb-kill-line () {
  zle kill-line
  echo -n $CUTBUFFER | pbcopy
}

pb-kill-whole-line () {
  zle kill-whole-line
  echo -n $CUTBUFFER | pbcopy
}

pb-backward-kill-word () {
  zle backward-kill-word
  echo -n $CUTBUFFER | pbcopy
}

pb-kill-word () {
  zle kill-word
  echo -n $CUTBUFFER | pbcopy
}

pb-kill-buffer () {
  zle kill-buffer
  echo -n $CUTBUFFER | pbcopy
}

pb-copy-region-as-kill-deactivate-mark () {
  zle copy-region-as-kill
  zle set-mark-command -n -1
  echo -n $CUTBUFFER | pbcopy
}

pb-yank () {
  CUTBUFFER=$(pbpaste)
  zle yank
}

zle -N pb-kill-line
zle -N pb-kill-whole-line
zle -N pb-backward-kill-word
zle -N pb-kill-word
zle -N pb-kill-buffer
zle -N pb-copy-region-as-kill-deactivate-mark
zle -N pb-yank
```

Using the standard key bindings for the kill / copy commands would likely pollute your macos pasteboard, so I've avoided adding bindings for these commands.

You can use them in a pinch with <kbd>Alt</kbd> + <kbd>x</kbd> (assuming you won't want to copy / paste from the mac pasteboard all the time.)

But whatever, it's never good to have useful features without easy to get at key bindings, so let's bind up a couple of them to something (default) unused and easy.

```
bindkey "\ek" pb-kill-whole-line
bindkey "\eK" pb-copy-region-as-kill-deactivate-mark
```

- <kbd>Alt</kbd> + <kbd>k</kbd> - cut the whole line to macOS pasteboard
- <kbd>Alt</kbd> + <kbd>shift</kbd> + <kbd>K</kbd> - copy the current region to macOS pasteboard