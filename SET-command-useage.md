**SET command useage.**

***

'set`
 * this command allows the guild master and admin to turn on/off features and change settings 'LIVE IN GAME'.
 * first guildmasters can turn on or off guild features like 'guild_invite'.
 * type the command 'help set' . this will list all the features, settings and misc things you have acces to change.
  * the 'help set' command will only post commands and setting you have access to change.
  * first we will change what guild rank can access the buy command. by default only the guildmaster can use the buy command. scroll thru the list produced by the 'help set' command.
  * ![](http://i.imgur.com/jBHq0mn.png)
  * ok in the picture above you will see 'GLD_lvlb`. this is the setting that allows access to the buy command for a specific guild. currently it is set to 0 by default.
  * but know you want lower ranks to use it to help you expand your lands. but you dont know what to set the ranks to.
  * no problem its simple. (guildmaster rank = 0 officer = 1, veteran = 2, member = 3, initiate = 4)
  * the guildmaster will allways be rank 0. so just count up to the rank you want to have access to the command. lets say you want veterans up to guild master to use command . then use the command 'set GLD_lvlb 2' and this will set it to allow veterans, officers, guildmaster to use the buy command.
  * now you only want your officers and above to use the sell command(this command in the wrong hands could devistate a guild) you would type 'GLD_lvls 1' to set acces to officers.
 * a guild master may turn on/off features like guild_invite. this is a feature that allows guild flags to offer non-guild players a chance to join the guild.
  * but the guild master doesnt want all that riff-raff joining the guild. type the command 'help set guild_invite' 
  * ![](http://i.imgur.com/ZpEri7t.png)
  * in the picture above you will see the settings current setting and an example. now you want to turn it off. just type 'set guild_invite 0' and the system for only your guild will turn off.

 * the 'help set xxx_xxx' will porduce info for the specific command/setting xxx_xxx
  * for example. the admin can turn on/off the 'Anarchy' system. just type 'help set anarchy' and a small bit of info about it will be posted in the chat screen.
  * to turn it on just type 'set anarchy 1' and now the anarchy system is active.

 * ok for you more advanced users who say 'wait a minute cant i change the word for commands and others.?'
  * YES . YES you can.currently your guild members type 'commands' to list all the commands they can use.
  * but as a guild master you can change the word 'commands' to 'comm' or 'com' or 'fucker' or what-ever you want it to be. just type 'set commands comm' and now the guildmembers must type 'comm' to list commands.
  * ![](http://i.imgur.com/Cxje3ne.png)
  * in the pic above now i have to type 'comm' to list all my commands.