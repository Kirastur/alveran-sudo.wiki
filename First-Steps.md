## Simple Example
For a simple implementation, do the following: 
1. Create a region in WorldGuard and name it "alveran".
1. Create a LuckPerms Group and name it "alveran".
1. Give your player the permissions "alveran.priest" and "alveran.acolyte".
1. With you player move inside the region.
1. Execute "/alveran" from the console or form a command block.

## Results
Now you can see the result:
1. A message printed in the cosole that the player was blessed.
1. The player gets a message about his blessing.
1. In LuckPerms the player has an additional temp group

The flags of the region do not matter (e.g. passthrough). If more than one player with the appropriate permission stay inside this region, all of this players (fullfilling the both requirements) are blessed.