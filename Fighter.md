Fighter has all the properties of [GameObject](GameObject), in addition to those listed below.

| Parent |
| --- |
| [GameObject](GameObject) |

All properties are read-only. Any changes made to them will only appear in that local instance of the script.

Properties | Descriptions
:---: | ---
**team** | The team number of the fighter. Teams start at 1.
**id** | Each fighter has an identifying number that is unique to its team. ID's start at 1.
**health** | The current health of the fighter. This is decreased whenever it takes damage. When its health reaches 0, the fighter is destroyed. [See Rules](Rules#combat)
**maxHealth** | The starting health of the fighter. [See Rules](Rules#combat)
**cooldown** | The current cooldown of the fighter.
**shootCooldown** | Cooldown is set to shootCooldown every time the fighter shoots. [See Rules](Rules#combat)
**bulletSpeed** | The initial speed of bullets shot by this fighter. [See Rules](Rules#combat)
**bulletDamage** | The damage of bullets shot by this fighter. [See Rules](Rules#combat)
**turnSpeed** | The amount this fighter can turn in one frame. [See Rules](Rules#movement)

Functions | Descriptions
:---: | ---
**isFacing( gameObject )<br>isFacing( gameObject , tolerance )** | Returns true if the fighter is looking at the given gameObject.
⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊ |

<br>
These functions can only be called by the local fighter. For movement and turning functions, speed is optional. If omitted, speed defaults to 1.

This Functions | Descriptions
:---: | --- | ---
**moveForward()<br>moveForward( speed )** | Accelerates the fighter forward by the given speed. A speed between -1 and 1 should be used. A negative speed will move the fighter backward. [See Rules](Rules#movement)
**moveBackward()<br>moveBackward( speed )** | Accelerates the fighter backward by the given speed. A speed between -1 and 1 should be used. A negative speed will move the fighter forward. [See Rules](Rules#movement)
**moveLeft()<br>moveLeft( speed )** | Accelerates the fighter to the left by the given speed. A speed between -1 and 1 should be used. A negative speed will move the fighter to the right. [See Rules](Rules#movement)
**moveRight()<br>moveRight( speed )** | Accelerates the fighter to the right by the given speed. A speed between -1 and 1 should be used. A negative speed will move the fighter to the left. [See Rules](Rules#movement)
**moveToward( gameObject )<br>moveToward( vector2 )<br>moveToward( x , y , )<br><br>moveToward( gameObject , speed )<br>moveToward( vector2 , speed )<br>moveToward( x , y , speed )** | Accelerates the fighter toward the given object or position by the given speed. A speed between -1 and 1 should be used. A negative speed will move the fighter away from the target. [See Rules](Rules#movement)
**turnLeft()<br>turnLeft( speed )** | Rotates the fighter anti-clockwise by the given speed. A speed between -1 and 1 should be used. A negative speed will turn the fighter to the right. [See Rules](Rules#turning)
**turnRight()<br>turnRight( speed )** | Rotates the fighter clockwise by the given speed. A speed between -1 and 1 should be used. A negative speed will turn the fighter to the left. [See Rules](Rules#turning)
**turnToward( gameObject )<br>turnToward( vector2 )<br>turnToward( x, y )** | Rotates the fighter to face the given object or position. [See Rules](Rules#turning)
**shoot()** | Creates a bullet that moves in the direction the fighter is facing, and sets cooldown = shootCooldown. Only works if cooldown is 0.
**isFacingFighter()** | Returns true if the fighter is facing another fighter.
**isFacingAlly()** | Returns true if the fighter is facing another fighter on the same team.
**isFacingEnemy()** | Returns true if the fighter is facing another fighter on a different team.
⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊ | | ⚊⚊⚊⚊⚊

Ally Functions | Descriptions
:---: | ---
**sendMessage( arg1, arg2, ... )** | Use this function to send a message to an ally. This will trigger a recieveMessage event in the next cycle. You can pass any number of arguments of any type. <a name="sendmessage" />
⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊ | 