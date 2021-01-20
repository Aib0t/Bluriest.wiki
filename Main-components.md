**BitDemon** (hence, the "bd" prefix on everything) is online plug and play solution, made by Demonware. Created around 2004 it survived up until 2015 without drastic changes. The exact version of BD, used in Blur is unknown. But according to paths in Blur 2 executable it uses 2.3.5 version. //TODO: Compare versions in Blur 1 and Blur 2

BitDemon serverside framework consists of 4 services, that games connects to:

1. **Stun server** (stun.au.demonware.net) - Stun servers are used to check NAT status of client and they communications are unencrypted and fairly simple to understand.
2. **Auth server** (blur-pc-live.auth.mmp3.demonware.net) - Auth server is responsible for authentication of client and generation 2 tickets - game ticket and LSG ticket, that play the key role in whole process. Unlike in CoD conterpart, Blur is using login/pass auth, not a steam one.
3. **LSG server** (blur-pc-live.lsg.mmp3.demonware.net) - Lobby-Storage-Group server. LSG server is central process of BitDemon. It's responsible for everything related to "playing the game" process. Matches, user stats, leaderbords, matchmaking, friends.
4. **Content server** (blur.cs.demonware.net) - the least researched one. According to all evidence, on PC version it's responsible for player userpics, but seems to be broken. All other functionality is yet to be discovered.