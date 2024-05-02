## WebGL:
https://itserierika.itch.io/final1
https://itserierika.itch.io/final2
https://itserierika.itch.io/final5
https://itserierika.itch.io/final4
https://itserierika.itch.io/final3


## Code:
[Light Fade Code](https://github.com/erikaen/Generative-Art-with-the-Unity-Game-Engine/blob/main/Final/FadeInOutLight.cs)

[Shader Fade Code Applied to Particles](https://github.com/erikaen/Generative-Art-with-the-Unity-Game-Engine/blob/main/Final/FadeInOutShaderColor.cs)

[Main Particle Code](https://github.com/erikaen/Generative-Art-with-the-Unity-Game-Engine/blob/main/Final/FadeInOutParticles.cs)

[Sphere Rotation Code](https://github.com/erikaen/Generative-Art-with-the-Unity-Game-Engine/blob/main/Final/RotateAround.cs)

## Description:
"Delve into a visually captivating simulation where particles move within autonomously rotating spheres, demonstrating complex motion patterns and shaders."

## Project Summary:
This project goes beyond basic images, providing a realistic picture of natural phenomena recreated in a controlled environment. Consider a collection of spheres, each representing one of five different elemental forces: fire, water, lightning, ice, and air. Independent particle systems within these dynamic orbs actively participate in an elaborate exhibition in which particles are pushed by physical rules and move in regulated random patterns.
The RotateAround script serves as the director, coordinating the spheres' continuous and smooth rotation, while the FadeInOutParticles script maintains the particles' behavior inside their spatial boundaries. This exact management enables organized variety in particle speed and size, resulting in the formation of distinct and intriguing patterns and movements that capture and engage.
Each elemental sphere is uniquely tailored to reflect its inherent nature: fiery particles flicker and surge with intense, warm colors; water particles flow smoothly with a fluid, cohesive motion; lightning particles dart with fire; ice particles glisten and drift with a slow, chilling and airy grace; and purple air particles whirl in unpredictable, swirling patterns. Additionally, the visual spectacle is amplified by subtly fluctuating lighting effects that enhance the depth and draw viewers deeper into the immersive environment. Custom-scripted shaders provide the crowning touch, ensuring that the particles not only fade in and out smoothly but do so in a way that mirrors the graceful ebb and flow of these elemental phenomena.


## Inspiration:
Inspired by the orderly chaos found in natural systems such as celestial orbits and atomic models, this project explores:
1. **Motion**: Highlighting the continuous and autonomous rotation of spheres with the dynamic internal motion of particles.
2. **Repetition**: Visualized through the cyclic rotations and the looped paths of particles.
3. **Randomization**: Exemplified by the random sizes and directions of the particles to simulate natural particle behavior within a confined space.
4. **Colors and Shapes**: Scripted shaders applied to the particles.

## Visual Reference:
- [HYBRID BOIDS](https://www.behance.net/gallery/135198397/Hybrid-Boids?tracking_source=search_projects%7Cunity+art&l=21)
![4161714624898_ pic](https://github.com/erikaen/Generative-Art-with-the-Unity-Game-Engine/assets/53731774/579626c9-206a-42d7-a367-896384c37930)

- [.atomic]（https://www.behance.net/gallery/127440685/atomic-algorithmic-portrait?tracking_source=search_projects|sphere+particle&l=0)

![4171714624970_ pic](https://github.com/erikaen/Generative-Art-with-the-Unity-Game-Engine/assets/53731774/134743d6-bd81-40af-bc59-9d74b0a75817)

## Process:
I was trying to focus on achieving realistic particle dynamics and smooth rotational movements without user interaction. The main challenge was optimizing these systems to run efficiently on web platforms while maintaining high visual fidelity. Adjustments were frequently made to the particle system parameters to balance visual appeal with computational performance.

## Code References:
- [Particle Youtube Tutorial] (https://www.youtube.com/watch?v=FEA1wTMJAR0)

- [VFX with C# Script (Even though I did not really get to this)] (https://www.youtube.com/watch?v=fYqdsFsUnJA)

- [Firework Particle] (https://www.youtube.com/watch?v=nlLow7DbKkY)

## User Testing/Feedback:
During demonstrations, my friends were particularly drawn to the hypnotic effects of the rotations and the fluid-like motion of the particles. Feedback primarily focused on visual aspects such as the speed of rotation and particle density, which were adjusted to enhance the visual impact and maintain smooth performance.

## Next Steps:
- Adding varied motion patterns for the particles to increase complexity.
- Experimenting with different lighting and shader effects to enrich the visual depth and contrast of the spheres.
- Developing a version that includes interactive elements, allowing users to manipulate variables such as speed, direction, and particle behavior to engage more directly with the simulation.

## Video Documentation:
https://youtu.be/2TfHKHymqAc

## Process: 
- Create a grid of cells, each randomly set as land or water based on a percentage threshold. Each cell is visually represented by a cube prefab, with different colors for land and water.
- Instantiate cube prefabs for each cell at their respective grid positions.
- Apply a smoothing function to the map to adjust the distribution of land and water cells. This function helps create larger, more realistic landmasses by making each cell more like its neighbors.
- Implement functionality for cells to change based on predefined rules, simulating environmental effects like erosion.

