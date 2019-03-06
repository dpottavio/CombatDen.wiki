# Building from Source
To build Combat Den, you will need the Eden Editor and it's highly recommended that you also have the Bash shell.  Building requires the following steps:
1. Copy the contents of the `Config`, `functions`, and `mission` directories into separate mission folders.  You can automate this process by running the `sync.sh` Bash script, but this is not required.
2. Open the mission folders in Eden.
3. Export the mission to Single or Multiplayer.

## Using sync.sh
You can automate step #1 by running the sync.sh Bash script.  First, define the full path of the Eden mission folder in a Bash terminal.
ex.
```
$ export MISSION_PATH="${HOME}/Documents/Arma 3/missions"
```
Next, `cd` to the Combat Den source directory and run `sync.sh`.  It is important to run `sync.sh` from the top source directory.
