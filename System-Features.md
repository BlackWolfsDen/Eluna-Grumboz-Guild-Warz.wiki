**System Features**

***
1. guild_invite
 * guild level feature.
 * settings 0 = off / 1 = on
 * this allows non-guild members to interact with the guild flags. if a guild master set it to on then when a non-guild player clicks a flag it will open a gossip menuu to offer the player an option to join that guild.
 * default = 1

2. flag_require
 * Admin level feature.
 * settings 0 = off / 1 = on.
 * this will require that ALL guards must be killed before an invader can take a flag.
 * default 0

3. anarchy
 * Admin level feature.
 * settings 0 = off / 1 = on.
 * this allows same faction invasions. Ally vs Ally vs Horde vs Horde.
 * default 0

4. f_timer
 * Admin level feature.
 * settings 0 = off / 1 = on.
 * this allows a `no-tag-flag` timer to be applied to a flag when it spawns so an area cant be taken until the timer expires.
 * the s_timer is the timer setting.
 * default 0
 
5. s_timer
 * duration timer for `no-tag-flag` timer
 * value in ms. 1000 = 1 second // 60000 = 1 minute
 *  default 300000 = 5 minutes.

6. gift_count
 * Admin level feature.
 * this will gift x amount of the custom currency to a newly created guild's guild master to help them get started.
 * default 25

7. Guild Ranking
 * Now Guilds are ranked based on there total value of all there locations.
 * Use '/g rank' to view the list of tope guilds.
 * All guilds will receive a rank but the admin can change how many to show in the list.
 * when non-guild players interact with guild flags they will see how the Guild ranks.
 * When a guild members uses '/g info' on a location they will view how the Guild ranks.
 * ![Guild ScoreBoard](http://i.imgur.com/aW3uO6C.jpg)