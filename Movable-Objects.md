# Movable Objects
* When the player collides with a Movable Object an input force is applied to that object equal in magnitude to the move velocity of the player minus the distance from the player to the object (the amount the player could move into the object) at the time of the collision.
* The input force is applied immediately and a value is returned of how far that object actually moved.
  * If the object had no collisions it would return the full magnitude of the players move velocity.
* The returned value is then used as the distance to Collision for the player and is compared against other possible values to find the lowest. See Custom Physics 
  * If the movable object doesn’t collide and the player the only collision is the moveable object, the player will move uninhibited. 
