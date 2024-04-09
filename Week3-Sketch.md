## Video Documentation:
https://youtu.be/CAwt3FQOphw

## Process: 
- Create a Mesh Generator(a initial mesh shape).
  - Start with Initialization: In the Start method, a new mesh is created and assigned to the MeshFilter component of the GameObject this script is attached to.
  - Create the Mesh Shape: CreateShape is called to define the mesh's initial geometry—basically, a flat grid determined by xSize and zSize.
  - Apply Initial Mesh Configuration: UpdateMesh updates the mesh with the initial vertices and triangles, setting up the mesh for further modification.
- Animate the mesh.
  - Animation Loop: The Update method modifies the mesh every frame. It increases timePassed based on the speed and uses this to animate the mesh.
  - Update Vertices: In AnimateMesh, vertex heights are recalculated using Perlin noise, creating a wavy, dynamic terrain effect. This uses timePassed to ensure the animation evolves over time.
- Apply changes to mesh.
  - Mesh Update: UpdateMesh clears the mesh and applies new vertices and triangles. This updates the visual representation of the mesh in the scene.
  - Randomization: Random.value, which returns a random number between 0.0 and 1.0, multiplied by heightMultiplier to determine the initial height of each vertex. 

## Code:
[Mesh Generator Code](https://github.com/erikaen/Generative-Art-with-the-Unity-Game-Engine/blob/main/Week3/MeshGenerator.cs)

## Challenge: 
- The transition from the vertices' random initial heights to their Perlin noise-determined heights was too abrupt, causing the animation to look jarring at the start. This issue was especially noticeable when restarting the scene, as the mesh would abruptly shift from its last animated state to a new random configuration. I decided to blend the initial random heights with the Perlin noise heights more smoothly. I introduced a blending factor that would gradually decrease over time, allowing for a smoother transition from the random start to the noise-driven animation.

## Resource:
https://www.youtube.com/watch?v=64NblGkAabk
