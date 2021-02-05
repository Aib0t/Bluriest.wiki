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
