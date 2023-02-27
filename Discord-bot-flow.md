Operation:

* Discord bot sends user a link to our backend (simple version, not w2m or tla)
* Then when user arrives at our backend, we send them to our discord linked app ... which has our return address.
* The backend gets discord auth back & sends user to EVE ESI to get eve auth.
* When they get back to backend with auth, we use that auth to fetch from EVE ESI the fit/skills/implants/etc

So we've ping ponged the user between all 3 servers a few times ...  

* From discord: we now have discord account name, eve character they hand typed into chat.
* From eve esi:  we now have character name (to confirm), skills, fit, implants, docking station if they are in one
* Our backend then ...
  *   compares the character name typed & esi name
  *   sends the skills/fit to channel 
  *   attaches URL for each fleet channel on discord, so when clicked our backend receives instructions to:
    *  move player from waiting fleet channel to fleet discord channel
    *  MAYBE:  send invite in eve via the FC account to player in game

Future plans will include ...
* handling multiple fc accounts & getting correct one to send invite
* committing the data to database for memory/better routing
* matching/filtering the ship fittings/skills list against our list of skills & fits - which will shorten the spam.

