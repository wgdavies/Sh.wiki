Bash (apparently) has a `COMMAND_PROMPT` environment variable that can be set to change a terminal/xterm title. The following implements the same idea in Korn Shell (93u+) but should run with little (if any) modification in other Bourne-like shells, ZSH, or ported to CSH-compatibles:

```shell
export TERM_TITLE=$(basename $(tty))

termtitle() {
    printf "\033]0;${TERM_TITLE}\007"
}

PS1='$(termtitle)$ '
```

Obviously, the rest of your `.rc` file goes around this and a typical PS1 string will have a lot more in it (mine, for example, has colours, directory display and date massaging, &c). The nice thing is that you can `TERM_TITLE='some new string'` at any time to reset your terminal title to something more pleasing. This also resets the title to your default (e.g currently exported value) automatically when you exit from e.g SSH sessions or long-running commands that reset your terminal title. 
