All properties are read-only. Any changes made to them will only appear in that local instance of the script.

Properties | Descriptions
:---: | ---
**top** | The top boundary of the game world.
**bottom** | The bottom boundary of the game world.
**left** | The left boundary of the game world.
**right** | The right boundary of the game world.
**nTeams** | The number of teams at the beginning of the game.
**nFightersPerTeam** | The number of fighters per team at the beginning of the game.
**time** | The number of frames that have passed since game start.
***

Functions | Descriptions
:---: | ---
**getDistanceTo( gameObject )<br>getDistanceTo( vector2 )<br>getDistanceTo( x , y )** | Returns the distance between the local fighter and the given object or position.
**getDirectionTo( gameObject )<br>getDirectionTo( vector2 )<br>getDirectionTo( x , y )** | Returns the angle from the local fighter to the given object or position. The angle is in radians, and between -π and π.
**getFighters()** | 
**getAllies()** | 
**getEnemies()** | 
**findClosestFighter()** | 
**findClosestAlly()** | 
**findClosestEnemy()** | 
**findFarthestFighter()** | 
**findFarthestAlly()** | 
**findFarthestEnemy()** | 
**findWeakestFighter()** | 
**findWeakestAlly()** | 
**findWeakestEnemy()** | 
**findStrongestFighter()** | 
**findStrongestAlly()** | 
**findStrongestEnemy()** | 
—————————————— | 