I made some updates on my previous particle unity project. Now the particles are generated when the mouse is clicked. particles shot randomly in positions and rotations, and their color changes from green to pink. 


## Process: 
First, I added a particle system and adjusted some of its properties to achieve the desired visual effect. 

Then, I added a sphere GameObject that is controlled by key presses and allows the particles to follow its path. Below is the script I used.

## Code:
[Particle Lifetime and Renderer Code](https://github.com/erikaen/Generative-Art-with-the-Unity-Game-Engine/blob/main/Week2/particle.cs)

[Particle, Sphere, and Cube Prefab Generate Code](https://github.com/erikaen/Generative-Art-with-the-Unity-Game-Engine/blob/main/Week2/particleshoot.cs)

## Challenge: 
Figuring out the visuals - Adjusting the particle system properties such as the number of particles, emission rate, and speed to achieve the desired visual effect was quite challenging. I had to experiment with different settings until I found the right combination.
To add a playful element, I decided to incorporate key commands to control the particle shooter. This added an interactive aspect to the experience, allowing users to trigger the particle effect at will by pressing a key on the keyboard.


## Resource:
https://docs.unity3d.com/ScriptReference/Renderer-enabled.html

https://docs.unity3d.com/560/Documentation/ScriptReference/Random.html

## Inspiration:
https://borisfx.com/products/particle-illusion/?product=particle-illusion-pro&host=standalone&purchase-options=new-annual-subscription
<img width="406" alt="Screenshot 2024-03-25 at 10 21 13 PM" src="https://github.com/erikaen/Generative-Art-with-the-Unity-Game-Engine/assets/53731774/151e3c0a-ea98-4f24-918f-ad1638022d88">