The explosion of particles that seek a point is probably the coolest effect in the game and was also one of the trickiest to implement. 

## Two different effects
The first thing to note is that the player actually has two different particle effects. One fore regular emission and another for the explosions. Splitting up the two particle behaviors became necessary when I needed to control the explosion without affecting the regular emission as well as give the explosion particles a greater speed and altered noise function. 

### Regular 
The regular emission is as simple as calling Play and Stop on the ParticleSystem when the mouse is being clicked. These particles are emitted from a circle at a random angle and collide with the player; this causes the subtle effect of the player pushing particles out of the way. The particles also fade in and out slightly and have a small noise function. All this is controlled in the inspector through the ParticleSystem Component 

### Explosion 
Identical to the Regular Emission but with a greater initial speed and a much stronger noise function. Emission and movement are controlled almost entirely through a script. 

## How to Explode
### Fields related to the particle system

`ParticleSystem part;`Reference to the ParticleSystem Component 

`ParticleSystem.Particle[] particles;` Array of all the particles being controlled. Assigned to an empty array with length part.main.maxParticles in Awake().

`int sentParticles` Keeps track of how many particles still need to reach the target 

`bool sending;` True when the particles are being sent to the target

### Fields related to the target
`Vector2 target` current worldspace position of the target

`bool moving` True when the target is a moving target

`Transform stillTarget` Target Transform when moving == false

`MovingObject movingTarget` (Contains move velocity information) Target MovingObject when moving == true



 