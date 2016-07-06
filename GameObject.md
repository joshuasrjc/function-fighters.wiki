## GameObject
| Children |
| --- |
| [Fighter](Fighter), [Bullet](bullet) | 
***
Property | Description | Default
--- | --- | ---
**object.radius** | The radius of the circle used for collisions. | 16
**position** | A 2D vector with an x and a y component. The center of the object within the game world.
**velocity** | A 2D vector with an x and a y component. Each object moves its velocity every frame.
**rotation** | The rotation of the object in radians.
**rotationalVelocity** | Each object turns its rotationalVelocity every frame.
**mass** | The mass of the object. Equal to the surface area of its circle: π×r² | 256π ≈ 804.25
**elasticity** | A number between 0 and 1. Whenever an object collides, its velocity is multiplied by its elasticity. | 1
**friction** | A number between 0 and 1. Each object's velocity is multiplied by ( 1 - friction ) every frame. | 0