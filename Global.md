The Global class contains static and constant data that multiple objects need to be able to access and change on a global scale. I originally had a singleton game controller that held the data but that became difficult to control and debug when the project grew in scale. I tried to put as few pieces of data in the class as possible and ended up with these few that need access from a wide range of subclasses
* Pixels Per Unit: used to maintain a consistent pixel size throughout the game. Should be used for objects that need to snap to the invisible pixel grid
* Buffer: used for collision checking and debuffer collision boxes in order to keep collisions smooth and perfectly lined up
*Main Camera: used by UI elements and any scripts that keep track if objects are on screen
* Player: used by objects that need to access player data (ex: Health, position, etc…) through the IPlayer interface or Physics Object class that the player inherits from
* Paused: used to control the paused state of everything that moves, is broken down and controlled through the Pause class
  * Muted: also controlled by the Pause class, controls the state of the muted state
* StartPosition: position to start the player at when a level first starts, set by level changes and read back into the player
