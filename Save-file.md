# Save file

Save file is zlib compressed. There is a short header

`37 E3 CD AB  91 D5 00 00  BF 19 00`

After which zlib compressed part begins.

**Please be careful with sharing you save files online, because they contains login/pass/license key for online multiplayer in plain text**

Save format is yet to be researched. Currently save is know to hold the following info:

- User online credentials
- User stats
- User loadouts
- Control settings (key bindings)
- Car settings (mods/paint jobs)


1) Multiplayer save and Singleplayer save are 2 separate files, sharing similiar structure.
2) In singleplayer car unlock state is separated from fan progression. 
3) Available cars in singleplayer/multiplayer are specified by playlist files.
4) Playlists files are responsible for premade modes settings (those one you can see in lan) and avalible cars.
5) Those car lists are different for singleplayer and multiplayer.
6) Cars ids stored in schema file in game client files.
