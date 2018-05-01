# How to enable Discord support for your bot
A short guide on how to create a bot account, add it to your server and setup the bot to use it.

## Create bot account
Start by going to [My Apps](https://discordapp.com/developers/applications/me) and clicking on "New App".
Give the app a name, this will be the name of the bot. You can change this later from this website.

Then, click on "Create app" and then scroll down and click on "Create a Bot User". You can check "Public Bot" if you want to.

## Adding the bot to your server
From the same page, scroll to the top and copy the "Client ID". Then go to https://discordapp.com/oauth2/authorize?client_id=<CLIENTID>&scope=bot replacing <CLIENTID> with the Client ID you copied earlier. Select the server you want your bot to monitor and hit "Authorize".

## Setting up KraxbotOSS
Almost done! Go back to the app page and copy your "Token" from the bot section. Now open up KraxbotOSS and go to Settings, then Discord. Enable Discord support if it isn't already and paste the token into "Bot Token". You can also set Steam chatroom while we're here.

The "Channel" setting only accepts the channel ID and not the name. To get the channel ID, open Discord, go to User Settings > Appearance > Advanced and enable developer mode. Now close the settings and right click the channel you chose earlier when settings up the account and choose "Copy ID". Paste this into KraxbotOSS under "Channel". Now just hit Save and you're good to go! That wasn't so bad, was it?