## Scripts
Each team has a script. A different instance of that script is run on each of the team's fighters. Scripts will need to contain the function update(game, self) in order to run. [Click here](Examples) for some example scripts. Any code outside of the update function, or any other global function is run at game start.

## Game Start
At the beginning of the game, each team is given four fighters. Each of those fighters is given an ID ranging from 0 to 3. The fighters are placed in their starting positions, and a new instance of each team's script is created for each fighter.

## Cycles
The game is played in cycles. By default, there are 50 cycles per second, but this may vary. Because of this, you should base any timing elements in your script on cycles, rather than real time. Here's a breakdown of what happens each cycle:
* The update(game, self) function in each fighter's script is called.
* Bullet collisions
* Movement Physics
* Collision Physics