## ADiscord.user  
## Type
> Squirrel Table
## Table Parameters
   * id - string
   * bot - boolean
   * system - boolean
   * flags - number
   * username - string
   * discriminator - number
   * avatar - string
   * banner - string/null
   * accentColor - string/null
   * verified - boolean
   * mfaEnabled - boolean
   * send - function (content, channelId)
   * messageEmbed - function (embedTable, channelId)
   * reply - function (content, channelId, messageId)
   * setActivity - function (content)
   * setAFK - function (content)
   * setStatus - function (content)