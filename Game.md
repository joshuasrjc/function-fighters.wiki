All properties are read-only. Any changes made to them will only appear in that local instance of the script.

Properties | Descriptions | Tested
:---: | --- | :---:
**width** | The width of the arena. | No
**height** | The height of the arena. | No
**top** | The top boundary of the arena. | No
**bottom** | The bottom boundary of the arena. | No
**left** | The left boundary of the arena. | No
**right** | The right boundary of the arena. | No
**nTeams** | The number of teams at the beginning of the game. | No
**nFightersPerTeam** | The number of fighters per team at the beginning of the game. | No
**time** | The number of frames that have passed since game start. Time starts at 0. | No
***

Functions | Descriptions | Tested
:---: | --- | :---:
**getDistanceTo( gameObject )<br>getDistanceTo( vector2 )<br>getDistanceTo( x , y )** | Returns the distance between the local fighter and the given object or position. | No
**getDirectionTo( gameObject )<br>getDirectionTo( vector2 )<br>getDirectionTo( x , y )** | Returns the angle from the local fighter to the given object or position. The angle is in radians, and between -π and π. | No
**getFighters()** | Returns an array of all other fighters that are still alive. If no other fighters are alive, returns an empty array. The array does not contain the local fighter. | No
**getAllies()** | Returns an array of fighters that are still alive, and on the same team as the local fighter. If no allies are alive, returns an empty array. The array does not contain the local fighter. | No
**getEnemies()** | Returns an array of enemies that are still alive, and on a different team than the local fighter. If no enemies are alive, returns an empty array. | No
**findClosestFighter()** | Returns the fighter that is closest to the local fighter. If no other fighters are alive, returns nil. | No
**findClosestAlly()** | Returns the closest fighter that is on the same team as the local fighter. If no allies are alive, returns nil. | No
**findClosestEnemy()** | Returns the closest fighter that is on a different team than the local fighter. If no enemies are alive, returns nil. | No
**findFarthestFighter()** | Returns the fighter that is farthest from the local fighter. If no other fighters are alive, returns nil. | No
**findFarthestAlly()** | Returns the farthest fighter that is on the same team as the local fighter. If no allies are alive, returns nil. | No
**findFarthestEnemy()** | Returns the farthest fighter that is on a different team than the local fighter. If no enemies are alive, returns nil. | No
**findWeakestFighter()** | Returns the fighter with the lowest health that is not the local fighter. If no other fighters are alive, returns nil. | No
**findWeakestAlly()** | Returns the fighter with the lowest health that is on the same team as the local fighter. If no allies are alive, returns nil. | No
**findWeakestEnemy()** | Returns the fighter with the lowest health that is on a different team than the local fighter. If no enemies are alive, returns nil. | No
**findStrongestFighter()** | Returns the fighter with the highest health that is not the local fighter. If no other fighters are alive, returns nil. | No
**findStrongestAlly()** | Returns the fighter with the highest health that is on the same team as the local fighter. If no allies are alive, returns nil. | No
**findStrongestEnemy()** | Returns the fighter with the highest health that is on a different team than the local fighter. If no enemies are alive, returns nil. | No
—————————————— | 