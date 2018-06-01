# How to enable Discord support for your bot
A short guide on how to create a bot account, add it to your server and setup KraxbotOSS to use it.

## Create bot account
Start by going to [My Apps](https://discordapp.com/developers/applications/me) and click on "New App".
Give the app a name, this will be the name of the bot. You can change this later if you want to.

Then, click on "Create app" and then scroll down and click on "Create a Bot User".
You can also check "Public Bot" if you want to, but don't check OAuth2.

## Adding the bot to your server
From the same page, scroll to the top and copy the "Client ID". Then go to `https://discordapp.com/oauth2/authorize?client_id=<CLIENTID>&scope=bot` replacing `<CLIENTID>` with the Client ID you copied earlier. Select the server you want your bot to monitor and hit "Authorize".

## Setting up KraxbotOSS
Almost done! Go back to the app page and copy your "Token" from the bot section. Now open up KraxbotOSS and go to Settings > Discord. Enable Discord support if you haven't already and paste the token into "Bot Token". It's also a  good idea to set the Steam chatroom to send the messages to while we're here.

The "Channel" setting only accepts the channel ID and not the name. To get the ID, open Discord, go to User Settings > Appearance > Advanced and enable Developer Mode. Now close the settings and right click the channel and choose "Copy ID". Paste this into KraxbotOSS under "Channel".
Now just hit Save and you're good to go! That wasn't so bad, was it?

## Issues? Bugs?
Feel free to open an issue.