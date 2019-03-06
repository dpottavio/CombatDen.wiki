# Building from Source
To build Combat Den, you will need the Eden Editor and it's highly recommended that you also have the Bash shell.  Building requires the following steps:
1. Copy the source contents into the Eden mission folder.  You can do this by running `sync.sh`, or you can copy them by hand.  See the "Copy Source Contents" sections below for more details on each approach.
2. Open the mission folders in Eden.
3. Export the mission to Single or Multiplayer.

## Copy Source Contents by sync.sh
You can automate step #1 by running the `sync.sh` Bash script.  First, define the full path of the Eden mission folder in a Bash terminal.
```
$ export MISSION_PATH="${HOME}/Documents/Arma 3/missions"
```
Next, `cd` to the Combat Den source directory and run `sync.sh`.  It is important to run `sync.sh` from the top source directory.

## Copy Source Contents by Hand
If you don't have Bash (or `sync.sh` is not working), you can perform step #1 by hand.  The steps are as follows:
1. Copy the directories in `\missions\*` to your Eden mission folder and add the filename prefix `CombatDen.`.
2. Copy the directories `\config`, and `functions` to each if the Eden mission folders you created in the previous step.
3. Copy all the files with the following extensions from the top of the source path to each Eden mission folder: `*.sqf`, `*.hpp`, `*.ext`.

# Whitelisting New Factions
Factions can be made available as either friendly or enemy units by whitelisting them.  To do this, follow the steps below.  Once a faction is whitelisted, it is made available either by random selection, or explicitly as a CBA Setting.
## Steps
TBD 