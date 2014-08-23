# commands:
1. guild
2. commands
3. info_loc
4. list_loc
5. tele
6. version
7. loc
8. farm
9. barrack
10. hall
11. pig
12. guard
13. GLD_lvlb
14. GLD_lvls
15. respawn_flag
16. details_loc
17. table
18. GM_admin
19. GM_minimum
20. currency
21. loc_cost
22. farm_cost
23. barrack_cost
24. hall_cost
25. pig_cost
26. guard_cost
27. farm_L
28. bararack_L
29. hall_L
30. pig_L
31. guard_L
32. pig_payz
33. gift_count
34. flag_require
35. Server
36. flag_id
37. farm_id
38. barrack_id
39. hall_id
40. pig_id
41. guard_id
42. x1
43. x2
44. x3
45. command_set
46. anarchy
47. f_timer
48. s_timer

***
Each row of commands is for each unique guild.

1. **Guild**

 Name of the guild that a row of commands belong too.(allows for the modifiable commands)
 default entry "SERVER" is used by the core - DO NOT DELETE -

2. **commands**

 this entry is used to list all available commands to the player.

 default = "commands"

 command level `1` - player

 example"/guild commands" will produce a list of commands and settings available to the player.


3. **info_loc**

 this entry will allow guildmembers to produce a list of information about the location they are currently in.

 default = "info"

 command level `1` - player

 example "/guild info" will list the basic info about a location ie. location id, owner, and whats there.


4. **list_loc**

 this entry will allow a guild member to produce a list of all locations there guild owns.

 default = "list"

 command level `1` - player

 example"/guild list" will produce a dynamic rows locations they own with info for each location by location id.


5. **tele**

 this entry allows players to teleport to there guild owned locations.

 default = "gtele"

 command level `1` - player

 example "/guild gtele 12345" will teleport a guild member to location 12345 if they own that location.


6. **version**

 this entry allows any guildmember to just the usless version info of Guild Warz

 default = "ver"

 command level `1` - player

 example "/guild ver" will produce a list of the core script versions ie. GGW version,  core version, pigpayz version, teleporter version, PvP version.


7. **loc**

 this entry is used for buy/sell/reset/lock target."the ground your guild will build upon."

 default "area"

 command level `4` - Guild Master

 example "/guild buy area" will allow a guild member with a rank that is allowed to buy , to make purchases with custom currency.


8. **farm**

 this entry is used to identify buy/sell/reset target. "name of the thing that makes pigs lol"

 default = "farm"

 command level `4` - Guild Master

 example "/guild sell farm" will allow a guildmember with acces to sell commands to sell a farm for custom currency.


9. **barracks**

 this entry is used for buy/sell/reset target."name of the thing that makes guards lol"

 default = "barracks"

 command level `4` - Guild Master

 example "/guild buy barracks" will allow member with access to commands to purchase a barracks to make guards.


10. **hall**

 this entry is used for buy/sell/reset target."the big ass building"

 default = "hall"

 command level `4` - Guild Master

 example "/guild buy hall" will allow a member to add a big ol` hall if they have access to the buy command


11. **pig**

 this command is used for buy/sell/reset target."its just a pig but you could name it porker"

 default = "pig"

 command level `4` - Guild Master

 example "/guild sell pig" will allow a member to sell a pig if they have access to sell commands.


12. **guard**

 this entry is used for buy/sell/reset target.

 default = "guard"

 command level `4` - Guild Master

 example "/guild buy guard" will allow a member to buy a guard if they can access the buy command


13. **buy**

 this entry is used to buy.
 
 command level `4` - Guild Master

 example "/guild buy area" allows a member with access to buy connad to purchase a location

14. **sell**

 this entry is used to sell.

 command level `4` - Guild Master

 example "/guild sell area" allows a member with access to sell command to sell a location

15. **GLD_lvlb**

 this value is the required level for guild buy command.
 
 value = (guild master = 0, officers = 1 veteran = 2, member = 3, initiate = 4)the more the ranks then the higher the value is for first rank.

 default = 0 guild master only


16. **GLD_lvls**

 this value is the required level for guild sell command.
 
 value = (guild master = 0, officers = 1 veteran = 2, member = 3, initiate = 4)the more the ranks then the higher the value is for lowest rank.

 default = 0 guild master only

17. **respawn_flag**
 
 a command used to respawn a missing flag . only accessible by Game Masters who can acees GM_minimum.

 default = "flag"

 example"/guild flag" will spawn a new location guild flag when the original is missing.
 
18. **details_loc**

 a GM command to list detailed info about a location like "info". requires GM_minimum

 default = "loc"

 example "/guild loc"

19. **table**

 this entry is used to reload all the guild warz tables

 default = "table"

 example "/guild reload table" will reload all the tables if Gm has GM_minimum

20. **GM_admin**

 this entry is where you identify the GM rank of the admin.

21. **GM_minimum**

 this entry is used to identify the minimum required rank for GM's to access the GM commands

22. **currency**

 this is the id of the item used for currency
 
 default = 62006 - "guild coin"

23. **loc_cost**

 this is where you set how much a location base cost is

24. **farm_cost**

 this is where you set the cost to purchase a farm

25. **barrack_cost**

 this is where you set the cost to purchase a barrack

26. **hall_cost**

 this is where you set the cost to purchase a hall

27. **pig_cost**

 this is where you set the cost of each pig

28. **guard_cost**

 this is where you set the cost of each guard

29. **farm_L**

 this is where you set the limit of farms per location

30. **barrack_L**

 this is where you set the limit of barracks per location

31. **hall_L**

 this is where you set the limit of halls per location

32. **pig_L**

 this is where you set the limit of pigs per farm

33. **guard_L**

 this is where you set the limit of guards per barrack

34. **pig_payz**

 this is where  you set the timer for pig_payz in milli-seconds

 default = 1800000

 values = (1 = 1ms :: 1000 = 1 second ::  60000 = 1 minute :: 600000 == 10 minutes :: 900000 == 15 minutes :: 1800000 == 30 minutes)

35. **gift_count**

 this is where you set the amount of custom currency that a guild master recieves when they create a new guild.

 default = 25

36. **flag_require**

 this is where you can set the core to require thatan invading force **MUST** kill **ALL** guards before they can tag the flag.

 values = (0 = off, 1 = on)

 default = 0

 example "/guild set flag_require 1" will set the core to require all guards be killed

37. **server**

 value used by core - DONT EDIT -

38. **flag_id**

 item id used for the flag

 default = 187432 :: core uses a players team value to shift this value +1 when needed

39. **farm_id**

 object id used for the farms

40. **barrack_id**

 object id used for the barracks

41. **hall_id**

 object id used for the halls

42. **pig_id**

 creature id used for the pigs

43. **guard_id**

 creature id used for the guards

44. **x1** -- unused

45. **x2** -- unused

46. **x3** -- unused

47. **command_set**

 this entry is used for changing values in-game

 default = "set"

 example "/guild set flag_require 1" will set the core to require all guards be killed

48. **anarchy**

 this value turns on/off the Anarchy system. same faction invasions on/off

 values = (0 == off, 1 = on)

 default = 0

49. **f_timer**

 this value turns on/off the no-tag-flag-timer. when a new flag is spawned then a timer will not allow it to be tagged until the timer expires.

 values = (0 = off, 1 = on)

 default = 0


50. **s_timer**

 value used for the no-tag-flag-timer duration in seconds

 values = (1 = 1 second )

 default = 300 (seconds)
