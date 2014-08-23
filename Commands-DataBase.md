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

18. **details_loc**

19. **table**

20. **GM_admin**

21. **GM_minimum**

22. **currency**

23. **loc_cost**

24. **farm_cost**

25. **barrack_cost**

26. **hall_cost**

27. **pig_cost**

28. **guard_cost**

29. **farm_L**

30. **barrack_L**

31. **hall_L**

32. **pig_L**

33. **guard_L**

34. **pig_payz**

35. **gift_count**

36. **flag_require**

37. **server**

38. **flag_id**

39. **farm_id**

40. **barrack_id**

41. **hall_id**

42. **pig_id**

43. **guard_id**

44. **x1**

45. **x2**

46. **x3**

47. **command_set**

48. **anarchy**

49. **f_timer**

50. **s_timer**
