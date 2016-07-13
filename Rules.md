### Cycles
The game is played in cycles. By default, there are 50 cycles per second, but this may vary. Because of this, you should base any timing elements in your script on cycles, rather than real time. Here's a breakdown of what happens each cycle:
* The update() function in each fighter's script is called.
* Bullet collisions
* Movement Physics
* Collision Physics