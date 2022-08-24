Welcome to the ADiscord wiki

### [ADiscord](https://github.com/AroliSG/ADiscordLibrary/wiki/ADiscord)
> variables that you can use every where at script once ADiscord is ready to do so
* [ADiscord.user](https://github.com/AroliSG/ADiscordLibrary/wiki/ADiscord.user) table          
* [ADiscord.application](https://github.com/AroliSG/ADiscordLibrary/wiki/ADiscord.application) table           
* [ADiscord.guilds](https://github.com/AroliSG/ADiscordLibrary/wiki/ADiscord.guilds) array
* [ADiscord.channels](https://github.com/AroliSG/ADiscordLibrary/wiki/ADiscord.channels) array
* [ADiscord.emojis](https://github.com/AroliSG/ADiscordLibrary/wiki/ADiscord.emojis) array
* [ADiscord.roles](https://github.com/AroliSG/ADiscordLibrary/wiki/ADiscord.roles) array
* ADiscord.isReady callback function

### [Message Listener](https://github.com/AroliSG/ADiscordLibrary/wiki/message)
> tables that can be use only inside message|command Listener/events
* [message.channel](https://github.com/AroliSG/ADiscordLibrary/wiki/message.channel) table
* [message.author](https://github.com/AroliSG/ADiscordLibrary/wiki/message.author) table
* [message.member](https://github.com/AroliSG/ADiscordLibrary/wiki/message.member) table

### [Message Listener](https://github.com/AroliSG/ADiscordLibrary/wiki/message) & [ADiscord.user](https://github.com/AroliSG/ADiscordLibrary/wiki/ADiscord.user) shared functions
* .reply message to the last message sent 
* .send message to discord
* .[messageEmbed](https://github.com/AroliSG/ADiscordLibrary/blob/main/ADiscord/events/messages.nut) send an embed to discord
 > Usage 
#### message
  * .reply (content)
##### message.channel
  * .send (content)
  * .messageEmbed (table)
#### ADiscord
  * .user.send (content, channelId)
  * .user.messageEmbed (table, channelId)
  * .user.reply (content, channelId, messageId)