here's a list of signals and what they're supposed to do

- **`SIGHUP` (1)** restarts the goje with previously fed cli arguments and the new config, restarts all the webgui clients
- **`SIGINT` (2), `SIGQUIT` (3), `SIGTERM` (15)** gracefully shutdown goje. which currently means removing the [fifo](https://github.com/nimaaskarian/goje/wiki/Fifo-(unix-named-pipe)) if any was given. ofc you can override this by giving goje `SIGKILL` (9)