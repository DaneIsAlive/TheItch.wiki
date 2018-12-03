# Custom Physics 
Based off [Unity 2D Platformer Character Controller Tutorial](https://www.youtube.com/watch?v=wGI2e3Dzk_w&t=9s) but heavily modified for specific use

## Vertical / Gravity Collisions
* Gravity vector added to ‘vertical’ velocity
* Cast the colliders out along gravity velocity
* Loop through objects collided with
  * Grounded if object moving downwards (in direction of gravity)
  * Set vertical velocity to zero 
  * Set the move distance to the shortest distance to collision
  * Set the ground normal to object’s normal vector
* Move  shortest distance along original ‘vertical’ velocity vector 

## Horizontal / Movement Collisions
* Get input velocity from player or any other outside source
* Project input velocity onto vector perpendicular ground normal
* Cast the colliders out along projected input velocity
* Loop through objects collided with
  * Set the move distance to the shortest distance to collision
* Move  shortest distance along original ‘vertical’ velocity vector 
