# columns:

1. entry:

 unique entry id that corresponds with commands entry id.

2. name

 commands column name
  
3. description

     basic description of what the column is used for.

4. example

 an example of how to change its value if not LOCKED.

5. command_level

 * command level = who can change the value.(1-4 = Guild Master :: 5 = minimum GM rank :: 6 = Admin :: 7 = system-locked)
 * command level = who can use the command(1-4 = guild member flexiable command ranks(player, buyer, seller, guild master))
 * 7 is system wide and only changeable via sql editing program. But recommended not changing unless you know what your doing.
 