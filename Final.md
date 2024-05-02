## Video Documentation:
https://youtu.be/2TfHKHymqAc

## Process: 
- Create a grid of cells, each randomly set as land or water based on a percentage threshold. Each cell is visually represented by a cube prefab, with different colors for land and water.
- Instantiate cube prefabs for each cell at their respective grid positions.
- Apply a smoothing function to the map to adjust the distribution of land and water cells. This function helps create larger, more realistic landmasses by making each cell more like its neighbors.
- Implement functionality for cells to change based on predefined rules, simulating environmental effects like erosion.

## Code:
[Light Fade Code](https://github.com/erikaen/Generative-Art-with-the-Unity-Game-Engine/blob/main/Final/FadeInOutLight.cs)

[Shader Fade Code Applied to Particles](https://github.com/erikaen/Generative-Art-with-the-Unity-Game-Engine/blob/main/Final/FadeInOutShaderColor.cs)

[Main Particle Code](https://github.com/erikaen/Generative-Art-with-the-Unity-Game-Engine/blob/main/Final/FadeInOutParticles.cs)

[Sphere Rotation Code](https://github.com/erikaen/Generative-Art-with-the-Unity-Game-Engine/blob/main/Final/RotateAround.cs)

## Challenge: 
- Adjusting the smoothing logic was crucial to achieve a balance that produced visually pleasing and realistic landmasses.
