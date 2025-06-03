using [cli commands](https://github.com/nimaaskarian/goje/wiki/CLI-client), you can write a script like below to have a controlling client using dmenu.

```bash
echo commands | nc localhost 7800 -q0 | tail +2 | head -n -1 | cut -f 2 -d ' ' | dmenu "$@" > /dev/tcp/localhost/7800
```

the code is supposed to be run in a script, probably by `dwm`, so any arguments passed to the script is passed to dmenu so you can custommize/colorize it automatically in `dwm`'s config. 