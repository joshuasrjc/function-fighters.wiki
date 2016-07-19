Tables | Descriptions
--- | ---
**game** | A reference to the Game table. [See Game](Game)
**this** | A reference to the local fighter. [See Fighter](Fighter)
**Vector2** | Used to construct vectors with Vector2.new( x , y ). [See Vector2](Vector2)

Functions | Descriptions
--- | ---
**print( message )** | Sends a message to everyone on the server.

Events | Descriptions
--- | ---
**update()** | This event is called every cycle, after every other event has been called.
**recieveMessage( arg1, arg2, ... )** | See [Fighter.sendMessage()](Fighter#ally-functions)
**onHit( damage )** | This event is called when the local fighter takes damage.<br>**damage**: The amount of damage taken.
**onFighterShotBullet( fighter )** | This event is called whenever another fighter shoots a bullet.<br>**fighter**: The fighter that shot.
**onFighterDestroyed( fighter )** | This event is called whenever a fighter is destroyed.<br>**fighter**: The fighter that was destroyed.
⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊⚊ | 

Removed | Descriptions
--- | ---
os | The os library and its functions have been removed.
math.random()<br>math.randomseed() | These two random functions are removed, and cannot be called.