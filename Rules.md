## Scripts
Each team has a script. A different instance of that script is run on each of the team's fighters. Scripts will need to contain the function update(game, self) in order to run. [Click here](Examples) for some example scripts. Any code outside of the update function is run at game start.

## Arena
Each game is played in a flat, 2D plane. Each point in the plane has an x and a y coordinate. The x-axis is horizontal, and grows to the right. The y-axis is vertical, and grows downward. The origin, point (0, 0), is in the center of the plane. Each object has a position coordinate, which represents the center on that object within the arena.

The arena has boundaries, the dimensions of which are given by [game.width](Game) by [game.height](Game). A fighter cannot leave this boundary.

## Game Start
At the beginning of the game, each team is given four fighters. Each of those fighters is given an ID ranging from 0 to 3. The fighters are placed in their starting positions, and a new instance of each team's script is created for each fighter.

## Movement and Turning
Before each update is called, the acceleration and turning are each set to 0. Then, each movement functions adds to the fighters acceleration, and each turning function adds to its turning.

The magnitude of both acceleration and turning should be between 0 and 1 by the end of each update function, with 0 representing no movement or turning, and 1 representing thrust or turnSpeed.

## Combat
Each fighter starts with an amount of health equal to its maxHealth. Whenever a fighter is hit by a bullet, that fighter's health is decreased by the bullet's damage. When a fighter reaches 0 health, the fighter is destroyed.

Fighters can shoot bullets once every few frames. When a fighter shoots, a bullet is created traveling in the direction the fighter is facing, with a speed equal to the fighter's shootSpeed. Its cooldown is set to equal its shootCooldown. Cooldown will decrease by 1 every frame, until it reaches zero. A fighter cannot shoot while its cooldown is greater than zero.



## Cycles
The game is played in cycles. By default, there are 50 cycles per second, but this may vary. Because of this, you should base any timing elements in your script on cycles, rather than real time. Here's a breakdown of what happens each cycle:

1. Script Step
 * For each fighter:
 * Acceleration and turning are each set to 0.
 * Cooldown is decreased by 1.
 * The function update(game, self) is called.
 * The magnitude of acceleration is capped at 1, then multiplied by the fighter's thrust.
 * The magnitude of turning is capped at 1, then multiplied by the fighter's turnSpeed.
2. Bullet Step
 * Any bullets that would move into an enemy fighter in this cycle's movement step deal damage to that fighter, and are destroyed.
3. Movement Step
 * For each object:
 * Acceleration is added to velocity.
 * Velocity is capped at maxSpeed.
 * Velocity is added to position.
 * Velocity is multiplied by (1 - friction)
 * Turning is added to rotation.
4. Collision Step
 * Each colliding object checks whether it moved into another colliding object. If it did, they both bounce off each other, and their velocities are each multiplied by their elasticity. [Elastic Collisions](https://en.wikipedia.org/wiki/Elastic_collision) are used for this step.