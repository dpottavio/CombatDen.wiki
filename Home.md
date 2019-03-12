# Development
This page outlines the steps required to make changes to Combat Den.  This includes adding new terrains, adding new factions, and developing new missions.  Or if you wish, you can use this information to build your own version that has different characteristics than what this repo has to offer.  The choice is yours. 

## Building from Source
To build Combat Den, you will need the Eden Editor and it's highly recommended that you also have the Bash shell.  Building requires the following steps:
1. Copy the source contents into the Eden mission folder.  You can do this by running `sync.sh`, or you can copy them by hand.  See the "Copy Source Contents" sections below for more details on each approach.
2. Open the mission folders in Eden.
3. Export the mission to Single or Multiplayer.

An alternative to using the Eden Editor to build the mission PBOs is using FileBank from BI's Arma 3 Tools.

### Copy Source Contents by sync.sh
You can automate step #1 by running the `sync.sh` Bash script.  First, define the full path of the Eden mission folder in a Bash terminal.
```
$ export MISSION_PATH="${HOME}/Documents/Arma 3/missions"
```
Next, `cd` to the Combat Den source directory and run `sync.sh`.  It is important to run `sync.sh` from the top source directory.

### Copy Source Contents by Hand
If you don't have Bash (or `sync.sh` is not working), you can perform step #1 by hand.  The steps are as follows:
1. Copy the directories in `\missions\*` to your Eden mission folder and add the filename prefix `CombatDen.`.
2. Copy the directories `\config`, and `functions` to each if the Eden mission folders you created in the previous step.
3. Copy all the files with the following extensions from the top of the source path to each Eden mission folder: `*.sqf`, `*.hpp`, `*.ext`.

## Whitelisting New Factions 
**(This section is WIP)**

New factions can be made available by whitelisting them.   Once a faction is whitelisted, Combat Den will check at runtime if the faction mod is loaded.  If the faction is loaded and whitelisted, it is made available either by random selection, or explicitly as a CBA Setting.   To whitelist a faction follow these steps.  This section assumes you have a working understanding of Arma 3 config file semantics and syntax.
### Steps
#### 1. Update CfgFactions.cpp
Update `\config\CfgFactions.cpp` by adding a new class to represent the faction.  For example,
```
class SpaceMarines 
{
   
    side        = "WEST";               // side the faction belongs to         
    name        = "Space Marines";      // name as it will appear in CBA Settings       
    flagTexture = "sm\addon\flag.paa";  // flag texture used in the staging area
    addon       = "WAR"                 // name of addon                    
};
```
Add the new faction class to each terrain type you want the faction to belong to in `\config\CfgFactions.cpp`.  The faction will only be available in terrains it belongs to.  For example, if the faction is not added to `class Topical`, it will not be available in Tanoa. 
```
class SemiArid
{
        ...
        class RhsUsmc       : RhsUsmc {};
        class Uk3CbBaf      : Uk3CbBaf {};
        class SpaceMarines  : SpaceMarines {};  // <--- New Faction
        ...
};
```
#### 2. Update CfgArsenal.cpp
Add the faction to `\config\CfgArsenal.cpp`.  This populates the Virtual Arsenal with weapons for this faction.  Only items included in this config will appear in the Arsenal for the faction.

Each faction class in `CfgArsenal.cpp` must contain a subclass for each supported region.  This allows some flexibility for offering different equipment depending on the terrain.  For example, in a Tropic terrain, the faction may have a list of green colored items.

There is an `ArsenalBase` class that is indented to be the base class for all factions.  This contains common items such as a map, compass, smoke grenades, etc.  The purpose is to avoid having to constantly redefine duplicate items for each faction.

Below is a simple example of how to define a faction in `CfgArsenal.cpp`.  Take a look at existing factions in this file for more in-depth examples.  
```
class SpaceMarines
{
        class SemiArid    : ArsenalBase
        {
            weapons[] = {
              "TAN_LASER_CANNON"
              "TAN_LASER_RIFLE"
            };
        };
        class Arid        : ArsenalBase {};
        class Tropic      : ArsenalBase {};
        class Wood        : ArsenalBase {};
};
```