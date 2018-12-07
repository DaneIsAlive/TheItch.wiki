# One-way platforms 
* Physics2D layer Collision Mask determines whether collisions occur
* Collision between an object (player) and one-way platforms
  * Disabled when jump pressed
  * Disabled when moving upwards
  * Enabled when moving downwards
* Collision never occurs when the distance between object and object colliding with is 0
  * Distance of 0 indicates the object is inside the object colliding with
