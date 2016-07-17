Fighter has all the properties of [GameObject](GameObject), in addition to those listed below.
***

| Parent |
| --- |
| [GameObject](GameObject) |
***

All properties are read-only. Any changes made to them will only appear in that local instance of the script.

Properties | Descriptions | Tested
:---: | --- | ---
**team** | The team number of the fighter. Teams start at 0. | No
**id** | Each fighter has an identifying number that is unique to its team. ID's start at 0.
**health** | The current health of the fighter. This is decreased whenever it takes damage. When its health reaches 0, the fighter is destroyed. [See Rules](Rules#combat)
**maxHealth** | The starting health of the fighter.
**cooldown** | The current cooldown of the fighter.
**shootCooldown** | Cooldown is set to shootCooldown every time the fighter shoots.
**bulletSpeed** | The initial speed of bullets shot by this fighter. [See Rules](Rules#combat)
**bulletDamage** | The damage of bullets shot by this fighter. [See Rules](Rules#combat)
**thrust** | The amount this fighter can accelerate in one frame. [See Rules](Rules#movement-and-turning)
**turnSpeed** | The amount this fighter can turn in one frame. [See Rules](Rules#movement-and-turning)
***

These functions can only be called by the local fighter.

Self Functions | Descriptions
:---: | ---
**moveForward( speed )** | 
**moveBackward( speed )** | 
**moveLeft( speed )** | 
**moveRight( speed )** | 
**moveToward( gameObject , speed )**<br>**turnToward( vector2 , speed )**<br>**turnToward( x , y , speed )** | 
**turnLeft( speed )** | 
**turnRight( speed )** | 
**turnToward( gameObject )**<br>**turnToward( vector2 )**<br>**turnToward( x, y )** | 
**shoot()** | 
**isFacingFighter()** | 
**isFacingAlly()** | 
**isFacingEnemy()** | 
***

Ally Functions | Descriptions
:---: | ---