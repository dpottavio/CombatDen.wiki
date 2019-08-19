This page outlines the steps required to make changes to Combat Den.  This includes adding new terrains, adding new factions, and developing new missions.  Or if you wish, you can use this information to build your own version that has different characteristics than what this repo has to offer.  The choice is yours. 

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
<!--
## Port to New Terrain
This section outlines how to port the mission to a new terrain.  It is recommended that you are able to build the mission using the `build.py` script before you start porting the terrain.  See the above section for setting up and running the `build.py` script.

To ensure the mission is playable, it is recommended to choose a terrain that has villages, and remote locations that contain structures (e.g., junk yard, factories, and or military bases).  Some of the mission scenarios require specific location types, and a terrain that contains only one type will not suffice. 

### 1 Mission File
The first step is to create a mission file.  The easiest way to do this is by creating a new scenario in the Eden editor with the new terrain.  Once you are in the Eden editor, complete the following subsections.

#### 1.1 Staging Area
The staging area is the location players first arrive at before they are deployed to the mission.  This should take the form of a Combat Outpost.  Players should find a transport vehicle, flag or banner of their faction, and a virtual arsenal.  To setup a staging area in a new terrain complete the following subsections. 

#### 1.1.1 Choose Location
Choose a staging area location on the map.  This will be the   Here is where a transport vehicle awaits, and the virtual arsenal is available.

It is recommended to choose a location that is on the periphery of the map and not near too many other locations. The missions are not design to be near the staging area.  It is assume that once players are deployed to the mission, getting back to the staging area is not easy.

#### 
-->
## Whitelisting New Factions 
New factions can be made available by whitelisting them.   Once a faction is whitelisted, Combat Den will check at runtime if the faction mod is loaded.  If the faction is loaded and whitelisted, it is made available either by random selection, or explicitly as a CBA Setting.   To whitelist a faction follow these steps.  You will need a working understanding of Arma 3 config file semantics and syntax.

Whitelisting a new faction requires adding it's config to `config\factions`.  Try to follow the pattern used by existing factions when adding new ones.