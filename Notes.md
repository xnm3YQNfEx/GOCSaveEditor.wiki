I might try to document some of my findings here.

- Looking at the save, may be using null bytes as delmiters between data values, or the game has some way to determine the boundary between objects by maintaining counts of structs with known fixed sizes and datatypes.
- Have been able to modify some string values like street names, team names, and compress and verify the save loaded with the change observed
- Trying to edit the money in the save caused the game to fail to load. Possibly using a checksum byte, though did set it to a high value, so maybe signed