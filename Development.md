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
## Port to New Terrain
This section outlines how to port the mission to a new terrain.  It is recommended to open an existing terrain in the Eden editor as a reference.  This will also enable you to copy required objects from an existing terrain into the new one.  To open an existing terrain in the Eden editor, first build the mission with the `build.py` script.  See the above section for setting up and running the `build.py` script.  When choosing a new terrain, it is recommended to select a one that has a diversity of location types.

Porting to a new terrain requires the following steps.  The subsections below go into more detail for each step.
1. Choose staging area position.
2. Create Combat Outpost.
3. Place Player Slot Group.
4. Place markers.
5. Place faction flag pole.
6. Place Zeuse modules.
7. Update CfgWorlds.
8. Add mission file to git folder.
9. Add Title Picture.

### 1 Choosing Staging Area
Start by creating a new scenario in the Eden editor using the new terrain.  Choose a position on the map to serve as the staging area.  The staging area is where players start the mission.  It is recommended to choose a position that is on the periphery of the map and not near too many locations.

### 2 Create the Combat Outpost
The Combat Outpost is only to provide atmosphere for the players when the mission starts.  Typically this is a base or camp.  You can build this by hand or use a pre-defined composition. Make sure the objects you use for the Combat Outpost do not add additional addon dependancies for the mission.

### 3 Player Slot Group
The player slot group is a group of civilian units players initialize with before a faction is assigned.  Once the mission begins, players switch from the player slot to a dynamically created unit based on the assigned faction.  A simple approach to adding the player slots is to copy them from an existing mission file using the Eden editor.  Each existing mission should already have a civilian group named "Player Slots", just select and paste them into the new terrain mission file.  Once the player slots are copied into the new mission file, position them in the COP where you would like the players to start.

### 4 Markers
The mission requires a couple of markers to position the transport vehicle and arsenal when the mission starts.  Each marker is an invisible helicopter pad.  The mission matches the orientation and position of the marker to the object it creates.  For example, if you want the transport vehicle to be placed at position X and facing north, put the marker at position X and orient the marker to north.

Determine where in the staging area you want the transport vehicle to exist and place the marker.  The transport vehicle is typically a helicopter, but may also be a truck or car.  It is recommended that you place the transport marker somewhere outside the Combat Outpost not too far from the player slots.  The transport marker must have the variable name `den_transportMarker`.

Place the arsenal marker somewhere in the Combat Outpost.  It is recommended that the arsenal is in view of the player slots so players will see the arsenal at mission start.  The arsenal marker must have the variable name `den_arsenalMarker`

### 5 Faction Flag Pole
Place an empty flag pole object in the Combat Output in view of the player slots.  The mission will assign a flag that matches the faction when the mission starts.  The variable name of the flag pole must be `den_flagPole`.

### 6 Zeus Modules
Copy the Zeus modules from an existing mission into the new one.  The positioning of these modules are not too important.  By convention, these modules are kept in the Combat Outpost.

### 7 Update CfgWorlds
Add your new terrain as an entry to `CfgWorlds` located in the `config\CfgWorlds.cpp`.  Each entry must be a class with a name that matches the `worldName` value of the terrain.  Each entry must define the member variable `climate` and assign it the climate that best matches the terrain.  Climate choices are:
* Arid
* Semi-Arid
* Tropic
* Winter
* Wood

Optionally, the terrain can blacklist locations on the map by defining the member array `blacklist`.  This prevents the mission from selecting these locations.  This can be useful if the position is either inaccessible or too close to the staging area.  Names in the `blacklist` array must be the class name of the location.

Example entry for the Takistan terrain:
```
class Takistan
{
    climate = "Arid";

    blacklist[] = {
	"vill_Landay"
    };
};
```

### 8 Add Mission to Git Folder
Once the mission is working, copy the mission `sqm` file to `missions\<worldName>\mission.sqm`.  Execute the `build.py` script.  A standalone version of the new mission should exist in your mission path as `CombatDen.<wolrdName>`.

### 9 Title Picture
To add a title picture, copy the image to the following git path `missions\<worldName>\title.jpg`.

## Whitelisting New Factions
New factions can be made available by whitelisting them.   Once a faction is whitelisted, Combat Den will check at runtime if the faction mod is loaded.  If the faction is loaded and whitelisted, it is made available either by random selection, or explicitly as a CBA Setting.   To whitelist a faction follow these steps.  You will need a working understanding of Arma 3 config file semantics and syntax.

Whitelisting a new faction requires adding it's config to `config\factions`.  Try to follow the pattern used by existing factions when adding new ones.
