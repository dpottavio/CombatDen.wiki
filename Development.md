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


## Whitelisting New Factions 
New factions can be made available by whitelisting them.   Once a faction is whitelisted, Combat Den will check at runtime if the faction mod is loaded.  If the faction is loaded and whitelisted, it is made available either by random selection, or explicitly as a CBA Setting.   To whitelist a faction follow these steps.  You will need a working understanding of Arma 3 config file semantics and syntax.

Whitelisting a new faction requires adding it's config to `config\factions`.  Try to follow the pattern used by existing factions when adding new ones.