## Admin commands
| Command | Description | Example |
| ------- | ----------- | ------- |
| !leave  | Makes the bot leave the current chat | |
| !nodelay | Resets all cooldowns on commands | |
| !toggle (setting) | Toggles the selected setting (See Toggles) | !toggle commands |
| !setdelay (command) (delay) | Sets delay of a command in seconds (See Delays) | !setdelay define 120 |
| !set (setting) (option) | Changes the setting to selected option (See Sets) | !set spam kick |

## User commands with cooldowns or toggle / Admin commands
| Command | Description | Example |
| ------- | ----------- | ------- |
| !poke (user) | Pokes the selected user | !poke kraxie |
| !random | Selects a random user currently in chat | |
| !games | Lists your 5 most played games | |
| !recents | Lists your 5 most recently played games | |
| !define (word) | Defines the selected word using Urban Dictionary | !define cat |
| !yt (word) | Searches YouTube for selected word | !yt cats |

## User commands
| Command | Description | Example |
| ------- | ----------- | ------- |
| !help | Links you here | |
| !bday | Gets how old your account is | |
| !users | Gets the current amount of users currently in chat and rank | |
| !invited | Says who invited me to the chat | |
| !name | Says your name and some other info | |
| !ver | Says current version of the bot | |
| !chatid | Says Steam ID of the current chat | |
| !id | Says your Steam ID | |
| !8ball | 8 ball... | |
| !time | Says the current time for the bot | |
| !roll (number) | Gets a number between 0 and selected number | !roll 9 |
| !math (question) | Tries to solve selected question | !math 1+1 |
| !players (game) | Gets how many players are playing the selected game | !players dota |
| !players | Gets how many players are playing the game you're currently playing | |
| !weather (location) | Gets the weather for the selected location | !weather sweden |
| !convert (values) | Tries to convert selected values | !convert 5 miles to meters |

## Toggles
| Toggle | Command                  |
| ------ | ------------------------ |
| Cleverbot   | .                   |
| Translate   | Nothing             |
| Commands    | !* (For users)      |
| Define      | !define             |
| Weather     | !weather            |
| Store       | Nothing             |
| Responses   | Nothing             |
| Links       | http*               |
| Rules       | Nothing             |
| Poke        | !poke               |
| Welcome     | (Welcome message)   |
| Games       | !games and !recents |
| Search      | !yt                 |
| AutoWelcome | Nothing             |
| AllStates   | (Good bye message)  |
| AllPoke     | !poke (For users)   |
| Custom      | Nothing             |

_Options marked with 'Nothing' will be used in future updates._

## Delays
| Toggle  | Command  |
| ------- | -------- |
| Define  | !define  |
| Games   | !games   |
| Random  | !random  |
| Recents | !recents |
| Search  | Nothing  |
| YT      | !yt      |

_Delays are ignored, but still triggered by mods and admins_

## Sets
| Setting | Options | Description |
| ------  | ------- | ----------- |
| spam | ban, kick, none | What happens when a user spams in chat |
| dc | kick, none | Nothing |

## Rules
Rules can be listed with `!rules` and set by mods with `!rule (command)`.

!rule is used as such:

| Command | Description | Example |
| ------- | ----------- | ------- |
| !rule add (rule) | Adds rule | !rule add No dogs allowed |
| !rule remove (word) | Removes rule which contains the word | !rule remove dog |
| !rule clear | Removes all rules | |