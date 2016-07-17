Fighter has all the properties of [GameObject](GameObject), in addition to those listed below.

| Parent |
| --- |
| [GameObject](GameObject) |

All properties are read-only. Any changes made to them will only appear in that local instance of the script.

Properties | Descriptions
:---: | ---
**team** | The team number of the fighter. Teams start at 0.
**id** | Each fighter has an identifying number that is unique to its team. ID's start at 0.
**health** | The current health of the fighter. This is decreased whenever it takes damage. When its health reaches 0, the fighter is destroyed. [See Rules](Rules#combat)
**maxHealth** | The starting health of the fighter.
**cooldown** | The current cooldown of the fighter.
**shootCooldown** | Cooldown is set to shootCooldown every time the fighter shoots.
**bulletSpeed** | The initial speed of bullets shot by this fighter. [See Rules](Rules#combat)
**bulletDamage** | The damage of bullets shot by this fighter. [See Rules](Rules#combat)
**turnSpeed** | The amount this fighter can turn in one frame. [See Rules](Rules#movement-and-turning)

<br>
These functions can only be called by the local fighter.

Self_Functions | Descriptions | Defaults
:---: | --- | ---
**moveForward( speed )<br>moveForward()** | Accelerates the fighter forward by the given speed. A speed between -1 and 1 should be used. A negative speed will move the fighter backward. [See Rules](Rules#movement) | speed = 1
**moveBackward( speed )<br>moveBackward()** | Accelerates the fighter backward by the given speed. A speed between -1 and 1 should be used. A negative speed will move the fighter forward. [See Rules](Rules#movement) | speed = 1
**moveLeft( speed )<br>moveLeft()** | Accelerates the fighter to the left by the given speed. A speed between -1 and 1 should be used. A negative speed will move the fighter to the right. [See Rules](Rules#movement) | speed = 1
**moveRight( speed )<br>moveRight()** | Accelerates the fighter to the right by the given speed. A speed between -1 and 1 should be used. A negative speed will move the fighter to the left. [See Rules](Rules#movement) | speed = 1
**moveToward( gameObject , speed )**<br>**moveToward( vector2 , speed )**<br>**moveToward( x , y , speed )<br><br>moveToward( gameObject )**<br>**moveToward( vector2 )**<br>**moveToward( x , y , )** | Accelerates the fighter toward the given object or position by the given speed. A speed between -1 and 1 should be used. A negative speed will move the fighter away from the target. [See Rules](Rules#movement) | speed = 1
**turnLeft( speed )<br>turnLeft()** | Rotates the fighter anti-clockwise by the given speed. A speed between -1 and 1 should be used. A negative speed will turn the fighter to the right. | speed = 1
**turnRight( speed )<br>turnRight()** | Rotates the fighter clockwise by the given speed. A speed between -1 and 1 should be used. A negative speed will turn the fighter to the left. | speed = 1
**turnToward( gameObject )**<br>**turnToward( vector2 )**<br>**turnToward( x, y )** | Rotates the fighter to face the given object or position.
**shoot()** | Creates a bullet that moves in the direction the fighter is facing, and sets cooldown = shootCooldown. Only works if cooldown is 0.
**isFacingFighter()** | Returns true if the fighter is facing another fighter.
**isFacingAlly()** | Returns true if the fighter is facing another fighter on the same team.
**isFacingEnemy()** | Returns true if the fighter is facing another fighter on a different team.
⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊ | | ⚊⚊⚊⚊⚊

Ally Functions | Descriptions
:---: | ---