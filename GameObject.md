| Children |
| --- |
| [Fighter](Fighter) \| [Bullet](bullet) | 
***

All properties are read-only. Any changes made to them will only appear in that local instance of the script.

Properties | Descriptions
:---: | --- | ---
**radius** | The radius of the circle used for collisions.
**position** | A 2D [vector](Vector2). The center of the object within the game world.
**velocity** | A 2D [vector](Vector2). Each object moves its velocity every frame.
**thrust** | The amount this fighter can accelerate in one frame. [See Rules](Rules#movement)
**rotation** | The rotation of the object in radians.
**rotationalVelocity** | Each object turns its rotationalVelocity every frame.
**mass** | The mass of the object. Equal to the surface area of its circle: π r ²
**elasticity** | A number between 0 and 1. Whenever an object collides, its velocity is multiplied by its elasticity.
**friction** | A number between 0 and 1. Each object's velocity is multiplied by ( 1 - friction ) every frame.