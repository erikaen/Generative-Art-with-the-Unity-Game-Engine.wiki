## Video Documentation:
https://youtu.be/g02ENsATLkM

## Process: 
- Loop through the number of objects to create, randomly choosing between two types of sphere prefabs. Position them randomly within a specified range.
- Each sphere is equipped with a Rigidbody for physics interactions, and a Sphere Collider for collision detection.
- Apply a random force and torque to each sphere to simulate varied and naturalistic movement. The force and direction are determined randomly within specified limits.
- Randomly connect spheres with either a SpringJoint or HingeJoint to introduce complex inter-object dynamics.
- Randomly instantiate lights attached to some spheres, enhancing visual dynamics and emphasizing the random movement patterns.
- A coroutine (ApplyWindForce) runs continuously, applying a wind force in a specified direction and with set strength to all spheres, simulating environmental influence.

## Code:
[Sphere Collision Code](https://github.com/erikaen/Generative-Art-with-the-Unity-Game-Engine/blob/main/Week4/PhysicsArtwork.cs)

## Challenge: 
- Ensuring that the joints and physics interactions did not result in unrealistic behavior or excessive computational overhead was a challenge. Adjusting the joint properties and physics settings for optimal performance and visual realism required iterative testing and fine-tuning.
