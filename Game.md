All properties are read-only. Any changes made to them will only appear in that local instance of the script.

Properties | Descriptions 
:---: | ---
**width** | The width of the arena. [See Rules](Rules#arena)
**height** | The height of the arena. [See Rules](Rules#arena)
**top** | The top boundary of the arena. [See Rules](Rules#arena)
**bottom** | The bottom boundary of the arena. [See Rules](Rules#arena)
**left** | The left boundary of the arena. [See Rules](Rules#arena)
**right** | The right boundary of the arena. [See Rules](Rules#arena)
**nTeams** | The number of teams at the beginning of the game.
**nFightersPerTeam** | The number of fighters per team at the beginning of the game.
**stalemateTimer** | The number of frames before the game ends in a stalemate.
**time** | The number of frames that have passed since game start. Time starts at 0.
⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊ | 
***

Functions | Descriptions
:---: | ---
**getDistanceTo( gameObject )<br>getDistanceTo( vector2 )<br>getDistanceTo( x , y )** | Returns the distance between the local fighter and the given object or position.
**getDirectionTo( gameObject )<br>getDirectionTo( vector2 )<br>getDirectionTo( x , y )** | Returns the angle from the local fighter to the given object or position. The angle is in radians, and between 0 and 2π.
**getFighters()** | Returns an array of all other fighters that are still alive. If no other fighters are alive, returns an empty array. The array does not contain the local fighter.
**getAllies()** | Returns an array of fighters that are still alive, and on the same team as the local fighter. If no allies are alive, returns an empty array. The array does not contain the local fighter.
**getEnemies()** | Returns an array of enemies that are still alive, and on a different team than the local fighter. If no enemies are alive, returns an empty array.
**findClosestFighter()** | Returns the fighter that is closest to the local fighter. If no other fighters are alive, returns nil.
**findClosestAlly()** | Returns the closest fighter that is on the same team as the local fighter. If no allies are alive, returns nil.
**findClosestEnemy()** | Returns the closest fighter that is on a different team than the local fighter. If no enemies are alive, returns nil.
**findFarthestFighter()** | Returns the fighter that is farthest from the local fighter. If no other fighters are alive, returns nil.
**findFarthestAlly()** | Returns the farthest fighter that is on the same team as the local fighter. If no allies are alive, returns nil.
**findFarthestEnemy()** | Returns the farthest fighter that is on a different team than the local fighter. If no enemies are alive, returns nil.
**findWeakestFighter()** | Returns the fighter with the lowest health that is not the local fighter. If no other fighters are alive, returns nil.
**findWeakestAlly()** | Returns the fighter with the lowest health that is on the same team as the local fighter. If no allies are alive, returns nil.
**findWeakestEnemy()** | Returns the fighter with the lowest health that is on a different team than the local fighter. If no enemies are alive, returns nil.
**findStrongestFighter()** | Returns the fighter with the highest health that is not the local fighter. If no other fighters are alive, returns nil.
**findStrongestAlly()** | Returns the fighter with the highest health that is on the same team as the local fighter. If no allies are alive, returns nil.
**findStrongestEnemy()** | Returns the fighter with the highest health that is on a different team than the local fighter. If no enemies are alive, returns nil.
⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊ | 