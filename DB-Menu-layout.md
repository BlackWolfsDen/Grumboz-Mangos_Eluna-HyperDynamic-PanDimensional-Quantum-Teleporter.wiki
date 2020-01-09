Here you can add custom menus to your teleporter and limit how they can become accessible.

# Here is a list of the settings
1. **menu_id**
     - this entry is a sequential entry id that is used to link entries to a menu.

2. **menu_title**
     - This is the name for the menu.

3. **menu_icon**
     - This is the GossipMenu icon:
          - 0=bubble::1=bag::2=flight::3=book::4=wheel::5=wheel
          - 6=bag dot::7=bubble dots::8=tabard::9=2swords::10=dot

4. **menu_team**
     - You can limit access to this menu by team:
          - 0 = ally , 1 = horde , 2 = both_PvP, 3 = both_neutral, 4 = gm

5. **menu_level**
     - You can limit access to this menu to a players minimum level.

6. **menu_expansion_low**
     - you can limit access to the menu by limiting the lowest expansion it supports.

7. **menu_expansion_high**
     - you can cap access to the menu by capping the highest build it can support.(in case of custom maps or gps changes).

8. **menu_realm_low**
     - you can limit access to the menu by limiting the lowest realmID it supports.

9. **menu_realm_high**
     - you can limit access to this menu by setting the highest realmID it supports. 
     - IF low AND high are equal, then the menu will only be available to that specific realmID. (i.e. custom import maps)
