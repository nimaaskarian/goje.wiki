here's a list of signals and what they're supposed to do

- **`SIGUSR2` (12)** restarts the goje with previously fed cli arguments and the new config, restarts all the webgui clients
- **SIGHUP** (1), **`SIGINT` (2), `SIGQUIT` (3), `SIGTERM` (15)** gracefully shutdown goje. ofc you can override this by giving goje `SIGKILL` (9)

- previous versions (0.4.0 and prior) use `SIGHUP` as the restarting signal.

## graceful shutdown list of actions
- delete fifo if `--fifo` is given
- push current mode untill now to `activitywatch` if enabled