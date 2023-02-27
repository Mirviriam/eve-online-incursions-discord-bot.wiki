Welcome to the eve-online-incursions-discord-bot wiki!

my initial idea of just passing it all thru discord looks like it needs a session handler service in front of the db
[7:18 PM]
which means another service in the count
[7:18 PM]
less than rust setup
[7:18 PM]
but still more work than i wanted & makes me wonder if should plan to expand it back out
[7:19 PM]
also contemplating ruby on rails since it's from scratch
[7:21 PM]
still digging about to see if it's feasiable to use links in channels as long as it happens within 5min it seems legit
[7:22 PM]
also avoids the issues with Seat having issues with thousands of users

Mirv — Today at 7:24 PM
grappling with how we'd handle the link in chat being there after 5min - despite it expiring

Mirv — Today at 7:33 PM
maybe just purge or delete all msg's over 5min

Mirv — Today at 7:44 PM
we likely will need a transport api on the server still to talk to discord ... there's a discord demo for something like what we need (edited)
[7:45 PM]
also there's stuff like carlbot or mee6 bot:  https://mee6.xyz/en/tutorials/allow-users-to-self-assign-roles-in-discord-with-the-mee6-bot-reaction-roles
[7:46 PM]
it's just that carl / mee6 don't do the eve api & so we still need second bot service for the fleet handling
[7:47 PM]
which probably isn't a bad thing

Mirv — Today at 7:54 PM
another consideration - so we might not be able to get fit/implant/skills in one msg & separating them means if multiple ppl join up those msg's could be messy
[7:55 PM]
something like db entry & then make alink to page holding that entry might be better which supports that api for db instead of direct to db