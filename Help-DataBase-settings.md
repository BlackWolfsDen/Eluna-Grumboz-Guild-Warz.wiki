# columns:

1. entry
     unique entry id that corosponds with commands entry id.
2. name
    commands column name
  
3. description
     basic description of what the column is used for.

4. example
     an example of how to change its value if not LOCKED.

5. command_level
     1-4 = Guild Master ::1-4 and 5-6 = Game Master Admin
     values identifying who can edit the `commands` column's value.
     1-4 is only within the specific guild.
     5-6 is system wide changeable by the admin only.
     7 is system wide and only changeable via sql editing program. But recommended not changing unless you know what your doing.
 