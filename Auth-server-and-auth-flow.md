# Auth server
### Main points

Auth server main purpose is to authorize (no way!) user and generate 2 tickets - game ticket and LSG ticket.

**Game ticket** serves as proof of purchase - user can play the sigleplayer part of the game. Not used in Blur, but still being send to client. Can be decrypted by client-generated keys.

**LSG ticket** - serves as a token to access online features. Can't be decrypted by client-generated keys (or could it?)

### Flow

Auth flow in Blur is using server auth flow from CoD MW2.

1. Client is sending auth packet with first 8 bytes of tiger hash, generated from username.
2. Server is checking, if such hash exists.
3. If it does, server returns packet with game ticket and lsg ticket (both are 128 bytes)
4. Client tries to decrypt game ticket using password as a base for a key.
5. If client is successful in doing so, user is considered authenticated and LSG ticket is later being used to get access to LSG server.

### Flow example

//TODO: fill with packets.