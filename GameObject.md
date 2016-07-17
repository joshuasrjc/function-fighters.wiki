| Children |
| --- |
| [Fighter](Fighter) \| [Bullet](bullet) | 
***

All properties are read-only. Any changes made to them will only appear in that local instance of the script.

____Properties____ | ____Descriptions____
:---: | --- | ---
**radius** | The radius of the circle used for collisions.
**position** | A 2D [vector](Vector2). The center of the object within the game world.
**velocity** | A 2D [vector](Vector2). Each object moves its velocity every frame.
**speed** | The current speed of the object. The magnitude of its velocity.
**thrust** | The amount this object can accelerate in one frame. [See Rules](Rules#movement)
**rotation** | The rotation of the object in radians.
**rotationalVelocity** | Each object turns its rotationalVelocity every frame.
**mass** | The mass of the object. Equal to the surface area of its circle: π r ²
**uid** | A unique identification number.

____Operations____ | ____Descriptions____
--- | ---
obj1 == obj2 | Compares the uids of the two objects. Returns true if they are the same, otherwise returns false.
████████████ | ███████████