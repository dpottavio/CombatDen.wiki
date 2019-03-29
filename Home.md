# Development
This page outlines the steps required to make changes to Combat Den.  This includes adding new terrains, adding new factions, and developing new missions.  Or if you wish, you can use this information to build your own version that has different characteristics than what this repo has to offer.  The choice is yours. 

*This document is currently a Work-In-Progress.*

## Building from Source
To build Combat Den, you will need Python3.  To build, simply run the `build.py` script from the command prompt at the top of the source directory.  You will need to provide a destination directory as an argument, this is where the mission files will be copied to.
```
build.py "C:\Users\foo\Documents\Arma 3\missions"
```
If you are using the Eden Editor to build the pbo files, the destination argument should be the Arma 3 missions folder, e.g., `\Documents\Arma 3\missions`.  Once the mission files are copied, open them in the Eden editor and export them to Single or Multiplayer.

While the Eden approach can be useful if you want to make changes to the sqm file, it can be tedious to build each mission this way.  There is an optional `--pbo` flag that `build.py` supports which will build the pbo files for you.  This option copies the mission files to the destination and builds the pbo files.  The pbo files will be located at the top of the destination path.
```
build.py --pbo "C:\Users\foo\Documents\Arma 3\missions"
```
Another option that may be useful for distributing the mission pbo files is `--zip`.  This option builds the pbo files and compresses them into a single zip file.  The zip file will be located in the destination path you specify.
```
build.py --zip "C:\Users\foo\Documents\Arma 3\missions"
``` 


## Whitelisting New Factions 
New factions can be made available by whitelisting them.   Once a faction is whitelisted, Combat Den will check at runtime if the faction mod is loaded.  If the faction is loaded and whitelisted, it is made available either by random selection, or explicitly as a CBA Setting.   To whitelist a faction follow these steps.  You will need a working understanding of Arma 3 config file semantics and syntax.

Whitelisting a new faction requires making updates to the following config files.  Try to follow the pattern used by existing factions when adding new ones.
1. **CfgArsenal.cpp** - items available in the Virtual Arsenal
2. **CfgEquipment.cpp** - items that opfor factions may have for some of the missions
3. **CfgFactions.cpp** - basic information about the faction including side, name, etc.
4. **CfgGroups.cpp** - defines unit groups used in each mission
5. **CfgLoadout.cpp** - defines what loadout each faction can default to
6. **CfgVehicles.cpp** - defines vehicles available to blufor factions
<!--
WIP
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
        class SemiArid : ArsenalBase
        {
            weapons[] = {
              "TAN_LASER_CANNON"
              "TAN_LASER_RIFLE"
            };
        };
        class Arid   : ArsenalBase {};
        class Tropic : ArsenalBase {};
        class Wood   : ArsenalBase {};
};
```
### 3. Update CfgEquipment.cpp
Update `config\CfgEquipment.cpp` to include the faction.  This config contains static objects that enemy factions may have during a mission.  Take a look at existing factions and follow the pattern.

### 4. 
-->